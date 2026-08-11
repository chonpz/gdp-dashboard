# Mission State Machine

**Status:** Proposed — awaiting approval  
**Note:** No prior state machine exists in this repository. Definitions below come from the product specification.

---

## 1. Design principles

1. Mission **stage** and **fault** are separate axes.
2. Do **not** replace stage with `FAULT`.
3. AOG is a **priority**, not a separate mission type / second mission.
4. `REQUESTED` ≠ `ACCEPTED`. Acceptance requires fleet acknowledgment.
5. `RELEASE_REQUESTED` ≠ `DEPARTED`. Departure requires fleet/robot confirmation.
6. Destination is configurable (prototype default: `CRATING`).
7. All transitions emit durable events for Mission Trace.

---

## 2. Mission states (minimum set)

| State | Meaning |
|---|---|
| `IDLE` | No active mission at station |
| `REQUESTED` | Local system captured operator request and attempted fleet create |
| `ACCEPTED` | Fleet API acknowledged acceptance of the request |
| `ASSIGNED` | Robot assigned |
| `ENROUTE` | Robot moving to station |
| `ARRIVED` | Robot at station |
| `LOADING` | Operator loading (may be implicit after ARRIVED) |
| `RELEASE_REQUESTED` | Operator confirmed load complete; release sent to fleet |
| `DEPARTED` | Fleet/robot confirmed physical departure |
| `AT_CRATING` | Robot reached crating / configured destination |
| `COMPLETE` | Mission finished; returns to IDLE |
| `CANCEL_REQUESTED` | Cancel sent to fleet |
| `CANCELLED` | Cancel confirmed; returns to IDLE |

Fault is **not** a mission state.

---

## 3. Recommended mission record fields

Align naming to SQL conventions once migrations exist. Proposed fields:

```
mission_id
station_id
robot_id
priority                 # NORMAL | AOG
destination              # e.g. CRATING (configurable)
state

fault_active             # boolean
fault_code
fault_message

request_timestamp
accepted_timestamp
assigned_timestamp
enroute_timestamp
arrived_timestamp
release_requested_timestamp
departed_timestamp
destination_arrival_timestamp
completed_timestamp

last_state_change
updated_at
```

Optional but useful:

```
request_id               # client idempotency / correlation id
load_type
requested_by
cancelled_timestamp
fault_raised_timestamp
fault_cleared_timestamp
fleet_mission_id         # if distinct from local mission_id
```

---

## 4. Priority model

| Priority | How entered |
|---|---|
| `NORMAL` | First pendant press from IDLE |
| `AOG` | Second pendant press **before arrival** upgrades **same** mission |

Rules:

- Second press must **not** create a second mission.
- Priority update goes through Fleet API Adapter (`updateMissionPriority`).
- Until fleet acknowledges AOG, pendant may still show pending flash pattern (see lighting spec).

---

## 5. Pendant semantics

### 5.1 Before robot arrival (`state` in {IDLE, REQUESTED, ACCEPTED, ASSIGNED, ENROUTE} and not fault-reset path)

| Press sequence | Action |
|---|---|
| 1st from IDLE | Create NORMAL mission → `REQUESTED` |
| 2nd | Upgrade priority NORMAL → AOG on **same** mission |
| 3rd | Cancel via Fleet API Adapter → `CANCEL_REQUESTED` → on confirm `CANCELLED` → `IDLE` |

### 5.2 After arrival (`ARRIVED` / `LOADING`)

Cycle `NORMAL → AOG → CANCEL` is **disabled**.

Operator loads AMR, then **long-press** (configurable, default ~2 s) = Load Complete / Release Robot / Send to destination.

Resulting state: `RELEASE_REQUESTED` (not immediate `DEPARTED`).

### 5.3 When `fault_active = TRUE`

Pendant long-press (configurable) performs **fault reset / acknowledge** sequence (see §9), not the normal request cycle.

---

## 6. Normal mission flow

```
IDLE
 |
 | Operator pendant press
 v
REQUESTED
 |
 | Fleet HTTP acknowledgment (202 + ACCEPTED)
 v
ACCEPTED
 |
 | Robot assigned
 v
ASSIGNED
 |
 | Robot begins movement
 v
ENROUTE
 |
 | Robot reaches station
 v
ARRIVED
 |
 | Operator begins/continues loading
 v
LOADING
 |
 | Operator confirms load complete (long press)
 v
RELEASE_REQUESTED
 |
 | Robot physically leaves station (fleet confirm)
 v
DEPARTED
 |
 | Robot reaches destination (CRATING default)
 v
AT_CRATING
 |
 v
COMPLETE
 |
 v
IDLE
```

---

## 7. Allowed transitions (happy path + control)

| From | To | Trigger |
|---|---|---|
| IDLE | REQUESTED | Pendant create |
| REQUESTED | ACCEPTED | Fleet accept |
| REQUESTED | CANCEL_REQUESTED | Operator cancel / system abort |
| REQUESTED | IDLE* | Reject handling after cleanup (via fault + reset or reject policy) |
| ACCEPTED | ASSIGNED | Fleet assign robot |
| ACCEPTED | CANCEL_REQUESTED | Cancel |
| ASSIGNED | ENROUTE | Fleet motion start |
| ASSIGNED | CANCEL_REQUESTED | Cancel (if still allowed by policy) |
| ENROUTE | ARRIVED | Fleet arrival |
| ENROUTE | CANCEL_REQUESTED | Cancel (if still allowed) |
| ARRIVED | LOADING | Loading start (auto or explicit) |
| ARRIVED | RELEASE_REQUESTED | Long-press release (if loading state skipped) |
| LOADING | RELEASE_REQUESTED | Long-press release |
| RELEASE_REQUESTED | DEPARTED | Fleet departure confirm |
| DEPARTED | AT_CRATING | Destination arrival |
| AT_CRATING | COMPLETE | Fleet/mission complete |
| COMPLETE | IDLE | Cleanup |
| * | CANCEL_REQUESTED | Operator/system cancel when policy allows |
| CANCEL_REQUESTED | CANCELLED | Fleet cancel confirm |
| CANCELLED | IDLE | Cleanup |

\* Rejected create may leave a short-lived REQUESTED record with `fault_active` / `REQUEST_REJECTED` rather than inventing a FAULT state.

Simulator UI should enforce this graph; developer override optional.

---

## 8. Watchdogs

Every state that expects a next event arms a watchdog. Timeouts are **centralized configuration** (not scattered scripts).

| Armed in state | Expects | Suggested default | Fault code on expiry |
|---|---|---|---|
| REQUESTED | ACCEPTED | 30 s (`REQUEST_ACCEPT_TIMEOUT`) | `REQUEST_TIMEOUT` |
| ACCEPTED | ASSIGNED | 60 s (`ASSIGNMENT_TIMEOUT`) | `ASSIGNMENT_TIMEOUT` |
| ASSIGNED | ENROUTE | 60 s (`START_MOVEMENT_TIMEOUT`) | `START_TIMEOUT` |
| ENROUTE | ARRIVED | 300 s (`ARRIVAL_TIMEOUT`) | `ARRIVAL_TIMEOUT` |
| ARRIVED / LOADING | Release confirmation | reminder 300 s / escalate 600 s | `LOAD_WAIT_TIMEOUT` (reminder/escalation; **do not auto-depart**) |
| RELEASE_REQUESTED | DEPARTED | 60 s (`DEPARTURE_TIMEOUT`) | `DEPARTURE_TIMEOUT` |
| DEPARTED | AT_CRATING | 300 s (`DESTINATION_TIMEOUT`) | `DESTINATION_TIMEOUT` |
| AT_CRATING | COMPLETE | (configurable) | (configurable / `DESTINATION_TIMEOUT` family) |

On timeout:

```
MISSION_STATE = <unchanged stage>
FAULT_ACTIVE  = TRUE
FAULT_CODE    = <code>
```

RED flashes; stage indication remains.

---

## 9. Fault model

### 9.1 Codes (minimum)

```
REQUEST_TIMEOUT
REQUEST_REJECTED
ASSIGNMENT_TIMEOUT
START_TIMEOUT
ARRIVAL_TIMEOUT
LOAD_WAIT_TIMEOUT
DEPARTURE_TIMEOUT
DESTINATION_TIMEOUT
COMMUNICATION_LOSS
FLEET_UNAVAILABLE
FLEET_REJECTED
NO_ROBOT_AVAILABLE
ROBOT_FAULT
ROBOT_BLOCKED
API_TIMEOUT
UNKNOWN_RESPONSE
```

### 9.2 Latching

Faults latch until explicit reset/ack. Clearing communications may clear **only** communication-related indications/events; it must **not** silently clear unrelated mission faults.

### 9.3 Reset sequence (when `fault_active`)

1. Log fault permanently (already stored; ensure closed/acked record)
2. Log reset event (`FAULT_ACKNOWLEDGED` / `MISSION_RESET`)
3. Attempt cancel/close external fleet mission if appropriate
4. Clear active station mission only after safe cleanup rules
5. Clear `FAULT_ACTIVE`
6. Clear `FAULT_CODE`
7. Clear `FAULT_MESSAGE`
8. Clear applicable mission status → `IDLE`
9. Turn off mission-related green/amber/red indications
10. BLUE stays ON if communications healthy
11. **Never delete** mission/event history

---

## 10. Event types (history / trace)

Minimum event vocabulary:

```
REQUEST_CREATED
PRIORITY_CHANGED_TO_AOG
REQUEST_ACCEPTED
ROBOT_ASSIGNED
ROBOT_ENROUTE
ROBOT_ARRIVED
LOADING_STARTED
RELEASE_REQUESTED
ROBOT_DEPARTED
ROBOT_AT_CRATING
MISSION_COMPLETE
MISSION_CANCEL_REQUESTED
MISSION_CANCELLED
FAULT_RAISED
FAULT_ACKNOWLEDGED
MISSION_RESET
COMMUNICATION_LOST
COMMUNICATION_RESTORED
API_REQUEST
API_RESPONSE
```

Each event should carry enough fields to reconstruct the mission timeline (see observability examples in the product brief).

---

## 11. Trace examples

### Success

```
14:30:01 Pendant pressed
14:30:01 REQUESTED
14:30:01 POST /api/v1/missions
14:30:02 HTTP 202
14:30:02 ACCEPTED
14:30:04 AMR-01 ASSIGNED
14:30:07 ENROUTE
14:32:41 ARRIVED
14:36:02 Operator release
14:36:02 RELEASE_REQUESTED
14:36:04 DEPARTED
14:39:22 AT_CRATING
14:39:24 COMPLETE
```

### Failure with stage retention

```
14:30:01 REQUESTED
14:30:02 ACCEPTED
14:30:04 ASSIGNED
14:30:07 ENROUTE
14:35:07 ARRIVAL_TIMEOUT
14:35:07 RED FLASHING
14:37:14 Operator reset
```

Expected data after timeout:

```
state = ENROUTE
fault_active = TRUE
fault_code = ARRIVAL_TIMEOUT
```

---

## 12. Open decisions for approval

1. Is `LOADING` always an explicit state, or can `ARRIVED` imply loading until release?
2. After `REQUEST_REJECTED`, is immediate auto-IDLE allowed after logging, or must operator fault-reset?
3. Cancel allowed after `ENROUTE` / `ARRIVED`? (spec emphasizes cancel before arrival; post-arrival uses release path)
4. Exact destination complete signal source (fleet event vs simulator button only)
