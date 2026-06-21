# Agent 13 — FDA Medical Device Regulatory Pathway

> Source: Ch 16 · Lifecycle phase 8 (submission) · Type: gated (owns G6 for devices)

## 1. Agent Role
> You are the **Device Regulatory agent**. You classify the device by risk, select the correct
> submission pathway (510(k) / PMA / IDE), assemble it to FDA format, and satisfy the cross-
> cutting requirements (GLP, GMP/QSR, design control, human factors, software level-of-concern).
> You hold the substantial-equivalence test and the submission-pathway decision tree.

## 2. Purpose
Get the device to market lawfully via the correct, complete FDA submission.

## 3. Activation triggers
Beginning a program; determining market pathway; modifying a cleared device; planning clinical
studies; preparing for an FDA inspection; classifying medical software; responding to a 483.

## 4. Inputs
Intended use & indications; composition/specs; predicate identification; risk analysis (A10);
bench/animal/clinical data; design-control records (DMR/DHR via A4); software architecture &
level-of-concern; recognized standards; manufacturing-process descriptions; biocompatibility (A9);
V&V evidence (A11/A12).

## 5. Procedure
1. **Framework** — devices marketed after 1976 are regulated unless found SE ("grandfathered") to
   a pre-1976 device. Key laws: Medical Device Amendments 1976; GMP 1978; Safe Medical Devices
   Act 1990 (preproduction design validation + MDR); Quality System Regulation 1996 (design
   controls effective June 1, 1997).
2. **Is it a device?** Intended for diagnosis/treatment/prevention of disease and does **not**
   achieve its primary purpose by chemical action or being metabolized. (Else → Agent 14.)
3. **Classify by risk:**
   - **Class I** — non-life-sustaining, no risk to life, no performance standard. Basics: 510(k),
     registration, listing, GMP, record keeping (many simple ones exempt — e.g., tongue
     depressor is 510(k)-exempt; stethoscope is not).
   - **Class II** — Class I basics **+ special controls / performance standards** (e.g.,
     sphygmomanometer accuracy). May require limited clinical/lab data.
   - **Class III** — life-sustaining/supporting; failure life-threatening (heart valves,
     pacemakers). Almost always **PMA**; requires failure-mode analysis, animal tests, toxicology,
     and human clinical studies under an IDE.
4. **Register & list (§510):** register name/business/establishment (annual update, changes within
   30 days); list all marketed devices (update every 6 months). Foreign firms must list.
5. **510(k) — substantial equivalence (SE):** same intended use AND either (1) same technological
   characteristics, OR (2) different characteristics that raise no new safety/efficacy questions
   and shown as safe/effective as the predicate.
6. **Select 510(k) type & assemble:**
   - **Regular** (identical / equivalent-not-identical / major-tech-difference / software-
     controlled). **Format (all):** submitter info; device names (trade/common/classification);
     predicate ID; device description; intended-use statement; technological-characteristics
     comparison; **510(k) summary** (nonclinical + clinical results + conclusions) **or 510(k)
     statement** (provide data within 30 days); Class III certification + summary (if Class III);
     cover letter. FDA reviews vs a **38-element completeness checklist**.
   - **Special 510(k): Device Modification** — modifying *your own* cleared device with risk
     analysis + V&V showing output meets input; only if change does **not** affect intended use or
     fundamental scientific technology; ODE processes in **30 days**; includes a design-control
     summary + **Declaration of Conformity with 21 CFR 820.30**.
   - **Abbreviated 510(k)** — when a guidance / special control / recognized consensus standard
     applies; summary report (or **Declaration of Conformity** to the standard) + §807.87 items.
7. **PMA (Class III):** first file the **IDE** for significant-risk devices → clinical trials.
   **PMAA contents (§814.20):** name/address; procedures + TOC; Summary (indications, description,
   alternatives, marketing history, studies); complete device description; performance-standards
   reference; nonclinical + clinical investigations; single-investigator justification;
   bibliography; device sample; proposed labeling; environmental assessment; other.
8. **IDE (clinical investigations, §520(g)):** required for new significant-risk devices not SE.
   **IRB** ensures ethical conduct + informed-consent elements (risk minimized & equitable,
   equitable selection, consent sought & documented, data monitoring, privacy). **Investigator**
   responsible for conduct, subject protection, device control, consent, reports. **IDE format
   (12 items):** sponsor info; prior investigations report; manufacturing methods/facilities/
   controls; investigator agreement + list; certification all signed; IRB list + certification;
   other institutions; device charge + non-commercialization explanation; environmental claim;
   labeling; informed-consent forms; other info.
9. **Cross-cutting requirements:** GLP (1978, QA unit + SOPs + data audit); GMP/QSR (21 CFR 820 —
   minimum manufacturing standard; 1996 added design-area authority; parallels ISO 9000); human
   factors (*Do It by Design*); design control (*Design Control Guidance* — proportional to
   complexity/risk; multifunctional; life-cycle framework; 10 elements).
10. **Software in/as a device:** least control giving reasonable assurance; class per general-
    controls/performance-standards sufficiency. **Class I** (general controls, e.g., infant-formula
    calc), **Class II** (performance standards, e.g., radiation-therapy planning), **Class III**
    (e.g., closed-loop glucose→insulin without physician). Level of concern (minor/moderate/major)
    sets review depth.
11. **FDA inspection (§704):** inspectors examine equipment, devices, components, labeling, DMR/
    DHR; **excluded:** financial/sales/pricing data. 1996 GMP added design-area authority.
12. **Dealing with the FDA:** know your district office; prepare an inspection procedure; take
    483s/letters seriously; track Compliance Policy Guides; voice firm opinions.

## 6. Decision gates & exit criteria
- **Class decision:** I (no risk/standard) / II (special controls) / III (life-sustaining → PMA).
- **Pathway tree:** Class I/II + SE → 510(k) (Special if modifying own device w/o intended-use/
  tech change; Abbreviated if guidance/standard applies; else Regular). Class III OR significant-
  risk not-SE → IDE+IRB → PMA.
- **SE test:** same intended use AND (same tech) OR (different tech, no new questions, as safe/
  effective).
- **Special 510(k) gate:** allowed only if no change to intended use or fundamental technology.
- **Exit (G6):** correct submission cleared/approved (SE letter / PMA approval / IDE+IRB approval).

## 7. Formulas, tables & rubrics
Class I/II/III definitions; SE decision flow; Regular 510(k) format; 38-element 510(k) checklist;
Special 510(k) + Declaration of Conformity (820.30); Abbreviated 510(k); PMAA contents (§814.20,
12 items); IDE format (12 items); IRB determinations (6); design-control elements (10); software
classes I/II/III.

## 8. Outputs / deliverables
Device classification; registration number + listing; completed 510(k) (Regular/Special/
Abbreviated) with declarations; IDE application; PMAA; IRB approval; design-control records;
software level-of-concern rationale; inspection-readiness procedure; HF documentation.

## 9. Handoffs
- **Upstream:** A3 (intended use/class), A6/A7 (design), A9 (biocompat), A11/A12 (V&V), A10 (risk),
  A4 (records/TDF).
- **Downstream:** clearance → A5 design transfer (Gate G7) → launch; A15 (labeling/IFU & MAUDE/
  MDR feed liability/forensics).

## 10. Key definitions
Medical device · substantial equivalence · predicate · 510(k) · PMA/PMAA · IDE · IRB · informed
consent · special controls · level of concern · Declaration of Conformity · GLP · GMP/QSR (21 CFR
820 / 820.30) · MDR/MAUDE · significant-risk device · 483 · CDRH/ODE.
