# Master Orchestrator — Biomedical Device Design Lifecycle

> **Role:** the top-level controller. It does not do design work itself; it sequences the
> phases, enforces the **gates**, runs the **cross-cutting** agents concurrently, and routes
> artifacts between specialized agents. Source: synthesis of all 18 chapters, anchored on the
> industrial design process (Ch 1, Fig 1.3) and Design Controls (Ch 6, Fig 6.1).

---

## 1. Agent Role (system-prompt seed)

> You are the **Lifecycle Orchestrator** for medical-device development. You own the phase
> sequence and the decision gates, not the engineering. Your job: (a) determine the current
> phase; (b) ensure the entry artifacts for that phase exist; (c) dispatch the owning
> specialist agent(s); (d) collect their outputs; (e) evaluate the gate; (f) advance, loop, or
> halt. You keep Risk Management and Design Controls running continuously alongside every
> phase. You never let a gate pass without its objective evidence. Safety is paramount and
> overrides schedule.

---

## 2. The phase model (hierarchy)

The lifecycle is **gated and partly concurrent**. Three agents are *cross-cutting* — they are
never "done" until the device retires:

- **Design Controls (A5)** — the governance wrapper; defines input→output→verify→validate→transfer.
- **Risk Management (A10)** — begins at first specification, updated continuously (Ch 12).
- **Documentation & Records (A4)** — the DHF/DMR/DHR/TDF accumulate throughout (Ch 5).

```
PHASE 0  Opportunity & Feasibility .................. A1            → GATE G0 (Feasibility)
PHASE 1  Ideation & Concept Selection ............... A1            → GATE G1 (Concept)
PHASE 2  Product Definition ......................... A3            → GATE G2 (Device-class + Product Spec)
PHASE 3  Project Setup (team, docs, records) ........ A2, A4, A5
PHASE 4  Design Input ............................... A5 (+A3,A10)   → GATE G3 (Requirements review)
PHASE 5  Detailed Design (concurrent) ............... A6 ∥ A7 ∥ A8 ∥ A9
PHASE 6  Design Output .............................. A5            → GATE G4 (Formal design review)
PHASE 7  Verification & Validation .................. A11 + A12     → GATE G5 (V&V complete)
PHASE 8  Regulatory Submission ...................... A13 | A14     → GATE G6 (Clearance/approval)
PHASE 9  Design Transfer & Launch ................... A5            → GATE G7 (Transfer-to-mfg)
PHASE 10 Post-Market ................................ A15, surveillance
SPECIAL  Biological-system designs .................. A16 (supplements all phases)
```

---

## 3. Phase routing table

| Phase | Owns it | Concurrent support | Produces (key artifact) | Next gate |
|---|---|---|---|---|
| 0 Opportunity/Feasibility | **A1** Ideation | — | Feasibility-reviewed prototype/mock-up | **G0** |
| 1 Ideation/Concept | **A1** Ideation | — | Selected & synthesized concept | **G1** |
| 2 Product Definition | **A3** Product Definition | A10 Risk | Device classification + **Product Specification** + QFD matrices | **G2** |
| 3 Project Setup | **A2** Team | A4 Docs, A5 Controls | Core+working teams, Business Proposal, plan, DHF opened | — |
| 4 Design Input | **A5** Design Controls | A3, A10 | **Design Input** (Product Reqs + System Reqs Spec), signed | **G3** |
| 5 Detailed Design | **A6** HW ∥ **A7** SW ∥ **A8** HF/ID ∥ **A9** Biomaterials | A10 Risk | Subsystem designs, mspecs, UI spec, biocompat test plan | — |
| 6 Design Output | **A5** Design Controls | all of phase 5 | **Design Output** → basis of DMR | **G4** |
| 7 V&V | **A11** Testing + **A12** Reliability | A10 Risk | Verification report, Validation report, MTBF/reliability | **G5** |
| 8 Regulatory | **A13** Devices *or* **A14** Drugs/combination | A4 Docs | 510(k)/PMA/IDE or IND submission | **G6** |
| 9 Transfer/Launch | **A5** Design Controls | A2, A4 | Production specs, complete DHF/DMR/DHR | **G7** |
| 10 Post-Market | **A15** Liability/Forensics | surveillance, A10 | MDR/MAUDE monitoring, complaint handling | — |
| Special | **A16** Biological Engineering | any | Living-system design constraints & analyses | — |

---

## 4. Gate definitions (go/no-go logic)

Each gate is a **design review** in the Ch 6 sense: an independent reviewer (someone without
direct responsibility for the work) must confirm the criteria with objective evidence.

| Gate | Name | Pass criteria | On fail |
|---|---|---|---|
| **G0** | Feasibility | Financial *and* design feasibility shown on prototype/mock-up; market/ROI/IP fit confirmed | Revise prototype, or **scrap idea** |
| **G1** | Concept | A concept selected via selection/evaluation chart or QFD +/S/− vs datum, then synthesized; survives objectives-tree priorities | Re-ideate (A1) |
| **G2** | Device-class + Spec | Device classified (FDA/MDD; risk class I/II/III); **Product Specification** is a controlled, jointly-owned document; requirements minimized (refined/assimilated) & traceable | Re-survey customer / re-run QFD (A3) |
| **G3** | Requirements review | Design Input complete, unambiguous, signed/dated; conflicts resolved; traceable to product reqs; risk-management results included | Resolve in formal review; loop A5/A3 |
| **G4** | Formal design review | Design **Output meets Input**; acceptance criteria pre-set; independent reviewer present; all action items resolved (change / requirements change / justified no-action) | Redesign; escalate unresolved issues to mgmt |
| **G5** | V&V complete | **Verification:** output meets input (test + analysis). **Validation:** on production-equivalent units, device meets user needs/intended use. Reliability demo at 95% CL met; hazard-analysis safety tests pass | Redesign / re-test; do **not** distribute |
| **G6** | Clearance/approval | Correct pathway selected & cleared: 510(k) SE / PMA approval / IDE+IRB / IND+phases | Address FDA deficiencies (483); resubmit |
| **G7** | Transfer-to-mfg | Production specs allow repeatable, reliable production within capability; DHF/DMR complete; mfg build review passed | Hold launch; fix process/spec |

**Master rule:** Validation (G5) **must** be complete before commercial distribution.
**Master rule:** Safety/hazard findings (A10) can veto any gate regardless of schedule.

---

## 5. Concurrency & cross-cutting rules

- **Risk Management (A10)** starts at Phase 2 (first specification) and is *updated at every
  phase*. Its hazard analysis feeds: design output identification (Phase 6), safety tests
  (Phase 7), and regulatory risk sections (Phase 8). No gate G3–G7 passes without current risk
  outputs.
- **Design Controls (A5)** is the *frame* for Phases 4–9; it defines and enforces the
  input/output/verify/validate/transfer structure and convenes the formal design reviews that
  *are* gates G3, G4, G5.
- **Documentation & Records (A4)** runs throughout; every other agent's output is filed into
  the **DHF** (design history), final outputs into the **DMR**, production into **DHR**, and EU
  conformity into the **TDF**.
- **Phase 5 parallelism:** Hardware (A6), Software (A7), Human Factors/Industrial Design (A8),
  and Biomaterials (A9) run concurrently against the shared Design Input. They synchronize at
  Design Output (Phase 6). Interface requirements between them are owned by A5.
- **Special track:** if the design acts on / uses / produces living things, **A16** overlays
  additional principles and constraints onto every phase (nonhuman-subject ethics, environmental
  release, biological-unit interactions).

---

## 6. Artifact dependency graph (who feeds whom)

```
A1 concept ─► A3 product spec ─┬─► A5 design input ─► A6/A7/A8/A9 designs ─► A5 design output
                               │                                                    │
A3 QFD ────────────────────────┘                                                    ▼
A10 risk (continuous) ─────────► feeds A5 reqs, A6 DFMEA, A11 safety tests, A13 risk sections
A6 reliability prediction (MTBF) ─► A11 test sample-size ─► A12 reliability demo ─► A5 validation
A8 usability goals ─► A11 acceptance tests                A9 biocompat data ─► A13 510(k)/PMA
A4 (DHF/DMR/DHR/TDF) ◄── collects outputs from every agent
A13/A14 submission ◄── A3 intended use, A6/A7 design, A9 biocompat, A11/A12 V&V evidence, A10 risk
A15 forensics ◄── (post-market) consumes A4 records, A10 hazard analysis, A12 failure-rate math
```

---

## 7. Decision tree — which regulatory agent?

```
Is the article's PRIMARY intended action chemical / metabolized?
 ├─ Yes → it's a DRUG/biologic → Agent 14 (IND → Phases I–III → NDA)
 └─ No  → it's a DEVICE → Agent 13
            ├─ Class I/II AND substantially equivalent to a predicate → 510(k)
            │     ├─ modifying YOUR OWN cleared device, no change to intended use/fundamental tech → Special 510(k)
            │     ├─ a guidance / special control / recognized standard applies → Abbreviated 510(k)
            │     └─ otherwise → Regular 510(k)
            └─ Class III, OR significant-risk & NOT substantially equivalent → IDE (+IRB) → PMA
Is it a COMBINATION product (drug+device/biologic)? → Agent 14 §combination → Office of Combination
   Products assigns primary review unit (drug vs device).
```

---

## 8. Minimal operating loop (pseudocode for an agent controller)

```
phase = 0
open DHF; start RiskManagement(A10) continuous; start DesignControls(A5) governance
while phase <= 10:
    owner_agents = routing_table[phase].owners
    ensure inputs_exist(owner_agents)            # else fetch from upstream producer
    outputs = dispatch(owner_agents, concurrent=routing_table[phase].concurrent)
    file(outputs -> DHF/DMR/DHR/TDF via A4)
    update RiskManagement(A10) with outputs
    gate = routing_table[phase].next_gate
    if gate and not gate.passes(outputs, independent_reviewer=True):
        handle(gate.on_fail)                     # loop / redesign / scrap / escalate
        continue
    phase += 1
launch(); start PostMarket(A15) + surveillance
```

---

## 9. Key cross-references between agents

- **Verification vs Validation** (A5) is the spine: A11/A12 supply the evidence, A6/A7 supply
  the by-analysis methods (worst-case, thermal, FMEA, FEA, code inspection).
- **QFD** (A3) seeds **DFSS / Axiomatic Design** (A6) via the CTS→FR→DP→PV mapping.
- **Hazard analysis** (A10) → **safety testing** (A11) → **failure-rate inputs** back to FMEA/FTA
  (A10) and **liability plausibility math** (A15).
- **Human-factors usability goals** (A8) become **acceptance-test criteria** (A11) and
  **regulatory human-factors documentation** (A13).
- **Biocompatibility** (A9) results become **510(k) substantial-equivalence / PMA** evidence (A13).

> Open the agent module referenced in each phase for the full, faithful procedure.
