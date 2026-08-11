# REST API Contract (Internal / Mock Fleet)

**Status:** Proposed internal MOCK contract — awaiting approval  
**Important:** This is **our** mock/internal fleet API. Do not assume it matches a future real AMR vendor API. The Fleet API Adapter will translate between this model and LIVE vendor APIs later.

No REST fleet code exists in the repository today.

---

## 1. Design goals

- Resemble a realistic **asynchronous** fleet API.
- HTTP success on create/release means **request accepted**, not mission complete.
- Later progress arrives as status resources/events (`ASSIGNED`, `ENROUTE`, …).
- Support priority update (AOG) on an existing mission.
- Be callable identically from Mission Service whether UI is Perspective or interim tooling.

Base path (mock):

```
/api/v1
```

Content type: `application/json`

Auth for mock: configurable API key / bearer via secure config (never hard-coded). Local development may allow auth disabled behind explicit config.

---

## 2. Resources overview

| Method | Path | Purpose |
|---|---|---|
| `POST` | `/api/v1/missions` | Create mission request |
| `GET` | `/api/v1/missions/{missionId}` | Get mission status |
| `PATCH` | `/api/v1/missions/{missionId}` | Update fields (e.g. priority) |
| `POST` | `/api/v1/missions/{missionId}/cancel` | Cancel mission |
| `POST` | `/api/v1/missions/{missionId}/release` | Release after load complete |
| `GET` | `/api/v1/health` | Fleet API health / heartbeat |
| `GET` | `/api/v1/simulator` | Simulator snapshot (MOCK only) |
| `POST` | `/api/v1/simulator/actions/{action}` | Manual simulator controls (MOCK only) |

Simulator action endpoints are **mock-only** and must not be required by Mission Service happy-path logic (Mission Service consumes fleet-facing endpoints; simulator UI drives mock internals).

---

## 3. Mission create

### Request

`POST /api/v1/missions`

```json
{
  "requestId": "SDC-ST01-20260811-000143",
  "station": "ST01",
  "pickup": "ST01",
  "destination": "CRATING",
  "priority": "NORMAL",
  "loadType": "PART",
  "requestedBy": "CALL_STATION"
}
```

### Successful acknowledgment

`HTTP 202 Accepted`

```json
{
  "missionId": "MIS-83421",
  "status": "ACCEPTED",
  "priority": "NORMAL"
}
```

### Rejection examples

| HTTP | Meaning | Suggested fault mapping |
|---|---|---|
| `409` | Conflict / duplicate active request policy | `FLEET_REJECTED` |
| `503` | Fleet unavailable | `FLEET_UNAVAILABLE` |
| `422` | No robot available (if rejected immediately) | `NO_ROBOT_AVAILABLE` |
| timeout / no response | Transport failure | `API_TIMEOUT` / `COMMUNICATION_LOSS` |

Manual simulator may also accept the HTTP create but later reject via operator action — Mission Service should distinguish transport failure vs business reject.

---

## 4. Priority update (AOG)

`PATCH /api/v1/missions/{missionId}`

```json
{
  "priority": "AOG"
}
```

Example response `202 Accepted`:

```json
{
  "missionId": "MIS-83421",
  "status": "ACCEPTED",
  "priority": "AOG"
}
```

Rules:

- Updates the **same** mission
- Does not create a second mission
- Pending vs accepted indication remains a Mission Service concern based on ACK timing

---

## 5. Release after loading

`POST /api/v1/missions/{missionId}/release`

```json
{
  "destination": "CRATING",
  "loadStatus": "LOADED",
  "releasedBy": "ST01_OPERATOR"
}
```

Response `202 Accepted`:

```json
{
  "missionId": "MIS-83421",
  "status": "RELEASE_REQUESTED",
  "destination": "CRATING"
}
```

**Do not** treat this response as `DEPARTED`.

Later confirmation example:

```json
{
  "missionId": "MIS-83421",
  "status": "DEPARTED",
  "robot": "AMR-01",
  "destination": "CRATING"
}
```

---

## 6. Cancel

`POST /api/v1/missions/{missionId}/cancel`

```json
{
  "reason": "OPERATOR_CANCEL",
  "requestedBy": "ST01_OPERATOR"
}
```

Response `202 Accepted`:

```json
{
  "missionId": "MIS-83421",
  "status": "CANCEL_REQUESTED"
}
```

Later:

```json
{
  "missionId": "MIS-83421",
  "status": "CANCELLED"
}
```

---

## 7. Status model

`GET /api/v1/missions/{missionId}` example:

```json
{
  "missionId": "MIS-83421",
  "requestId": "SDC-ST01-20260811-000143",
  "station": "ST01",
  "robot": "AMR-01",
  "priority": "NORMAL",
  "destination": "CRATING",
  "status": "ENROUTE",
  "faultActive": false,
  "faultCode": null,
  "faultMessage": null,
  "timestamps": {
    "requested": "2026-08-11T14:30:01Z",
    "accepted": "2026-08-11T14:30:02Z",
    "assigned": "2026-08-11T14:30:04Z",
    "enroute": "2026-08-11T14:30:07Z",
    "arrived": null,
    "releaseRequested": null,
    "departed": null,
    "destinationArrival": null,
    "completed": null,
    "lastStateChange": "2026-08-11T14:30:07Z"
  }
}
```

Status enum (fleet-facing):

```
REQUESTED
ACCEPTED
ASSIGNED
ENROUTE
ARRIVED
LOADING
RELEASE_REQUESTED
DEPARTED
AT_CRATING
COMPLETE
CANCEL_REQUESTED
CANCELLED
```

(Fault flags are parallel fields, not a status enum value.)

---

## 8. Health / heartbeat

`GET /api/v1/health`

```json
{
  "status": "UP",
  "apiTimestamp": "2026-08-11T14:35:00Z"
}
```

Mission Service / communication health uses this (plus request success/failure) for Ignition↔Fleet health.

Simulator actions:

- `COMMUNICATION_FAILURE` → health endpoint fails / connection refused behavior
- `RESTORE_COMMUNICATION` → restore

---

## 9. Simulator control surface (MOCK only)

Human UI conceptually:

```
AMR FLEET RESPONSE SIMULATOR
Mission / Station / Robot / Priority / Destination
Current State / Elapsed
Incoming Request + JSON body

[ ACCEPT REQUEST ] [ REJECT REQUEST ]
[ ASSIGN AMR-01 ]
[ SET ENROUTE ]
[ SET ARRIVED ]
[ CONFIRM DEPARTURE ]
[ SET AT CRATING ]
[ COMPLETE MISSION ]
[ INJECT FAULT ]
[ SIMULATE TIMEOUT ]
[ COMMUNICATION FAILURE ]
[ RESTORE COMMUNICATION ]
[ RESET SIMULATOR ]

Last Response / HTTP / Mission ID
Fault Active / Code / Message
API timestamp / Last state change / Elapsed in state
```

### Action validity (default)

Legal progression:

```
REQUESTED → ACCEPTED → ASSIGNED → ENROUTE → ARRIVED
→ (LOADING) → RELEASE_REQUESTED → DEPARTED → AT_CRATING → COMPLETE
```

Buttons invalid for current state are disabled unless developer override/debug mode is enabled.

Suggested action names for `POST /api/v1/simulator/actions/{action}`:

```
accept
reject
assign
set_enroute
set_arrived
confirm_departure
set_at_crating
complete
inject_fault
simulate_timeout
communication_failure
restore_communication
reset
```

Request body may include optional parameters (`robotId`, `faultCode`, `faultMessage`).

---

## 10. API audit logging (SQL)

For each REST transaction log (no secrets):

```
mission_id
timestamp
direction            # OUTBOUND | INBOUND
http_method
endpoint
request_json
http_status
response_json
elapsed_ms
success
```

Event types: `API_REQUEST`, `API_RESPONSE` (plus domain events).

---

## 11. Adapter mapping

| Mission Service method | Mock call |
|---|---|
| `createMission()` | `POST /api/v1/missions` |
| `updateMissionPriority()` | `PATCH /api/v1/missions/{id}` |
| `cancelMission()` | `POST /api/v1/missions/{id}/cancel` |
| `releaseMission()` | `POST /api/v1/missions/{id}/release` |
| `getMissionStatus()` | `GET /api/v1/missions/{id}` |
| `processFleetResponse()` | Normalize HTTP payload → internal DTO |
| `processFleetEvent()` | Normalize pushed/polled status → internal event |

LIVE adapter implements the same methods against vendor endpoints later.

---

## 12. Open decisions

1. Push events (webhook from mock → Mission Service) vs poll `GET` status — recommend **both**: poll fallback + optional webhook for simulator immediacy.
2. Whether mock returns `202` with `status=REQUESTED` first and only becomes `ACCEPTED` after simulator Accept (stronger demo of pending vs accepted). Product text shows create ACK as `ACCEPTED`; simulator Accept button implies a pending queue. **Recommendation for approval:**  
   - `POST /missions` returns `202` with `status=REQUESTED` (queued).  
   - Simulator **Accept** transitions to `ACCEPTED` and notifies Mission Service.  
   - If stakeholders prefer create=`ACCEPTED` immediately, Accept button becomes redundant for happy path — clarify before Phase 5.
3. Idempotency keys via `requestId`.
