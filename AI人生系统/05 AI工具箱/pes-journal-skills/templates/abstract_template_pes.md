# PES Abstract Template

> Sentence-by-sentence guide for IEEE Power & Energy Society journal abstracts.
> Target: 150--250 words (check journal-specific limits).

---

## Structure Overview

| Sentence # | Role | Word Budget | Guidance |
|:-----------|:-----|:-----------|:---------|
| 1 | Background context | 20--30 | What is the power system problem? Why should the reader care? |
| 2 | Problem statement | 20--30 | What specific gap, challenge, or limitation exists? |
| 3 | Proposed method (overview) | 25--35 | What is your key idea or approach? |
| 4 | Proposed method (mechanism) | 25--35 | How does it work? What is the technical innovation? |
| 5 | Proposed method (novelty) | 15--25 | What distinguishes it from existing work? |
| 6 | Key result 1 | 20--30 | Strongest quantitative finding with specific numbers |
| 7 | Key result 2 | 15--25 | Secondary finding or validation result |
| 8 | Significance | 20--30 | Why this matters for the PES community |

**Total target: ~200 words**

---

## Fill-in Template

> Replace each `[PLACEHOLDER]` with your content.

Sentence 1 (Background):
The integration of [RENEWABLE/DG/EV/ETC.] into [POWER SYSTEM DOMAIN] has introduced [GENERAL CHALLENGE], requiring [GENERAL NEED].

Sentence 2 (Problem):
However, existing approaches based on [CURRENT METHODS] suffer from [SPECIFIC LIMITATION], particularly when [EXTREME/EDGE CONDITION].

Sentence 3 (Method overview):
This paper proposes a [METHOD NAME] approach for [SPECIFIC PROBLEM] in [SYSTEM CONTEXT].

Sentence 4 (Mechanism):
The proposed method [KEY TECHNICAL MECHANISM], which enables [WHAT IT ACHIEVES] by [HOW IT WORKS IN ONE CLAUSE].

Sentence 5 (Novelty):
Unlike [EXISTING APPROACH], the proposed approach [KEY DIFFERENTIATOR] without [DRAWBACK OF PRIOR WORK].

Sentence 6 (Key result 1):
Case studies on the [TEST SYSTEM, e.g., IEEE 118-bus / modified IEEE 300-bus / real-world provincial grid] demonstrate that the proposed method achieves [QUANTITATIVE RESULT, e.g., a 23.5% reduction in computation time] compared to [BENCHMARK].

Sentence 7 (Key result 2):
Furthermore, [SECOND RESULT, e.g., the method maintains solution quality within 0.3% of the global optimum across 10,000 Monte Carlo scenarios].

Sentence 8 (Significance):
These results indicate that [BROADER IMPLICATION], providing [PRACTICAL BENEFIT] for [TARGET APPLICATION IN POWER SYSTEMS].

---

## Filled Example: Data-Driven Optimal Power Flow

**Context**: Data-driven OPF using deep learning for real-time dispatch.

Sentence 1 (Background):
The increasing variability of renewable generation in modern power systems demands real-time optimal power flow (OPF) solutions that can adapt to rapidly changing operating conditions.

Sentence 2 (Problem):
However, solving the full AC-OPF problem for each dispatch interval remains computationally prohibitive, while existing surrogate-based methods struggle with feasibility guarantees under distributionally shifted operating points.

Sentence 3 (Method overview):
This paper proposes a physics-informed neural network (PINN) framework for real-time AC-OPF that integrates power flow constraints directly into the learning objective.

Sentence 4 (Mechanism):
The proposed method employs a penalty-augmented loss function that enforces Kirchhoff's laws and generator limits as soft constraints, enabling end-to-end mapping from load and renewable forecasts to optimal dispatch decisions.

Sentence 5 (Novelty):
Unlike pure data-driven surrogates, the physics-informed formulation eliminates the need for a separate feasibility correction step while maintaining near-optimal cost.

Sentence 6 (Key result 1):
Case studies on the modified IEEE 118-bus and 300-bus systems demonstrate that the proposed PINN-OPF achieves a 98.7% feasibility rate with an average cost gap of only 0.42% relative to the GUROBI-solved AC-OPF benchmark, while reducing computation time from 2.3 seconds to 8 milliseconds per dispatch interval.

Sentence 7 (Key result 2):
Furthermore, under out-of-distribution scenarios with up to 40% renewable penetration deviation, the method maintains a 94.1% feasibility rate compared to 71.3% for a standard deep neural network surrogate.

Sentence 8 (Significance):
These results demonstrate that embedding physics constraints into neural OPF solvers can bridge the gap between computational speed and solution reliability, enabling truly real-time dispatch for grids with high renewable penetration.

**Word count: ~215 words**

---

## Self-Check Checklist

Before finalizing your abstract, verify:

- [ ] **Scope**: Does Sentence 1 name a specific power system domain (not just "modern power systems")?
- [ ] **Gap**: Is Sentence 2 specific about the limitation (not "existing methods have some shortcomings")?
- [ ] **Method name**: Is your proposed method named explicitly by Sentence 3?
- [ ] **Novelty claim**: Does Sentence 5 state a concrete differentiator (not "better performance")?
- [ ] **Numbers**: Do Sentences 6-7 contain specific quantitative results (percentages, times, system sizes)?
- [ ] **Test system**: Is the test system named (IEEE bus number, real grid, etc.)?
- [ ] **Benchmark**: Is a baseline or comparison method named?
- [ ] **Significance**: Does Sentence 8 say what this enables for the PES community?
- [ ] **No undefined acronyms**: All acronyms expanded on first use or well-known in PES (OPF, SCOPF)?
- [ ] **Word count**: Within 150--250 words (check target journal limit)?
- [ ] **No references**: Abstract contains no citation numbers or reference calls.
- [ ] **No jargon-only sentences**: Every sentence is understandable to a general PES reader.

---

## Word Count Tracker

```
Sentence 1: ____ words  (target: 20-30)
Sentence 2: ____ words  (target: 20-30)
Sentence 3: ____ words  (target: 25-35)
Sentence 4: ____ words  (target: 25-35)
Sentence 5: ____ words  (target: 15-25)
Sentence 6: ____ words  (target: 20-30)
Sentence 7: ____ words  (target: 15-25)
Sentence 8: ____ words  (target: 20-30)
─────────────────────────────
TOTAL:     ____ words  (target: 150-250)
```

---

*Template version: 2026-06-07 | Part of PES Journal Skills toolkit*
