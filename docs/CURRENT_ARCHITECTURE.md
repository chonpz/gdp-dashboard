# Current Architecture

**Analysis date:** 2026-08-11  
**Repository:** `github.com/chonpz/AMR-project`  
**Branch inspected:** `main` @ `c304aba` (“Initial commit”)

---

## Executive finding

This repository does **not** contain an existing industrial AMR Call Station system.

What exists today is a **Streamlit GDP dashboard template** (Streamlit Community Cloud starter). There are:

| Expected industrial asset | Present? |
|---|---|
| Ignition Gateway / Perspective project | No |
| SQL schema / migrations for missions | No |
| DXM1200 ScriptBasic (`.sb`) | No |
| DX80 / register / lighting maps | No |
| REST / fleet API code | No |
| Mission state machine | No |
| Fault / watchdog engine | No |
| Operator / station HMI | No |
| AMR / Call Station documentation | No |

Therefore Phase 1 cannot “extend” undocumented industrial behavior from this repo. Phase 1 documents **what is actually here**, then proposes the target architecture from the product specification provided for this effort.

---

## Repository inventory (complete)

```
.
├── .devcontainer/devcontainer.json   # Python 3.11 + Streamlit Codespaces setup
├── .github/CODEOWNERS                # @streamlit/community-cloud
├── .gitignore                        # Standard Python/Streamlit ignores
├── LICENSE                           # Apache 2.0
├── README.md                         # GDP dashboard template instructions
├── data/gdp_data.csv                 # World Bank GDP sample data
├── requirements.txt                  # streamlit, pandas
└── streamlit_app.py                  # GDP chart / metric UI
```

No other source trees, resource packs, SQL folders, Ignition exports, or DXM scripts are present on `main` or on any other remote branch (only `main` exists).

Owner GitHub search (`chonpz`) currently shows only this public repository. No alternate public AMR Call Station codebase was found under that account.

---

## Current runtime architecture

```
Browser
   |
   v
Streamlit (streamlit_app.py)
   |
   v
pandas + data/gdp_data.csv
```

- Entry point: `streamlit run streamlit_app.py`
- No database
- No external API clients
- No industrial I/O
- Devcontainer auto-starts Streamlit on port 8501

---

## SQL schema

**None.** No `.sql` files, ORM models, migration folders, or embedded DDL.

---

## Ignition-related scripts / resources

**None.** No Ignition project export, Perspective views, gateway scripts, named queries, tags, or UDT definitions.

---

## DXM1200 / ScriptBasic

**None.** No `.sb` files, register maps, Modbus maps, or Banner DXM project artifacts.

---

## REST / API-related code

**None.** No HTTP server/client modules for fleet management. Streamlit itself is a web UI framework only.

---

## Mission state definitions

**None.**

---

## Lighting / register mappings

**None.**

---

## Existing documentation

| File | Relevance to AMR |
|---|---|
| `README.md` | GDP template how-to only |
| `LICENSE` | Apache 2.0 license text |
| This analysis (`docs/*`) | Newly created in Phase 1 |

---

## What should be kept

| Path | Recommendation |
|---|---|
| `LICENSE` | Keep unless project owners choose a different license |
| `.gitignore` | Keep; extend for Python/Node/Ignition artifacts as needed |
| `README.md` | Replace with AMR Call Station project README in a later phase |
| Streamlit GDP files (`streamlit_app.py`, `data/`, `.devcontainer`, `.github/CODEOWNERS`) | **Not part of the AMR system.** Prefer archive/remove in an early implementation PR after approval, or leave untouched until the AMR scaffold lands. Do not treat them as industrial baseline. |

---

## What should be modified (later, after architecture approval)

Nothing industrial exists to modify yet. After approval, expected first modifications:

1. Replace project README / ownership metadata.
2. Add AMR source tree, SQL migrations, config, and tests.
3. Retire or quarantine the Streamlit GDP template so it cannot be mistaken for the product.

---

## What must be created (greenfield)

See `PROPOSED_AMR_SIMULATOR_ARCHITECTURE.md` and `IMPLEMENTATION_PLAN.md`. At a high level:

- Mission service + state machine
- SQL persistence + event history
- Fleet API Adapter (`MOCK` / `LIVE`)
- Mock Fleet REST API + Simulator UI
- Lighting model
- Fault/watchdog engine
- Ignition Perspective resource pack (or export stubs)
- DXM ScriptBasic light-render bridge (when hardware scripts are available)
- Automated + manual acceptance tests

---

## Conflicts with the product specification

| Spec assumption | Repository reality | Impact |
|---|---|---|
| “Extend existing AMR Call Station” | No AMR code present | Greenfield design required |
| “Use existing SQL conventions” | No SQL | Propose schema from spec fields |
| “Preserve DXM ScriptBasic grammar from working examples” | No `.sb` examples | DXM work blocked until real Banner scripts are supplied |
| “Identify Ignition scripts/resources” | None | Perspective resources must be designed/created |
| “Do not invent undocumented behavior when files define it” | Nothing defines AMR behavior | Spec becomes the authority for Phase 1–2 design |
| Streamlit template present | Unrelated product | Risk of confusion; should be retired after approval |

---

## Assumptions required because artifacts are missing

Documented so they can be challenged before implementation:

1. **This repo is the intended AMR home.** It was created from a Streamlit template and renamed/used as `AMR-project`; industrial code has not been checked in yet.
2. **Ignition remains the mission authority** (per product goal), with SQL as system of record for history/state.
3. **DXM is an I/O / lighting edge device**, not the master mission database (per product goal).
4. **Internal mock API contract** in `REST_API_CONTRACT.md` is ours until a real vendor API is known; the Fleet API Adapter will translate later.
5. **Default destination** for the prototype is `CRATING`, configurable.
6. **Stack light green/amber stage map** is not fully specified beyond blue=comms and red=fault overlay; Stage map for stack green/amber is proposed in `LIGHTING_SPECIFICATION.md` and needs operator/engineering approval.
7. **Long-press durations** (~2 s load-complete / fault-reset) are configurable defaults pending site preference.
8. **No vendor LIVE API credentials or endpoint specs** are in-repo; LIVE mode remains a stub until provided.

---

## Bottom line

Phase 1 status: **complete as analysis of an empty industrial baseline.**

Next step after stakeholder review of the six docs: approve the proposed architecture, then begin Phase 2 (formal state machine implementation artifacts) without rewriting nonexistent industrial code.
