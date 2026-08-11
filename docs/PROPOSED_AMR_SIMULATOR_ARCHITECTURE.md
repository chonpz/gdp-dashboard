# Proposed AMR Simulator Architecture

**Status:** Proposed — awaiting approval before implementation  
**Authority:** Product specification for this effort + findings in `CURRENT_ARCHITECTURE.md`

---

## 1. Goal

Extend (in practice: **bootstrap**) an AMR Call Station system so a realistic **external fleet manager** can be simulated before connecting a live AMR fleet.

The mission engine must not care whether responses come from the simulator or the real fleet.

---

## 2. Target topology

```
Physical Pendant
      |
      v
DX80
      |
      v
DXM1200
      |
      v
Ignition Mission Engine
      |
      +-------------------------+
      |                         |
      v                         v
SQL / Event History      Fleet API Adapter
                                |
                        +-------+-------+
                        |               |
                        v               v
                    MOCK MODE        LIVE MODE
                        |               |
                        v               v
                 Fleet Simulator    Real AMR Fleet
                                         API
```

---

## 3. Mandatory control flow

```
HMI / Pendant Event
        |
        v
Mission Service
        |
        +----> Database
        |
        +----> Fleet API Adapter
        |
        +----> Output / Lighting Model

Fleet API Response / Event
        |
        v
Fleet Response Processor
        |
        v
Mission Service
        |
        +----> Database
        |
        +----> HMI
        |
        +----> Lighting Model
```

**Rule:** Perspective buttons / pendant edge events must **not** independently mutate SQL rows, tags, and registers. They emit commands into the Mission Service.

---

## 4. Logical components

### 4.1 Mission Service (core)

Central authority for:

- Pendant press semantics (IDLE → request → AOG upgrade → cancel; ARRIVED → load complete / release)
- Mission state transitions
- Priority changes (`NORMAL` ↔ `AOG`)
- Fault latch / acknowledge / reset orchestration
- Watchdog timer arm/clear
- Writing mission rows + event history
- Invoking Fleet API Adapter
- Publishing lighting model inputs

### 4.2 Fleet API Adapter

Single module interface (conceptual):

| Method | Purpose |
|---|---|
| `createMission()` | POST mission request |
| `updateMissionPriority()` | PATCH priority (AOG) |
| `cancelMission()` | Cancel active mission |
| `releaseMission()` | Release after load complete |
| `getMissionStatus()` | Poll / fetch status if needed |
| `processFleetResponse()` | Normalize HTTP responses |
| `processFleetEvent()` | Normalize async status events |

Config:

```
FLEET_MODE = MOCK | LIVE
```

- **MOCK** → internal mock Fleet REST API / simulator
- **LIVE** → vendor adapter translation layer (stub until vendor contract exists)

Mission business logic lives **once**, above this adapter.

### 4.3 Mock Fleet REST API + Simulator

Behaves like an external asynchronous fleet manager:

- Accepts create / priority / cancel / release
- Returns `202 Accepted` for acceptance of *requests*, not mission completion
- Emits later status updates (`ASSIGNED`, `ENROUTE`, `ARRIVED`, `DEPARTED`, …)
- Manual mode first (developer presses Accept / Assign / …)
- Automatic mode later (configurable delays)

Includes an Ignition Perspective (or interim web) **AMR Fleet Response Simulator** screen.

### 4.4 Persistence (SQL)

System of record for:

- Active / historical missions
- Fault fields (separate from mission stage)
- Event timeline (including API request/response envelopes without secrets)
- Station configuration, timeouts, destinations

### 4.5 Lighting Model

Pure function of:

- `MISSION_ACTIVE`
- `MISSION_STATE`
- `PRIORITY`
- `FAULT_ACTIVE`
- `COMMUNICATION_HEALTHY` (and future per-link health)

Render order:

1. Normal state lights
2. Fault RED overlay
3. Blue comms independent of mission stage

DXM ScriptBasic should preferably receive **already-resolved light commands / bit patterns**, not re-implement mission logic.

### 4.6 Communication Health

Preserve architecture for:

- DX80 ↔ DXM
- DXM ↔ Ignition
- Ignition ↔ Fleet API
- Database health

First implementation may expose combined `COMMUNICATION_HEALTHY` while storing individual statuses when available.

### 4.7 HMI (Ignition Perspective)

Planned views:

1. AMR Station Overview
2. Station Detail
3. AMR Fleet Simulator
4. Mission Trace
5. Fault / Diagnostics
6. Mission History

---

## 5. Suggested repository layout (proposed)

Greenfield layout — nothing industrial exists today. Exact packaging may adapt to Ignition export conventions once an Ignition project is introduced.

```
docs/                          # Architecture & specs (this phase)
sql/
  migrations/                  # Schema evolution
  seeds/                       # Stations, timeouts, destinations
src/amr_call_station/
  config/                      # Central timeouts, fleet, destinations (no secrets)
  domain/
    mission_states.py
    fault_codes.py
    events.py
  services/
    mission_service.py
    watchdog_service.py
    lighting_model.py
    communication_health.py
  fleet/
    adapter.py                 # Interface
    mock_adapter.py
    live_adapter.py            # Stub / translator
    mock_api/                  # FastAPI (or similar) mock fleet server
    simulator/                 # Manual + future auto controller
  persistence/
    repositories.py
    models.py
  api_logging/
    rest_audit.py
tests/
  unit/
  integration/
  acceptance/
ignition/                      # Perspective / gateway resource pack (later)
dxm/                           # ScriptBasic + register maps (when supplied)
config/
  example.env                  # Non-secret examples only
```

> **Note:** If stakeholders require Ignition-native Python/Jython gateway scripts instead of a standalone Python package, the same module boundaries still apply; only packaging changes.

---

## 6. Configuration principles

Centralize (do not scatter):

- Watchdog timeouts
- Long-press durations
- Default destination (`CRATING`)
- `FLEET_MODE`
- Station IDs / robot catalog for simulator

Never hard-code:

- API tokens
- DB passwords
- Production URLs
- Secret keys

Use environment variables / Ignition secure settings / secret stores.

---

## 7. Simulator modes

| Mode | Behavior | Priority |
|---|---|---|
| MANUAL | Developer chooses Accept / Reject / Assign / Enroute / Arrived / Depart / Fault / Comms fail / Restore / Reset | **Build first** |
| AUTOMATIC | Configurable delay chain through states | Later (Phase 11) |

Simulator UI must disable illegal transitions by default, with optional developer override.

---

## 8. Mock vs Live seam

```
Mission Service ──> FleetApiAdapter.createMission(...)
                         |
           +-------------+--------------+
           |                            |
     MockFleetClient              LiveFleetClient
           |                            |
    Mock Fleet HTTP API          Vendor HTTP API
```

Both return a normalized internal DTO (`missionId`, `status`, `priority`, `robot`, faults, timestamps). Mission Service never branches on vendor-specific payloads.

---

## 9. Ignition integration strategy (proposed)

Because no Ignition project exists in-repo yet:

**Option A (preferred if gateway available soon):** Author Perspective views + gateway scripts in an Ignition project and export into `ignition/`.

**Option B (interim for cloud development):** Implement Mission Service + Mock API + a thin Simulator web UI (could temporarily use Streamlit/FastAPI UI) that exercises the same service contracts Perspective will later call. Replace interim UI with Perspective views without changing Mission Service.

Architecture docs assume Option B for early phases only if Ignition is unavailable in the agent environment; Perspective remains a Phase 9 deliverable.

---

## 10. DXM strategy

DXM ScriptBasic work is **blocked** until working `.sb` examples / register maps are provided.

Until then:

- Define lighting command interface in docs (`LIGHTING_SPECIFICATION.md`)
- Implement lighting model in software
- Leave DXM render scripts as Phase 10 with explicit “do not invent ScriptBasic”

---

## 11. Success path (end-to-end)

1. Physical pendant press  
2. REQUESTED pending indication  
3. Request reaches Ignition / Mission Service  
4. Realistic REST create  
5. Appears on Fleet Simulator  
6. Manual ACCEPT → ACCEPTED indication  
7. Assign → Enroute → Arrived  
8. Load + pendant release → RELEASE_REQUESTED REST  
9. Simulator confirms DEPARTURE → AT_CRATING → COMPLETE  
10. Repeat as AOG  
11. Inject fault at any stage; retain stage indication + RED flash  
12. Pendant fault reset; history retained  
13. Later switch `FLEET_MODE=LIVE` without rewriting Mission Service  

---

## 12. Non-goals for early phases

- Automatic simulator mode (until Phase 11)
- Full vendor LIVE adapter implementation without vendor contract
- Rewriting DXM as “master mission DB”
- Deleting mission/event history on reset
- Using BLUE for motion/priority/mission stage
