# Implementation Plan

**Status:** Phase 1 complete (analysis + architecture docs) — **STOP for approval** before major implementation  
**Repository reality:** Greenfield AMR work inside a Streamlit GDP template repo (see `CURRENT_ARCHITECTURE.md`)

---

## 1. Phase 1 deliverables (this PR)

| Document | Purpose |
|---|---|
| `docs/CURRENT_ARCHITECTURE.md` | What actually exists today |
| `docs/PROPOSED_AMR_SIMULATOR_ARCHITECTURE.md` | Target topology & module boundaries |
| `docs/STATE_MACHINE.md` | Mission/fault/pendant/watchdog model |
| `docs/LIGHTING_SPECIFICATION.md` | Pendant/stack philosophy + proposed stage map |
| `docs/REST_API_CONTRACT.md` | Internal mock fleet API contract |
| `docs/IMPLEMENTATION_PLAN.md` | This plan, risks, file disposition |

**No industrial application rewrite in Phase 1.**

---

## 2. Analysis answers (requested summary)

### 2.1 Existing architecture

Streamlit GDP dashboard only. No industrial control plane.

### 2.2 Existing state machine

None.

### 2.3 Existing database structure

None.

### 2.4 Existing DXM / register / light mappings

None in-repo. Physical maps must be supplied from site Banner project before Phase 10.

### 2.5 Existing REST / API architecture

None.

### 2.6 Files to keep

- `LICENSE` (unless owners change license)
- `.gitignore` (extend later)
- New `docs/*` architecture set

### 2.7 Files to modify (after approval)

- `README.md` — replace GDP instructions with AMR project overview
- Possibly `.gitignore` / CI metadata
- Streamlit template files — retire or quarantine (not modify into the AMR product)

### 2.8 New files / resources to create (post-approval)

See architecture layout. Major categories:

- SQL migrations + seeds
- Mission Service / domain / watchdogs / lighting model
- Fleet API Adapter + Mock API + Simulator controller
- Tests (unit/integration/acceptance docs)
- Ignition Perspective resource pack (Phase 9)
- DXM ScriptBasic + register docs (Phase 10, when examples exist)
- Central configuration (timeouts, destinations, `FLEET_MODE`)

### 2.9 Conflicts with specification

| Conflict | Resolution approach |
|---|---|
| Spec assumes existing Call Station code | Treat as greenfield; spec is design authority |
| “Preserve existing SQL conventions” | Propose schema from recommended fields |
| “Preserve proven ScriptBasic grammar” | Block DXM coding until real `.sb` provided |
| Streamlit template vs Ignition HMI | Do not build product UX on GDP app; optional interim simulator UI only |
| Create response `ACCEPTED` vs Simulator Accept button | Needs decision (§2.12 in REST contract) |
| Stack green/amber matrix incomplete in brief | Proposed table marked NEEDS APPROVAL |

### 2.10 Proposed implementation sequence

Follow product phases 2–12 below. Do not attempt all at once.

### 2.11 Risks

See §4.

### 2.12 Assumptions

See §5.

---

## 3. Phased sequence (post-approval)

### PHASE 2 — Formal mission state machine

- Encode states, priorities, transitions, event types as code + tests
- No hardware dependency
- Pure domain module

**Exit criteria:** Transition table unit-tested; illegal transitions rejected.

### PHASE 3 — SQL migration / persistence

- Missions table with stage + fault fields + timestamps
- Event history table (domain + API audit)
- Station/config/timeout tables
- Repositories used only via Mission Service

**Exit criteria:** Create/update/query mission + append-only events; reset does not delete history.

### PHASE 4 — Fleet API Adapter

- Interface + MOCK client + LIVE stub
- `FLEET_MODE` config
- Normalized DTOs
- API audit logging hooks

**Exit criteria:** Mission Service calls adapter only; no raw HTTP in UI handlers.

### PHASE 5 — Mock Fleet REST API

- Implement contract in `REST_API_CONTRACT.md`
- Manual queue of incoming requests
- Status progression APIs for simulator actions
- Health endpoint for comms simulation

**Exit criteria:** curl/Postman can create mission, accept, assign, enroute, arrive, release, depart, complete.

### PHASE 6 — Manual Fleet Simulator UI

- Developer control screen matching product layout
- Disable illegal buttons; optional debug override
- Show request JSON, last response, faults, timers

**Exit criteria:** Full manual happy path from mock UI without physical hardware.

### PHASE 7 — Fault / watchdog engine

- Central timeout config
- Latch faults without clobbering stage
- Fault codes set
- Reset sequence

**Exit criteria:** Tests 5–12 logic covered at service level.

### PHASE 8 — Lighting output model

- Implement additive model from `LIGHTING_SPECIFICATION.md`
- Unit-test compositions (ENROUTE+timeout, comms loss, AOG patterns)
- Tag/register writer interface stub

**Exit criteria:** Given state vectors, expected light modes asserted in tests.

### PHASE 9 — Ignition Perspective station screens

1. Station Overview  
2. Station Detail  
3. Fleet Simulator  
4. Mission Trace  
5. Fault / Diagnostics  
6. Mission History  

Wire buttons → Mission Service commands only.

**Exit criteria:** Operator/dev can run mock mission from Perspective (or documented export pack ready for import).

### PHASE 10 — DXM integration

- Only after working ScriptBasic samples + register map provided
- Edge render of lighting commands + button edge/long-press signaling
- Keep mission authority in Ignition/SQL

**Exit criteria:** Physical pendant press creates REQUESTED; lights follow model.

### PHASE 11 — Automatic simulator mode

- Configurable delays per transition
- Still uses same fleet events as manual mode

**Exit criteria:** Unattended happy-path simulation works.

### PHASE 12 — Full end-to-end acceptance

- Automate where possible
- Manual acceptance document covering Tests 1–12 from product brief
- Prove MOCK→LIVE switch does not rewrite Mission Service (LIVE may still be stubbed if vendor API absent)

---

## 4. Risks

| Risk | Impact | Mitigation |
|---|---|---|
| Wrong/empty repo baseline | Cannot “extend” real plant code | Explicit greenfield plan; request real Ignition/DXM exports if they exist elsewhere |
| Missing DXM examples | Phase 10 blocked or unsafe | Gate Phase 10 on artifact delivery; software lighting model proceeds without DXM |
| Missing Ignition in agent env | Perspective hard to validate here | Build service+API+tests first; provide importable resources; interim simulator UI if needed |
| Ambiguous POST create vs Accept | Confusing pending/accepted demo | Decide in approval (REST §12) |
| Unapproved stack green/amber map | Rework of lighting + DXM | Approve matrix before Phase 8/10 |
| LIVE vendor API unknown | LIVE mode incomplete | Keep adapter seam; stub LIVE |
| Secrets leakage | Security failure | Env/secure settings only; audit logs strip secrets |
| Scope explosion | Uncontrolled rewrite | Enforce phase gates; this Phase 1 stop |

---

## 5. Assumptions (challenge before coding)

1. `chonpz/AMR-project` is the correct home for this system despite current Streamlit contents.
2. No private alternate codebase must be merged first (none found publicly).
3. Ignition + SQL remain mission authority; DXM is edge I/O.
4. Internal mock API may differ from future vendor API.
5. Default destination `CRATING` is configurable.
6. Long-press defaults ≈ 2 seconds for release and fault reset.
7. Watchdog defaults from the product brief are acceptable starting values.
8. Proposed stack green/amber matrix is temporary until plant standard provided.
9. Recommendation: `POST /missions` returns queued `REQUESTED`; Simulator Accept moves to `ACCEPTED` (better matches pendant flash→steady story). **Needs explicit approval.**
10. Apache 2.0 LICENSE remains acceptable for now.

---

## 6. Approval gate checklist

Please confirm before Phase 2+:

- [ ] Accept greenfield approach in this repository
- [ ] Approve module boundaries (Mission Service → Adapter → Mock/Live)
- [ ] Approve state machine + fault separation
- [ ] Approve REST contract (especially create=`REQUESTED` vs create=`ACCEPTED`)
- [ ] Approve or replace stack lighting stage matrix
- [ ] Confirm whether Streamlit GDP template should be removed in next PR
- [ ] Provide (when available): Ignition project export, DXM `.sb` + register map, SQL preferences, LIVE vendor API docs
- [ ] Confirm packaging preference: standalone Python package vs Ignition-native scripts first

---

## 7. Immediate next step after approval

Start **Phase 2 only**:

1. Replace README with AMR project brief (short).
2. Add domain state machine module + unit tests.
3. Add skeleton config for timeouts/destination/`FLEET_MODE`.
4. Do **not** yet build full simulator UI, DXM, or Perspective packs.

---

## 8. Test coverage map (later phases)

| Test | Primary phases |
|---|---|
| 1 Normal success | 5–6, 12 |
| 2 AOG upgrade same mission | 2, 5–6, 12 |
| 3 Request rejected | 5–7, 12 |
| 4 No robot available | 5–7, 12 |
| 5 START_TIMEOUT retains ASSIGNED | 7–8, 12 |
| 6 ARRIVAL_TIMEOUT retains ENROUTE | 7–8, 12 |
| 7 Load reminder, no auto depart | 7, 12 |
| 8 DEPARTURE_TIMEOUT retains RELEASE_REQUESTED | 7–8, 12 |
| 9 DESTINATION_TIMEOUT retains DEPARTED | 7–8, 12 |
| 10 Comms loss ENROUTE: BLUE off, RED flash | 7–8, 12 |
| 11 Comms restore does not clear unrelated faults | 7, 12 |
| 12 Fault reset retains history, returns IDLE | 3, 7, 12 |
