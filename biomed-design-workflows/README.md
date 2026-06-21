# Biomedical Device Design — Hierarchical Workflow & Agent Library

A complete, agent-ready distillation of **King, Fries & Johnson — *Design of Biomedical
Devices and Systems*, 3rd Edition (CRC Press, 2015)**, restructured as a hierarchy of
reusable workflows. Every workflow is written as an **agent specification**: it can be read
by a human as a procedure, or dropped into a multi-agent system as the system prompt +
operating manual for one specialized agent.

---

## What this library is

The book describes the full medical-device development lifecycle — from idea to launch to
post-market — across 18 chapters. This library re-expresses that knowledge as:

1. **One Master Orchestrator** (`00-MASTER-ORCHESTRATOR.md`) — the top-level lifecycle: the
   phases, the **gates** between them, what runs concurrently, and which agent owns each
   phase. This is the "router."
2. **16 Agent modules** (`agents/`) — each a self-contained, deeply detailed workflow for one
   discipline, faithful to the book's *actual* methods, formulas, tables, and decision rules.

```
biomed-design-workflows/
├── README.md                              ← you are here
├── 00-MASTER-ORCHESTRATOR.md              ← lifecycle map, gates, routing, concurrency
└── agents/
    ├── 01-ideation-and-concept.md         (Ch 1–2)  Opportunity, design tools, concept selection
    ├── 02-team-project-management.md       (Ch 3)    Teams, reporting, data management
    ├── 03-product-definition.md            (Ch 4)    Device classification, QFD, requirements
    ├── 04-documentation-and-records.md     (Ch 5)    Specs, SQAP/SRS/SDD, DHF/DMR/DHR/TDF
    ├── 05-design-controls.md               (Ch 6)    Design input→output→V&V→transfer governance
    ├── 06-hardware-development.md          (Ch 7)    DFSS, robust design, DFMEA, axiomatic, reliability
    ├── 07-software-development.md          (Ch 8)    Architecture, RTM, coding, static analysis
    ├── 08-human-factors-and-industrial.md  (Ch 9–10) Usability process, UI spec, alarms, anthropometry
    ├── 09-biomaterials-biocompatibility.md (Ch 11)   ISO 10993 test-selection matrix
    ├── 10-risk-management.md               (Ch 12)   Hazard analysis, FMEA, FTA, ALARP
    ├── 11-testing.md                       (Ch 13)   Protocols, sample size, HALT/HASS/HAST
    ├── 12-reliability-data-analysis.md     (Ch 14)   MTBF, R(t), confidence limits, Weibull
    ├── 13-regulatory-devices.md            (Ch 16)   Classification, 510(k), PMA, IDE, QSR
    ├── 14-regulatory-drugs-nondevice.md    (Ch 17)   IND, clinical phases, combination products
    ├── 15-liability-and-forensics.md       (Ch 15)   Liability theories, accident investigation
    └── 16-biological-engineering.md        (Ch 18)   Living-system / nonhuman-subject designs
```

---

## How each agent module is structured

Every module in `agents/` follows the same 10-section template so it can be parsed
programmatically and used to instantiate an agent:

| Section | Purpose |
|---|---|
| **1. Agent Role** | System-prompt seed — the persona + mandate, ready to paste |
| **2. Purpose** | One-paragraph mission |
| **3. Activation triggers** | When the orchestrator (or a human) should invoke this agent |
| **4. Inputs** | Artifacts/data the agent consumes (the "design inputs" for this step) |
| **5. Procedure** | The book's actual method, hierarchical & numbered (the core) |
| **6. Decision gates & exit criteria** | The go/no-go logic — what must be true to pass |
| **7. Formulas, tables & rubrics** | Reproduced equations, scoring scales, matrices, templates |
| **8. Outputs / deliverables** | What the agent produces (becomes another agent's input) |
| **9. Handoffs** | Upstream producers and downstream consumers (the wiring) |
| **10. Key definitions** | Vocabulary the agent must use precisely |

---

## How to use it

**As a human playbook.** Start at `00-MASTER-ORCHESTRATOR.md`, find your lifecycle phase,
open the owning agent module, follow the Procedure, and check yourself against the Decision
gates before moving on.

**As an agent system.** Instantiate one agent per module using Section 1 as the system prompt
and Sections 4–10 as its operating manual. Use the Master Orchestrator as the controller: it
holds the gate logic and the artifact dependency graph (Section 9 of each module tells the
controller who feeds whom). Risk Management (Agent 10) and Design Controls (Agent 5) are
**cross-cutting** — they run concurrently and supervise the others.

**Fidelity note.** Content is drawn directly from the 3rd edition. Where a frequently-expected
item is *not* in the book (e.g., the quantitative RPN = S×O×D form of FMEA; Fitts's Law), the
module says so explicitly rather than inventing it — those are flagged `[NOT IN SOURCE]`.

---

## The lifecycle at a glance

```
        ┌─────────────────────────────────────────────────────────────────────┐
        │  CONCURRENT & CROSS-CUTTING:  Risk Management (A10) · Design Controls │
        │  (A5) governance · Documentation & Records (A4)                       │
        └─────────────────────────────────────────────────────────────────────┘
 IDEA ─► [A1 Ideation] ─►(feasibility gate)─► [A3 Product Definition] ─►(device-class +
 product-spec gate) ─► [A2 Team setup] ─► [A5 Design Input] ─► detailed design:
 { [A6 Hardware] ∥ [A7 Software] ∥ [A8 Human Factors/ID] ∥ [A9 Biomaterials] } ─►
 [A5 Design Output] ─►(design-review gate)─► [A11 Testing] + [A12 Reliability] ⇒
 Verification & Validation ─►(V&V gate)─► [A13/A14 Regulatory submission] ─►(clearance gate)─►
 [A5 Design Transfer] ─► LAUNCH ─► post-market: [A15 Liability/Forensics], surveillance
                         ▲
        SPECIAL TRACK: [A16 Biological Engineering] for living-system designs
```

See the Master Orchestrator for the gate definitions, concurrency rules, and the full
artifact dependency graph.
