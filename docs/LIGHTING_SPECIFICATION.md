# Lighting Specification

**Status:** Proposed — awaiting approval  
**Note:** No existing register/light maps are present in this repository. Pendant and stack philosophies below are taken from the product specification. Stack **green/amber stage mapping** is proposed where the brief was silent and is marked **NEEDS APPROVAL**.

---

## 1. Devices

### Pendant

| Color | Role |
|---|---|
| GREEN | Normal AMR request / mission indication |
| AMBER | AOG / high priority indication |

### Stack light

| Color | Role |
|---|---|
| GREEN | Operational stage indication (**proposed map below**) |
| AMBER | Operational stage / waiting indication (**proposed map below**) |
| RED | Exception / fault overlay **only** |
| BLUE | Communications / system connectivity **only** |

---

## 2. Color philosophy (normative)

### BLUE (stack) — communications

| Condition | BLUE |
|---|---|
| Healthy communications | Steady ON |
| Communication failure | OFF |

Communication problems may **additionally** use RED flashing.

**Do not** use BLUE for ENROUTE, ARRIVED, robot motion, priority, mission status, or any other non-comms state.

### RED (stack) — fault overlay

- RED is exclusively exception/fault.
- RED FLASHING means a mission or system fault exists.
- Fault must **not** erase the stage that caused the fault.
- Render order: **normal state lights first**, then **RED overlay**.

Examples:

| Situation | BLUE | RED | Stage lights |
|---|---|---|---|
| AMR blocked, API healthy, fault active | ON | FLASHING | Retain stage (e.g. ENROUTE) |
| Communication lost while ENROUTE | OFF | FLASHING | Retain ENROUTE |
| Healthy, no fault | ON | OFF | Per stage map |

### Pendant GREEN — normal request

| Condition | GREEN |
|---|---|
| Pending normal request (`REQUESTED` awaiting accept) | FLASHING |
| Accepted normal request (fleet ACK) | STEADY |
| Idle / cleared | OFF |

### Pendant AMBER — AOG

| Condition | GREEN | AMBER |
|---|---|---|
| AOG pending (priority upgraded, awaiting ACK) | FLASHING | FLASHING |
| AOG accepted | STEADY | STEADY |
| Non-AOG | per green rules | OFF |

---

## 3. Architectural lighting model

Do **not** implement one giant `switch(mission_state)` that owns every lamp.

Separate inputs:

```
MISSION_ACTIVE
MISSION_STATE
PRIORITY
FAULT_ACTIVE
COMMUNICATION_HEALTHY
```

Future-ready health bits (may roll up into `COMMUNICATION_HEALTHY` initially):

```
HEALTH_DX80_DXM
HEALTH_DXM_IGNITION
HEALTH_IGNITION_FLEET
HEALTH_DATABASE
```

Conceptual pipeline:

```
Mission + Comms + Fault inputs
        |
        v
Lighting Model (pure / centralized)
        |
        v
Resolved outputs:
  pendant_green_mode   OFF | FLASH | STEADY
  pendant_amber_mode   OFF | FLASH | STEADY
  stack_green_mode     OFF | FLASH | STEADY
  stack_amber_mode     OFF | FLASH | STEADY
  stack_red_mode       OFF | FLASH | STEADY
  stack_blue_mode      OFF | STEADY
        |
        v
DXM / register writer (edge render only)
```

DXM should not become the mission database; it renders commanded patterns.

---

## 4. Pendant behavior by workflow

### Before arrival

| Operator action | Mission effect | Pendant |
|---|---|---|
| 1st press (IDLE) | priority=NORMAL, state=REQUESTED | GREEN FLASH, AMBER OFF |
| Fleet accepts | state=ACCEPTED (+ later ASSIGNED/ENROUTE) | GREEN STEADY, AMBER OFF |
| 2nd press | priority→AOG (same mission) | GREEN FLASH, AMBER FLASH until ACK |
| Fleet ACK AOG | priority=AOG accepted | GREEN STEADY, AMBER STEADY |
| 3rd press cancel + confirm | CANCELLED → IDLE | GREEN OFF, AMBER OFF |

### After arrival

Pendant no longer cycles NORMAL→AOG→CANCEL.

Long-press ≈ load complete / release:

- Does not by itself turn mission to DEPARTED
- Mission → `RELEASE_REQUESTED` until fleet confirms departure

### Fault active

Long-press = fault reset sequence (see state machine). After successful reset:

- Mission-related green/amber/red OFF
- BLUE ON if comms healthy

---

## 5. Stack stage map (PROPOSED — needs approval)

The product brief requires green/amber stack lights for operational stage/status but does not fully specify the matrix. Proposed starting map for engineering review:

| MISSION_STATE | Stack GREEN | Stack AMBER | Notes |
|---|---|---|---|
| IDLE | OFF | OFF | |
| REQUESTED | FLASH | OFF | Pending fleet accept |
| ACCEPTED | STEADY | OFF | Request accepted |
| ASSIGNED | STEADY | OFF | Robot known |
| ENROUTE | FLASH | OFF | Motion toward station |
| ARRIVED | STEADY | OFF | At station |
| LOADING | STEADY | FLASH | Waiting on operator load/release |
| RELEASE_REQUESTED | FLASH | FLASH | Waiting departure confirm |
| DEPARTED | OFF | STEADY | Enroute to destination |
| AT_CRATING | STEADY | STEADY | At destination |
| COMPLETE | OFF | OFF | Brief, then IDLE |
| CANCEL_REQUESTED | OFF | FLASH | Waiting cancel confirm |
| CANCELLED | OFF | OFF | |

**Always apply independently:**

| Condition | Stack RED | Stack BLUE |
|---|---|---|
| FAULT_ACTIVE | FLASH | unchanged by fault |
| COMMUNICATION_HEALTHY | — | STEADY ON |
| not COMMUNICATION_HEALTHY | may FLASH if policy ties comms loss to fault | OFF |

If a better plant standard already exists outside this repo, replace this table before DXM coding — do not invent competing maps in scripts.

---

## 6. Additive composition examples

### Example A — ENROUTE + arrival timeout

```
MISSION_STATE = ENROUTE
FAULT_ACTIVE = TRUE
FAULT_CODE = ARRIVAL_TIMEOUT
COMMUNICATION_HEALTHY = TRUE
```

Expected:

- Stack stage indication for ENROUTE retained (proposed: GREEN FLASH)
- RED FLASHING
- BLUE ON

### Example B — ENROUTE + communication loss

```
MISSION_STATE = ENROUTE
FAULT_ACTIVE = TRUE
FAULT_CODE = COMMUNICATION_LOSS
COMMUNICATION_HEALTHY = FALSE
```

Expected:

- ENROUTE indication retained
- BLUE OFF
- RED FLASHING

### Example C — AOG accepted, healthy

```
PRIORITY = AOG
MISSION_STATE = ACCEPTED (or later pre-arrival states)
FAULT_ACTIVE = FALSE
COMMUNICATION_HEALTHY = TRUE
```

Expected:

- Pendant GREEN STEADY + AMBER STEADY
- BLUE ON
- RED OFF

---

## 7. Register mapping

**Status:** UNKNOWN — not present in repository.

Required before Phase 10 (DXM integration):

| Logical output | DXM register / bit | Notes |
|---|---|---|
| Pendant GREEN | TBD | From working Banner project |
| Pendant AMBER | TBD | |
| Stack GREEN | TBD | |
| Stack AMBER | TBD | |
| Stack RED | TBD | |
| Stack BLUE | TBD | |
| Flash rate / sync | TBD | Prefer DXM flash timers if already used on site |
| Pendant button input | TBD | Edge detect + long-press timing may live in DXM or Ignition |

**Rule:** Inspect real working ScriptBasic examples before writing any `.sb`. Do not invent syntax.

---

## 8. Implementation constraints

1. Central lighting model in software (Mission Service adjacent).
2. HMI may display lighting status for diagnostics but is not the sole writer of physical outputs.
3. Fault overlay never clears stage bits just because RED is on.
4. Blue exclusively tracks communication health.
5. Configuration for flash periods / long-press thresholds lives in central config.

---

## 9. Approval checklist

- [ ] Pendant pending vs accepted flash/steady rules confirmed
- [ ] AOG dual-flash / dual-steady rules confirmed
- [ ] Stack green/amber stage matrix approved or replaced
- [ ] Comms-loss RED policy confirmed (always flash RED on COMMUNICATION_LOSS?)
- [ ] Physical register map supplied from site DXM project
- [ ] Flash frequency / priority of simultaneous flashes agreed
