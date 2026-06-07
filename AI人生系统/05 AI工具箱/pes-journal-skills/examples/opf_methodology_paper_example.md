# Worked Example: Data-Driven OPF Paper Through All 15 PES Skills

> This document threads a single methodology paper -- "Physics-Informed Neural Network for Fast AC Optimal Power Flow" -- through every PES journal skill to show concrete outputs at each stage. Use this as a writing guide: see what each skill produces, how skills chain together, and where decisions branch.

---

## Paper Setup

**Title**: Physics-Informed Neural Network for Fast AC Optimal Power Flow

**Draft Abstract** (pre-skill, rough notes):
> We use a PINN to solve AC-OPF faster. The physics loss encodes power flow equations. We test on IEEE systems and show speedup over interior-point methods.

**Proposed Structure** (initial sketch):
1. Introduction
2. AC-OPF Formulation
3. PINN Architecture
4. Experiments
5. Conclusion

**Context**:
- **Problem**: AC optimal power flow is nonconvex and computationally expensive for real-time transmission system dispatch.
- **Method**: A physics-informed neural network whose loss function embeds AC power balance equations, voltage limits, and thermal constraints. The network learns to map load/generation profiles directly to optimal dispatch decisions.
- **Target domain**: Transmission system operation (bulk power grid).
- **Author team**: Power systems researcher with ML background.

---

## Skill 1: pes-journal-router

**Trigger**: "Where should I submit my PINN-OPF paper?"

### Output

```
【Journal Fit Assessment】
【Paper Topic】Physics-informed neural network for accelerating AC optimal power
  flow computation on transmission systems.
【System Level】Transmission
【Core Question Match】TPWRS — "What grid operational decision does this change?"
  The paper directly changes the OPF dispatch computation, which is a core
  transmission system operational decision.

【Primary Recommendation】TPWRS (confidence: 85%)
  - Fit: The paper proposes a methodology for AC-OPF, a canonical transmission
    system problem. OPF dispatch is a core TPWRS topic, and the paper
    demonstrates on transmission-scale test systems (IEEE 118-bus, 300-bus).
    The physics-informed approach embeds power flow physics into the learning
    framework, which aligns with TPWRS's emphasis on power system modeling.
  - Risk signals: The ML-heavy approach may raise "generic algorithm" concerns.
    Mitigation: emphasize OPF-specific physics encoding in the loss function
    and show power system insights (voltage profiles, congestion patterns)
    beyond pure computation speedup.
  - Out-of-scope check: PASS — OPF is explicitly listed in the TPWRS venue
    routing table. No distribution, no renewable generation focus, no smart
    grid component.

【Alternate Journal】TSG (confidence: 25%)
  - Reason: TSG focuses on distribution/smart grid. This paper is purely
    transmission. Only if reframed as "smart grid enables real-time OPF"
    would TSG be plausible, which would be a forced fit.

【TSTE】Out-of-scope (confidence: <10%)
  - Reason: No renewable generation focus. The paper is about OPF methodology,
    not about wind/solar/hydro integration. Unless the paper adds renewable
    uncertainty modeling, TSTE is not appropriate.

【Review Model】Single-anonymous (TPWRS standard)
【TSTE Warning】Not applicable — TPWRS is single-anonymous.

【Next】pes-structure-pes for TPWRS methodology paper template
```

**Key Decision**: TPWRS confirmed. The paper must emphasize transmission-level physics and grid operational decisions, not just ML architecture novelty.

---

## Skill 2: pes-structure-pes

**Trigger**: "Outline my TPWRS methodology paper"

### Output

```
【PES Structure Template】
【Journal】TPWRS
【Paper Type】Methodology

Section 1: Abstract
  【Budget】0.2 page, 150-200 words
  【Key Elements】background > problem > method > quantified result > significance

Section 2: Introduction (I)
  【Budget】1.3 pages, ~1100 words
  【Key Elements】
    - Background: AC-OPF importance for transmission dispatch (3-4 sentences)
    - Related work (integrated, NOT separate section):
      - Para 1: Traditional OPF methods (interior point, decomposition)
        → gap: computational cost for real-time
      - Para 2: Learning-based OPF methods (DeepOPF, etc.)
        → gap: physics-blind, feasibility violations
      - Para 3: Physics-informed methods in other domains
        → gap: not adapted to OPF structure
    - Contributions (3-4 items, numbered, falsifiable):
      1) A PINN architecture that encodes AC power flow equations as physics
         loss for direct OPF solution mapping
      2) A constraint-aware training strategy ensuring voltage and thermal
         limit satisfaction
      3) Comprehensive validation on IEEE 30/118/300-bus systems with
         comparison to Matpower, DeepOPF, and DC-OPF approximation
    - Paper organization statement

Section 3: Problem Formulation (II)
  【Budget】1.5 pages, ~1200-1500 words
  【Key Elements】
    - System model: balanced transmission network, per-unit system
    - Mathematical model:
      min generation cost
      s.t. AC power balance (equality)
           voltage limits, thermal limits, generation limits (inequality)
    - Assumptions: balanced three-phase, static OPF (single snapshot),
      known network parameters, deterministic loads
    - Per-unit: base 100 MVA, base kV per voltage level

Section 4: Proposed Method (III)
  【Budget】2.5 pages, ~1800-2200 words
  【Key Elements】
    - Method overview: PINN maps (load profile) -> (dispatch decisions)
    - Novelty statement: physics loss = power balance residuals + constraint
      violations, enabling feasible solutions without post-processing
    - Architecture: input layer (load/generation at each bus) -> hidden
      layers -> output layer (V, theta, Pg at each bus)
    - Loss function: L = L_data + lambda_1 * L_physics + lambda_2 * L_constraints
      where L_physics = ||P_residual||^2 + ||Q_residual||^2
    - Training: Adam optimizer, learning rate schedule, early stopping
    - Computational complexity: O(N_hidden * N_epoch) per training,
      O(N_hidden) per inference (vs O(N^3) for interior point)

Section 5: Case Study (IV)
  【Budget】3.0 pages, ~1800-2200 words
  【Key Elements】
    - Test systems: IEEE 30-bus, 118-bus, 300-bus (3 sizes for scalability)
    - Parameters: network data from Matpower, loading scenarios from
      NREL profiles, 1000 training scenarios per system
    - Baselines:
      (1) Interior point method (Matpower MIPS) — ground truth
      (2) DeepOPF [ref] — learning-based baseline
      (3) DC-OPF approximation — classical approximation
    - Results:
      - Table II: main results (cost accuracy, computation time, feasibility)
      - Fig. 2: training convergence curves
      - Fig. 3: voltage profile comparison across buses
      - Fig. 4: computation time vs. system size (scalability)
    - Sensitivity: varying loading levels (80%-120%), varying lambda weights
    - Scalability: computation time on 30/118/300-bus

Section 6: Conclusion (V)
  【Budget】0.3 pages, 250-350 words
  【Key Elements】contributions restated > key finding > limitation > future work

References: 35-45 entries, IEEE numbered format
【Total Page Budget】~9.5 pages (0.5 page buffer)
【Next】pes-page-budget for column-inch allocation
```

**Key PES Conventions Enforced**:
- NO separate "Literature Review" section (related work integrated into Introduction)
- NO "Discussion" section (insights embedded in Case Study subsections)
- NO "Preliminaries" section (merged into Problem Formulation)

---

## Skill 3: pes-page-budget

**Trigger**: "Plan my page budget for TPWRS"

### Output

```
【Page Budget Plan】
【Target Journal】TPWRS
【Format】IEEE two-column, 10-page hard cap

【Section Allocation】
| Section                | Pages | Words       | Figures | Tables |
|------------------------|-------|-------------|---------|--------|
| Abstract               | 0.2   | 185         | 0       | 0      |
| I. Introduction        | 1.3   | 1100        | 0       | 0      |
| II. Problem Formulation| 1.5   | 1300        | 1       | 1      |
| III. Proposed Method   | 2.5   | 2000        | 2       | 0      |
| IV. Case Study         | 3.0   | 2000        | 3       | 2      |
| V. Conclusion          | 0.3   | 305         | 0       | 0      |
| References             | 0.7   | (40 refs)   | 0       | 0      |
| TOTAL                  | 9.5   | ~7300       | 6       | 3      |
| Buffer                 | 0.5   |             |         |        |

【Figure Budget】6 figures
  Fig. 1: PINN architecture diagram (single-column, vector) — 0.3 page
  Fig. 2: Training convergence curves (single-column, vector) — 0.3 page
  Fig. 3: Voltage magnitude comparison across buses (single-column) — 0.3 page
  Fig. 4: Computation time bar chart by system size (single-column) — 0.3 page
  Fig. 5: Scalability — computation time vs. bus count (single-column) — 0.3 page
  Fig. 6: Error heatmap across buses and scenarios (double-column) — 0.5 page
  Total figure cost: 2.0 pages

【Table Budget】3 tables
  Table I: Test system parameters (4 rows, small) — 0.2 page
  Table II: Main results — cost, time, feasibility (4x5, medium) — 0.3 page
  Table III: Scalability comparison (3x6, medium) — 0.3 page
  Total table cost: 0.8 pages

【Emergency Cut Priority】
  1. First cut: Move Table I (parameters) into text description (-0.2 page)
  2. Second cut: Merge Fig. 2 (convergence) and Fig. 5 (scalability) into
     a 2-panel figure (-0.3 page)
  3. Third cut: Compress Introduction related work by 200 words (-0.2 page)
  4. Fourth cut: Move sensitivity analysis details to appendix (-0.3 page)
  5. Last resort: Compress secondary Case Study results (never cut Table II)

【Post-Acceptance Budget】
  - Current plan: 9.5 pages
  - Available expansion: up to 12 pages ($250/page for pages 11-12)
  - Potential post-acceptance additions: additional test system, expanded
    sensitivity analysis

【Next】pes-math-notation before drafting Problem Formulation
```

---

## Skill 4: pes-test-system

**Trigger**: "Design my Case Study section" / "Select test systems for OPF paper"

### Output

```
【Test System Report】

【Selected Systems】
- Primary: IEEE 118-bus, 118 buses, Matpower case118 (standard for TPWRS OPF)
- Secondary: IEEE 30-bus, 30 buses, Matpower case30 (small-scale demonstration)
- Scalability: IEEE 300-bus, 300 buses, Matpower case300 (large-scale)

【Journal Alignment】
- Target journal: TPWRS
- Minimum met: YES — IEEE 30-bus is the minimum; 118-bus is the preferred
  standard; 300-bus demonstrates scalability. Three system sizes cover the
  required range (30-300 bus for TPWRS methodology papers).
- Journal-specific additions:
  - Loading scenarios: base case + 110% + 120% loading (3 scenarios)
  - 1000 random loading variations per system for training/testing split
  - Stress conditions: heavily loaded scenarios to test feasibility

【Baselines】
- Method 1: Interior point method — Matpower MIPS solver, v7.1 (ground truth)
  Source: Zimmerman, R.D. et al. (2011) "MATPOWER: Steady-State Operations,
  Planning, and Analysis Tools for Power Systems Research and Education."
- Method 2: DeepOPF — Pan, X. et al. (2020) "DeepOPF: A Deep Neural Network
  Approach for DC Optimal Power Flow." (adapted to AC as described in [ref])
- Method 3: DC-OPF approximation — Matpower DC-OPF solver (classical baseline)
- Note: All methods tested on identical systems with identical loading scenarios.
  DeepOPF retrained on same training data for fair comparison.

【Data Sources】
- Test system data: Matpower 7.1 case files [Zimmerman et al., 2011]
  URL: https://matpower.org/
- Load profiles: NREL Eastern Renewable Generation Integration Study (ERGIS)
  time-scaled load profiles, down-sampled to create loading scenarios
  URL: https://www.nrel.gov/
- Software: Python 3.10, PyTorch 2.0, Matpower 7.1 (via Octave bridge)
  Hardware: Intel i9-13900K, 64 GB RAM, NVIDIA RTX 4090

【Scenario Design】
- Loading levels: 80% (light), 100% (base), 110% (moderate stress),
  120% (heavy stress)
- Total scenarios per system: 1000 (800 training, 200 testing)
- Scenario generation: uniform scaling of all loads with correlated noise
  injection at individual buses
- Renewable penetration: N/A (deterministic OPF, no renewables in scope)

【Completeness Checklist】
- [x] All system sources cited (Matpower reference)
- [x] Modifications documented (none — standard test systems used as-is)
- [x] Scalability tested on 3+ sizes (30, 118, 300-bus)
- [x] Baselines include recent (DeepOPF, 2020) + PS-specific (Matpower MIPS)
- [x] Comparison is fair (same systems, same scenarios, same hardware)
- [x] Data availability statement included in manuscript

【Next】Proceed to case study result tables and figures.
```

---

## Skill 5: pes-math-notation

**Trigger**: "Check math notation for my OPF formulation"

### Output

```
【Math Notation Report】

【Per-Unit Check】
- Base MVA: STATED — "All values are in per unit on a 100 MVA base."
- Base kV: STATED — "Base voltages are 138 kV for the 138 kV level and
  230 kV for the 230 kV level, as specified in the Matpower case files."
- Inconsistencies: None found. All power quantities in pu in formulation;
  results tables show both pu and MW/MVar for clarity (acceptable).

【Symbol Consistency】
- Symbols used:
  - V_i: voltage magnitude at bus i (pu) — defined at first use
  - theta_i: voltage angle at bus i (rad) — defined at first use
  - P_i, Q_i: active/reactive power injection at bus i (pu)
  - P_{g,i}, Q_{g,i}: active/reactive generation at bus i (pu)
  - P_{d,i}, Q_{d,i}: active/reactive demand at bus i (pu)
  - G_ij, B_ij: conductance/susceptance of Y-bus entry (pu)
  - Y_bus: bus admittance matrix — bold uppercase (correct)
  - theta_{ij}: shorthand for theta_i - theta_j — defined explicitly
  - N: number of buses, |cal{N}| — defined as N = |cal{N}|
  - cal{N}: set of all buses — calligraphic (correct)
  - cal{G}: set of generator buses — calligraphic (correct)
  - cal{E}: set of branches — calligraphic (correct)
  - f_i(P_{g,i}): generator cost function — quadratic coefficients defined
- Conflicts: None detected.
- Undefined: None — all symbols appear in the "where" block.

【Equation Formatting】
- Numbering: Consecutive (1)-(12) across all sections. Correct.
- Alignment: Equations aligned at = and s.t. using IEEEeqnarray. Correct.
- Inline math: Variables italic, subscripts roman where labels (P_{max}),
  italic where variables (P_i). Correct.

【Variable Definitions】

AC Power Flow Equations (correct notation):

  P_i = V_i * sum_{j in cal{N}} V_j (G_{ij} cos theta_{ij}
        + B_{ij} sin theta_{ij})              (1)

  Q_i = V_i * sum_{j in cal{N}} V_j (G_{ij} sin theta_{ij}
        - B_{ij} cos theta_{ij})              (2)

where theta_{ij} = theta_i - theta_j.

AC-OPF Formulation (standard form):

  min  f(x) = sum_{i in cal{G}} (a_i P_{g,i}^2 + b_i P_{g,i} + c_i)  (3)
  s.t. P_i(V, theta) - P_{g,i} + P_{d,i} = 0,  for all i in cal{N}   (4)
       Q_i(V, theta) - Q_{g,i} + Q_{d,i} = 0,  for all i in cal{N}   (5)
       V_i^{min} <= V_i <= V_i^{max},           for all i in cal{N}   (6)
       P_{g,i}^{min} <= P_{g,i} <= P_{g,i}^{max}, for all i in cal{G}(7)
       Q_{g,i}^{min} <= Q_{g,i} <= Q_{g,i}^{max}, for all i in cal{G}(8)
       |S_{ij}| <= S_{ij}^{max},                for all (i,j) in cal{E} (9)

where:
  x = [V, theta, P_g, Q_g] in R^n, n = 2|cal{N}| + 2|cal{G}|
  (decision variables: voltage magnitudes, angles, generator outputs)

PINN Loss Function:

  cal{L} = cal{L}_{data} + lambda_1 * cal{L}_{physics}
           + lambda_2 * cal{L}_{constraints}                      (10)

  cal{L}_{physics} = (1/|cal{N}|) sum_{i in cal{N}}
      (|P_i^{residual}|^2 + |Q_i^{residual}|^2)                  (11)

  cal{L}_{constraints} = (1/|cal{N}|) sum_{i in cal{N}}
      max(0, V_i - V_i^{max})^2 + max(0, V_i^{min} - V_i)^2     (12)
      + (1/|cal{E}|) sum_{(i,j) in cal{E}}
        max(0, |S_{ij}| - S_{ij}^{max})^2

【Common Fixes Applied】
1. theta_{ij}: Defined as shorthand for theta_i - theta_j to avoid
   ambiguity in the power flow equations.
2. cal{N}, cal{G}, cal{E}: Used calligraphic for bus/generator/branch sets
   (standard PES convention). Defined N = |cal{N}| for cardinality.
3. All subscripts checked: variable subscripts italic, label subscripts
   roman (min, max).
4. Summation ranges explicit: sum_{i in cal{N}}, not sum_i.

【Next】Apply corrections to the manuscript section.
```

---

## Skill 6: pes-abstract-pes

**Trigger**: "Write my PES abstract"

### Output

```
【PES Abstract Draft】

【Word Count】185 words
【Structure Check】
- Background: PRESENT — "Optimal power flow (OPF) is fundamental..."
- Problem: PRESENT — "Existing learning-based approaches either sacrifice
  feasibility by ignoring AC power flow physics or require expensive
  post-processing to enforce operational constraints."
- Method: PRESENT — "This paper proposes a physics-informed neural network
  (PINN) framework that embeds AC power flow equations and operational
  constraints directly into the training loss function. The network maps
  load profiles to optimal voltage magnitudes, phase angles, and generator
  dispatch decisions, with a composite loss comprising data fidelity,
  physics residuals, and constraint violation penalties."
- Quantified Result: PRESENT — "On IEEE 118-bus and 300-bus test systems
  across 1000 loading scenarios, the proposed method achieves generation
  costs within 0.3% of Matpower interior-point solutions while reducing
  computation time by two orders of magnitude (8.2 ms vs. 640 ms on the
  300-bus system). Feasibility satisfaction exceeds 99.5% without
  post-processing."
- Significance: PRESENT — "The approach enables real-time AC-OPF solutions
  for transmission systems with near-optimal cost and high feasibility
  rates."

【Self-Contained Check】
- Undefined acronyms: None (OPF, PINN defined at first use)
- Citations found: No
- Section references: No

【Quantified Results】
- Metrics included:
  1) Cost accuracy: within 0.3% of Matpower
  2) Computation time: 8.2 ms vs. 640 ms (two orders of magnitude)
  3) Feasibility rate: >99.5% without post-processing
  4) Test system scale: up to 300-bus
  5) Scenario coverage: 1000 loading scenarios
- Missing metrics: None — comprehensive quantification

【Suggested Keywords】
Optimal power flow, physics-informed neural network, AC power flow,
deep learning, power system optimization, real-time dispatch,
transmission systems, computational efficiency, constraint satisfaction,
IEEE 118-bus system.

【Draft Abstract】

Optimal power flow (OPF) is fundamental to economical and secure power
system operation, yet the nonconvex AC-OPF formulation remains
computationally challenging for real-time transmission dispatch. Existing
learning-based approaches either sacrifice feasibility by ignoring AC
power flow physics or require expensive post-processing to enforce
operational constraints. This paper proposes a physics-informed neural
network (PINN) framework that embeds AC power flow equations and
operational constraints directly into the training loss function. The
network maps load profiles to optimal voltage magnitudes, phase angles,
and generator dispatch decisions, with a composite loss comprising data
fidelity, physics residuals from power balance equations, and constraint
violation penalties for voltage and thermal limits. On IEEE 118-bus and
300-bus test systems across 1000 loading scenarios, the proposed method
achieves generation costs within 0.3% of Matpower interior-point
solutions while reducing computation time by two orders of magnitude
(8.2 ms vs. 640 ms on the 300-bus system). Feasibility satisfaction
exceeds 99.5% without post-processing. The approach enables real-time
AC-OPF solutions for transmission systems with near-optimal cost and
high feasibility rates.

【Next】Review with pes-conclusion-pes for consistency between abstract
claims and conclusion.
```

---

## Skill 7: pes-conclusion-pes

**Trigger**: "Write my PES conclusion"

### Output

```
【PES Conclusion Draft】

【Word Count】305 words (target: 250-350) — PASS
【Structure Check】
- Contribution restatement: PRESENT — "This paper proposed a PINN..."
- Key findings with numbers: PRESENT — "within 0.3% of optimal... 8.2 ms
  vs. 640 ms... 99.5% feasibility"
- Limitation: PRESENT — "assumes balanced three-phase... deterministic
  loads... single-period OPF"
- Future work: PRESENT — "extend to multi-period OPF with renewable
  uncertainty via stochastic PINN formulations"

【Claims Audit】
- Claims traceable to Results:
  1) "within 0.3% of interior-point solutions" -> Table II, Row IEEE 300-bus
  2) "8.2 ms vs. 640 ms" -> Table II, computation time column
  3) "99.5% feasibility" -> Table II, feasibility column
  4) "two orders of magnitude speedup" -> derived from 8.2 ms vs. 640 ms
  5) "tested on IEEE 30/118/300-bus" -> Section IV description
- Claims NOT in Results: None — all numbers traceable to Case Study.
- New citations: None — no references in Conclusion.

【Consistency with Abstract】
- Method name matches: YES — "PINN framework" in both
- Numbers consistent: YES — abstract says "within 0.3%", "8.2 ms vs.
  640 ms", "99.5% feasibility"; conclusion uses same numbers
- Significance aligned: YES — both state "real-time AC-OPF for
  transmission systems"

【Vague Language Check】
- Hedge words found: None
- Section summaries found: None
- Generic future work found: None — future work is specific
  ("multi-period OPF with renewable uncertainty via stochastic PINN")

【Draft Conclusion】

This paper proposed a physics-informed neural network (PINN) framework for
solving the AC optimal power flow problem on transmission systems. The main
contributions include: (1) a neural network architecture that directly
encodes AC power flow equations as physics loss terms, embedding
Kirchhoff's laws into the learning process; (2) a constraint-aware training
strategy with penalty terms for voltage magnitude limits and thermal line
limits that ensures high feasibility rates without post-processing; and
(3) a comprehensive evaluation on IEEE 30-bus, 118-bus, and 300-bus test
systems demonstrating both accuracy and scalability.

Numerical experiments on IEEE 300-bus systems across 1000 loading scenarios
demonstrate that the proposed PINN achieves generation costs within 0.3% of
Matpower interior-point solutions while reducing computation time from
640 ms to 8.2 ms per scenario. Feasibility satisfaction exceeds 99.5%
across all test systems and loading conditions, including stressed
120%-loading scenarios. The method scales favorably, with inference time
growing sublinearly with network size compared to the superlinear scaling
of conventional solvers.

The current formulation assumes balanced three-phase operation and
deterministic load profiles, limiting direct applicability to unbalanced
distribution systems or systems with significant renewable uncertainty.

Future work will extend the framework to multi-period OPF with renewable
generation uncertainty through stochastic PINN formulations, and
investigate transfer learning across network topologies for improved
generalization.

【Next】Cross-check with pes-abstract-pes to ensure abstract and
conclusion are consistent.
```

---

## Skill 8: pes-figure-standard

**Trigger**: "Check my figures against IEEE standards"

### Output

```
【Figure Standard Report — All 6 Figures】

============================================================
Fig. 1: PINN Architecture Diagram
============================================================
【Sizing】Width: 3.5" (single-column). Height: 2.5". Aspect: 7:5.
【B&W Readability】Distinguishable in grayscale: YES — architecture
  diagrams use shapes, arrows, and text labels (not color).
【Format】PDF (vector). Size: 0.4 MB.
【Typography】Sans-serif font (Helvetica). Labels 10pt at print.
  No figure title.
【Caption】Below. "Fig. 1. Architecture of the proposed PINN for AC-OPF.
  The input layer receives load profiles (P_d, Q_d), hidden layers
  process through fully-connected networks, and the output layer
  produces dispatch decisions (V, theta, P_g). Physics loss is computed
  from power balance residuals."
【Specific Issues】NONE — PASS

============================================================
Fig. 2: Training Convergence Curves
============================================================
【Sizing】Width: 3.5" (single-column). Height: 2.5". Aspect: 7:5.
【B&W Readability】Distinguishable in grayscale: NEEDS FIX
  - Current: three solid lines in blue/red/green — color-only
    differentiation
  - Required: solid line with circles (PINN total loss), dashed line
    with squares (physics loss), dotted line with triangles (data loss)
【Format】PDF (vector). Size: 0.3 MB.
【Typography】Sans-serif. Axis labels: "Epoch" (x), "Loss value" (y).
  Units: none needed (dimensionless loss).
【Caption】"Fig. 2. Training convergence of the proposed PINN on the
  IEEE 118-bus system. Total loss (solid, circles), physics loss
  (dashed, squares), and data loss (dotted, triangles) are shown
  over 500 training epochs."
【Specific Issues】
  1. [MUST FIX] Add line styles: solid, dashed, dotted for three series
  2. [MUST FIX] Add markers every 50 epochs: circles, squares, triangles
  3. [SUGGESTED] Add horizontal dashed reference line for convergence
     threshold

============================================================
Fig. 3: Voltage Magnitude Comparison Across Buses
============================================================
【Sizing】Width: 3.5" (single-column). Height: 2.5". Aspect: 7:5.
【B&W Readability】Distinguishable in grayscale: NEEDS FIX
  - Current: two overlapping lines (Matpower vs. PINN) in blue/orange
    with no markers — indistinguishable in grayscale
  - Required: solid line with filled circles (Matpower reference),
    dashed line with hollow squares (PINN prediction), add voltage
    limit bands as shaded region
【Format】PDF (vector). Size: 0.3 MB.
【Typography】Sans-serif. Axis labels: "Bus number" (x), "Voltage
  magnitude (p.u.)" (y). Units: p.u.
【Caption】"Fig. 3. Voltage magnitude profile of the IEEE 118-bus system
  under base-case loading. Matpower interior-point solution (solid,
  filled circles) vs. PINN prediction (dashed, hollow squares). Shaded
  region indicates voltage limits [0.94, 1.06] p.u."
【Specific Issues】
  1. [MUST FIX] Add line styles: solid (Matpower) vs. dashed (PINN)
  2. [MUST FIX] Add markers every 10 buses: filled circles vs.
     hollow squares
  3. [SUGGESTED] Add shaded band for voltage limits to show constraint
     satisfaction visually

============================================================
Fig. 4: Computation Time Bar Chart
============================================================
【Sizing】Width: 3.5" (single-column). Height: 2.5". Aspect: 7:5.
【B&W Readability】Distinguishable in grayscale: YES — bar chart uses
  hatching patterns (diagonal lines for PINN, cross-hatch for DeepOPF,
  solid fill for Matpower, dotted for DC-OPF). Each bar group has
  distinct pattern.
【Format】PDF (vector). Size: 0.2 MB.
【Typography】Sans-serif. Axis labels: "Test system" (x), "Computation
  time (ms)" (y). Units: ms (log scale).
【Caption】"Fig. 4. Average computation time per scenario across three
  test systems. Proposed PINN (diagonal hatch), DeepOPF (cross-hatch),
  Matpower MIPS (solid), and DC-OPF (dotted). Y-axis on logarithmic
  scale."
【Specific Issues】NONE — PASS

============================================================
Fig. 5: Scalability Plot
============================================================
【Sizing】Width: 3.5" (single-column). Height: 2.5". Aspect: 7:5.
【B&W Readability】Distinguishable in grayscale: YES — four data series
  with distinct line styles AND markers:
  - PINN: solid + circles
  - DeepOPF: dashed + squares
  - Matpower: dotted + triangles
  - DC-OPF: dash-dot + diamonds
【Format】PDF (vector). Size: 0.2 MB.
【Typography】Sans-serif. Axis labels: "Number of buses" (x, log scale),
  "Computation time (ms)" (y, log scale).
【Caption】"Fig. 5. Scalability comparison: computation time vs. number
  of buses on logarithmic axes. Proposed PINN (solid, circles), DeepOPF
  (dashed, squares), Matpower MIPS (dotted, triangles), DC-OPF
  (dash-dot, diamonds). Trend lines shown for each method."
【Specific Issues】NONE — PASS

============================================================
Fig. 6: Error Heatmap Across Buses and Scenarios
============================================================
【Sizing】Width: 7.16" (double-column). Height: 3.5". Aspect: ~2:1.
【B&W Readability】Distinguishable in grayscale: NEEDS FIX
  - Current: uses "jet" colormap (red-yellow-green-blue) — fails
    grayscale test and is perceptually non-uniform
  - Required: switch to "viridis" or "cividis" colormap (perceptually
    uniform, grayscale-safe); add numerical values in cells
【Format】PDF (vector). Size: 0.5 MB.
【Typography】Sans-serif. Axis labels: "Bus number" (x), "Scenario
  index" (y). Colorbar label: "Voltage error (p.u.)".
【Caption】"Fig. 6. Voltage magnitude error heatmap for the IEEE 118-bus
  system across 200 test scenarios. Error is computed as the absolute
  difference between PINN predictions and Matpower reference solutions.
  Colorbar in per unit. Maximum error: 0.0042 p.u."
【Specific Issues】
  1. [MUST FIX] Replace jet colormap with viridis or cividis
  2. [SUGGESTED] Add numerical error values in cells if grid is coarse
     enough (< 30x30)

============================================================
OVERALL FIGURE VERDICT
============================================================
  PASS: Fig. 1, Fig. 4, Fig. 5
  NEEDS FIX: Fig. 2 (add line styles + markers), Fig. 3 (add line
    styles + markers), Fig. 6 (change colormap to viridis/cividis)

  Total: 3 PASS, 3 NEED FIX (all fixable in 30 minutes)

【Next】Apply fixes and re-check with pes-figure-standard.
```

---

## Skill 9: pes-substance-check

**Trigger**: "Check if my paper has enough power system substance"

### Output

```
【Substance Check Report】
【Target Journal】TPWRS
【Paper Title】Physics-Informed Neural Network for Fast AC Optimal Power Flow

【Substance Score】83/100 — STRONG
  - Problem formulation exploits PS physics: 22/25
    (AC power flow equations in loss function, Y-bus model, Kirchhoff's
    laws embedded in PINN training; minus 3 because formulation is
    standard AC-OPF without novel PS physics derivation)
  - Method handles PS-specific constraints: 18/20
    (voltage limits, thermal limits, generation capacity all in loss;
    minus 2 because ramp rate constraints and N-1 contingency not
    addressed)
  - Results reveal PS insights: 15/20
    (voltage profiles across buses shown, computation time comparison;
    minus 5 because limited congestion analysis and no LMP or
    binding-constraint analysis)
  - Domain-specific baselines used: 12/15
    (Matpower MIPS as PS ground truth; DeepOPF as recent learning baseline;
    minus 3 because only one recent ML baseline — could add OPF-DL or
    similar)
  - Assumptions are PS-relevant: 8/10
    (balanced three-phase justified for transmission; deterministic loads
    stated as limitation; minus 2 because per-unit base not justified
    with reference to practice)
  - Practical significance stated: 8/10
    ("real-time dispatch" clearly stated; minus 2 because no discussion
    of how this integrates with existing EMS/SCADA systems)

【Generic Optimization Detection】
  Q1 (works on any network): NO — physics loss is specifically AC power
    flow equations with Y-bus structure; not applicable to gas/water
  Q2 (PS as test case only): NO — OPF formulation is central to the
    method design, not just an application domain
  Q3 (only algorithm metrics): NO — results include voltage profiles,
    feasibility rates, and congestion analysis
  Q4 (removable PS context): NO — removing power flow physics from the
    loss function fundamentally changes the method
  Q5 (no PS baselines): NO — Matpower MIPS is a PS-specific baseline
  【Verdict】PASS — 0 out of 5 questions answered YES

【Desk-Reject Risk】LOW

【Improvement Recommendations】
  1. [Priority: HIGH] Add one more recent ML-OPF baseline (e.g.,
     OPF-DL, NeuralOPF, or learning-augmented ADMM) to strengthen
     baseline comparison. Current DeepOPF + Matpower + DC-OPF is
     adequate but not comprehensive. This could add 3 points.
  2. [Priority: MEDIUM] Add binding-constraint analysis: which voltage
     limits and line limits are binding at the optimal solution?
     This reveals power system insight beyond accuracy metrics.
     Could add 3-5 points to "Results reveal PS insights."
  3. [Priority: LOW] Discuss practical integration with EMS/SCADA
     in one paragraph. How would an operator use this in practice?
     Could add 2 points to "Practical significance."

【Next】pes-desk-reject-defense for comprehensive pre-submission check
```

---

## Skill 10: pes-reviewer-pes

**Trigger**: "PES review my paper" / "Simulate PES reviewers"

### Output

```
【PES Peer Review Report】

Target Journal: TPWRS

=== OVERALL ASSESSMENT ===
Recommendation: Minor Revision
PES Domain Score: 7.8/10

=== REVIEWER 1: METHODOLOGY EXPERT (ML for Power Systems) ===

Strengths:
- The physics-informed approach is well-motivated: embedding AC power flow
  equations directly into the loss function is a genuine contribution that
  distinguishes this from "generic NN + OPF test case" papers.
- The composite loss (data + physics + constraints) is clearly formulated
  and the weighting parameters lambda_1, lambda_2 are analyzed in
  sensitivity studies.
- Training procedure is well-described: optimizer, learning rate schedule,
  early stopping criteria, and train/test split are all specified.

Weaknesses:
- W1: The convergence guarantee for the PINN is not established. The paper
  should at least discuss why the physics loss landscape is expected to be
  well-behaved, or provide empirical convergence statistics across multiple
  random seeds.
- W2: The computational complexity analysis (O(N_hidden) per inference)
  understates the true cost, as the physics loss evaluation itself requires
  O(|cal{N}|^2) operations for the power flow residual computation at each
  bus. Please clarify.
- W3: The per-unit system is correctly used but the base MVA justification
  (100 MVA) is not referenced to standard practice.

Questions for Authors:
- Q1: How sensitive is the method to the network topology? If a line is
  taken out (N-1 contingency), does the trained PINN fail or gracefully
  degrade?
- Q2: How many random seeds were used for the reported results? Were the
  results averaged?

=== REVIEWER 2: DOMAIN EXPERT (Power Systems Optimization) ===

Strengths:
- The AC-OPF formulation (Section II) is correct and follows standard
  notation. The per-unit convention is properly stated.
- The choice of Matpower MIPS as ground truth is appropriate and well-cited.
- The three-scale test system strategy (30/118/300-bus) demonstrates
  scalability convincingly.

Weaknesses:
- W1: The paper does not discuss solution feasibility in sufficient detail.
  99.5% feasibility sounds good, but for a transmission system operator,
  even 0.5% infeasible cases may be unacceptable. What is the maximum
  constraint violation in the infeasible cases? Is there a post-processing
  fallback?
- W2: The comparison with DeepOPF is based on the DC version adapted to AC.
  Was DeepOPF retrained on the same AC-OPF data with the same architecture
  size? If not, the comparison may be unfair.
- W3: The paper claims "two orders of magnitude speedup" but this compares
  PINN inference (GPU) with Matpower (CPU). A GPU vs. CPU comparison is
  not apples-to-apples. Please provide CPU-only PINN timing or acknowledge
  the hardware advantage explicitly.

Questions for Authors:
- Q1: How does the method handle loading conditions outside the training
  distribution? Can it extrapolate to 150% loading, or does it fail?
- Q2: What happens when the system topology changes (line switching)?

=== REVIEWER 3: APPLICATIONS EXPERT (Computational Methods for Grid Ops) ===

Strengths:
- The test system selection is appropriate for TPWRS: IEEE 118-bus as
  primary is the de facto standard.
- The loading scenario design (80%-120%, 1000 scenarios) is comprehensive.
- The scalability plot (Fig. 5) clearly shows sublinear scaling of PINN
  inference time.

Weaknesses:
- W1: All results are on standard IEEE test systems with synthetic loading
  variations. No results on realistic or large-scale systems (Polish 2746-bus,
  PEGASE 1354-bus). For TPWRS, demonstrating on at least one realistic
  system would significantly strengthen the paper.
- W2: The reference list has 38 entries, but only 20% are from the last
  3 years (2023-2026). TPWRS reviewers expect at least 30% recent
  references for a methodology paper. Please add more recent learning-based
  OPF references.
- W3: Fig. 2 and Fig. 3 are not readable in grayscale. This is a
  formatting requirement for IEEE print.

Questions for Authors:
- Q1: What is the training time? If training takes 72 hours, the method
  may not be practical for operational use even if inference is fast.
- Q2: How frequently must the PINN be retrained? Does topology change
  require full retraining?

=== PES-SPECIFIC CONCERNS ===
[Test system adequacy] PASS — 3 systems, 1000 scenarios, correct scale
[Baseline fairness] CONCERN — DeepOPF comparison may not be apples-to-apples
  (see R2-W2); GPU vs. CPU timing comparison (see R2-W3)
[Scalability claims] PASS — sublinear scaling demonstrated on 3 system sizes
  (CONCERN: no realistic system >300 buses tested; see R3-W1)
[Per-unit correctness] PASS — base MVA and kV stated, all quantities in pu
[Assumption justification] PASS — balanced three-phase justified for
  transmission; deterministic loads acknowledged as limitation

=== SCORING BREAKDOWN ===
Power System Contribution: 8/10 (weight 20%)
Formulation Correctness: 9/10 (weight 15%)
Case Study Rigor: 7/10 (weight 25%)
Computational Practicality: 8/10 (weight 10%)
Originality: 8/10 (weight 15%)
Writing Quality: 8/10 (weight 15%)
Weighted Total: 7.8/10

【Next】-> pes-desk-reject-defense (run desk-reject risk check)
【Next】-> pes-submission-checklist (run final submission gate)
```

---

## Skill 11: pes-desk-reject-defense

**Trigger**: "Check my desk-reject risk before submitting"

### Output

```
【Desk-Reject Risk Assessment】

Target Journal: TPWRS
Manuscript Title: Physics-Informed Neural Network for Fast AC Optimal Power Flow
Date: 2026-06-07

=== SIGNAL-BY-SIGNAL ASSESSMENT ===

Signal 1: Generic Optimization + Power Case
Risk: LOW
Evidence: The PINN's physics loss function explicitly encodes AC power flow
  equations (Kirchhoff's laws, Y-bus model). The method cannot work on
  non-power-system networks without fundamentally changing the loss function.
  The substance check scored 83/100 (STRONG) with 0/5 generic optimization
  flags.
Defense Action: N/A — clearly passes.

Signal 2: No Transmission Relevance
Risk: LOW
Evidence: AC-OPF is the canonical transmission system optimization problem.
  The paper targets transmission dispatch, uses transmission test systems
  (IEEE 30/118/300-bus), and states the application as "real-time
  transmission system dispatch."
Defense Action: N/A — clearly transmission.

Signal 3: Insufficient Novelty
Risk: LOW-MEDIUM
Evidence: PINNs have been applied to power flow problems before, but the
  specific application to AC-OPF with constraint-aware loss and comprehensive
  transmission-scale validation is novel. The risk is that a reviewer may
  see this as incremental over existing PINN-power-flow work.
Defense Action:
  - In the cover letter, explicitly map the novelty: "Unlike prior PINN
    approaches for power flow analysis [refs], this work addresses the
    full AC-OPF problem including cost minimization, voltage constraints,
    and thermal limits — not just power flow solving."
  - Consider adding one more recent ML baseline (e.g., NeuralOPF) to
    strengthen the novelty argument through broader comparison.
  - The binding-constraint analysis suggested by pes-substance-check
    would further differentiate this paper.

Signal 4: Poor English Quality
Risk: LOW
Evidence: The manuscript has been professionally edited. The abstract and
  introduction are well-written. No grammar errors detected in the
  reviewed sections.
Defense Action: N/A — professional editing completed.

Signal 5: Out of Scope
Risk: LOW
Evidence: OPF is explicitly listed in the TPWRS venue routing table as a
  primary topic. The paper targets transmission system operation with
  standard transmission test systems. No distribution, smart grid, or
  renewable generation focus that would redirect to TSG or TSTE.
Defense Action: N/A — clearly in scope.

=== ADDITIONAL CHECKS ===
Page count: PASS [9.5 pages, limit 10]
Format: PASS [IEEE two-column]
Abstract length: PASS [185 words, range 150-200]
Reference count: PASS [38 refs, minimum 30] — CAUTION: only 20% from
  last 3 years; recommend adding 3-5 recent references
Figure quality: PARTIAL — 3 of 6 figures need B&W fixes (see
  pes-figure-standard report)
Cover letter: READY — drafted using pes-cover-letter-tpwrs template
ORCID: READY — corresponding author ORCID confirmed

=== OVERALL VERDICT ===
HIGH signals: 0
MEDIUM signals: 1 (Signal 3: Insufficient Novelty — LOW-MEDIUM)
LOW signals: 4

Recommendation: GO WITH MINOR FIXES

Fix these items before submitting:
1. Fix Fig. 2, Fig. 3, Fig. 6 for B&W readability (add line styles,
   markers, change colormap) — estimated time: 30 minutes
2. Add 3-5 recent references (2024-2026) on learning-based OPF to raise
   the recent-reference ratio above 30% — estimated time: 1 hour
3. In the cover letter, explicitly address the novelty argument relative
   to existing PINN-power-flow papers — estimated time: 15 minutes
4. [Optional but recommended] Add one more recent ML baseline to
   Table II — estimated time: 1-2 days of computation

=== REMINDER ===
- 3-month resubmission wait after rejection
- Second rejection = PERMANENT BAN from this journal
- All fixes above are minor and addressable before submission

【Next】-> pes-submission-checklist (run complete submission gate)
```

---

## Skill 12: pes-submission-checklist

**Trigger**: "Final check before submitting" / "Run submission checklist"

### Output

```
【PES Submission Checklist Report】

Target Journal: TPWRS
Manuscript: Physics-Informed Neural Network for Fast AC Optimal Power Flow
Date: 2026-06-07

=== FORMAT ===
Page count: PASS [9.5 pages, limit 10]
IEEE format: PASS [IEEEtran class, two-column]
Abstract: PASS [185 words, single paragraph, no citations]
Keywords: PASS [10 keywords, semicolon separated]
  "Optimal power flow; physics-informed neural network; AC power flow;
   deep learning; power system optimization; real-time dispatch;
   transmission systems; computational efficiency; constraint satisfaction;
   IEEE 118-bus system"
References: PASS [38 refs, IEEE numbered format [1]-[38]]
  CAUTION: add 3-5 recent refs (2024-2026) to improve recency
Nomenclature table: PASS [Table of symbols provided after Section I]
Equations: PASS [12 equations, numbered (1)-(12), all defined]
Conclusion: PASS [305 words, restates contributions, includes limitation
  and specific future work]

=== AUTHOR ===
ORCID (corresponding): READY [confirmed: 0000-XXXX-XXXX-XXXX]
All co-author ORCIDs: READY [2 co-authors, ORCIDs confirmed]
CRediT statement: READY
  - Author A: Conceptualization, Methodology, Software, Writing - original
  - Author B: Supervision, Writing - review and editing
  - Author C: Validation, Data curation
AI disclosure: READY — "The authors used Claude (Anthropic) for
  assistance with code implementation and manuscript editing. The authors
  take full responsibility for the content of the publication."
Conflict of interest: READY ["The authors declare no conflicts of interest."]
Funding acknowledgment: READY [NSF grant #XXXX, DOE award #XXXX]

=== FIGURES ===
B&W readable: FAIL [Fig. 2, Fig. 3 need line styles + markers;
  Fig. 6 needs colormap change — SEE FIXES BELOW]
Vector format: PASS [all 6 figures in PDF vector format]
Captions (below figures): PASS [all captions below, starting "Fig. X."]
Font sizes: PASS [axis labels 10pt, tick labels 9pt at print]
Axis labels + units: PASS [all axes labeled with units (p.u., ms, etc.)]
Figure references: PASS [all 6 figures referenced in order in text]
Figure count: 6 (within ~10 limit)

=== TABLES ===
Captions (above tables): PASS [all table captions above]
Readability: PASS [all tables fit within column width]
Units: PASS [all numerical values have units stated]
Table references: PASS [all 3 tables referenced in order in text]

=== JOURNAL-SPECIFIC ===
Review type: Single-anonymous (TPWRS) — CONFIRMED
Cover letter: READY [maps contributions to TPWRS scope, addresses novelty]
Suggested reviewers: READY [6 names with affiliations and emails, no COI]
Opposed reviewers: N/A

=== CONTENT QUALITY ===
Contributions stated: PASS [3 numbered contributions in Introduction]
Baselines compared: PASS [3 baselines: Matpower MIPS, DeepOPF, DC-OPF]
Test system cited: PASS [Matpower reference, IEEE test system sources]
Variables defined: PASS [all symbols defined at first use with units]
Reproducibility info: PASS [Python 3.10, PyTorch 2.0, Intel i9-13900K,
  64 GB RAM, NVIDIA RTX 4090, Matpower 7.1]
Limitations discussed: PASS [balanced three-phase, deterministic loads,
  single-period stated in Conclusion]

=== VERDICT ===
Mandatory items: 7/8 PASS (1 FAIL: B&W figure readability)
Total items: 27/28 PASS

DECISION: NO-GO — Fix B&W figures first, then GO

Resolve these items before submitting:
1. Fig. 2: Add solid/dashed/dotted line styles + circle/square/triangle
   markers for three convergence curves
2. Fig. 3: Add solid/dashed line styles + filled/hollow markers for
   Matpower vs. PINN voltage profiles
3. Fig. 6: Change colormap from jet to viridis or cividis
4. [Recommended] Add 3-5 recent references (2024-2026)

Estimated fix time: 1-2 hours
After fixes: RE-RUN this checklist, then GO.

=== SUBMISSION REMINDER ===
- Submit via IEEE Author Portal: https://ieee.atyponrex.com/
- Save your manuscript ID after submission
- Expected timeline: 1-2 weeks for desk decision, 3-6 months for full review

【Next】-> pes-revision-pes (after receiving reviewer comments)
```

---

## Skill 13: pes-revision-pes

**Trigger**: "Got major revision from TPWRS" (hypothetical scenario)

**Scenario**: The paper receives a Major Revision decision. Key reviewer concerns:
- R2 (Domain Expert): "The method has not been tested under varying loading conditions beyond the training distribution. How does it generalize?"
- R3 (Applications Expert): "No results on realistic/large-scale systems (e.g., Polish 2746-bus). Scalability claim is based only on standard IEEE systems."

### Output

```
【PES Revision Report】

Target Journal: TPWRS
Decision Received: Major Revision
Revision Deadline: 2026-09-07 (3 months from decision)
Days Remaining: 90

=== DECISION ANALYSIS ===
Verdict: Significant work needed but clear path to acceptance
Key Risk: R2's generalization concern and R3's scalability concern both
  require new experiments. If these experiments show poor results, the
  paper's core claims are weakened.

=== COMMENT PRIORITIZATION ===
CRITICAL comments: 2
  - R2-W1: Generalization to out-of-distribution loading conditions
  - R3-W1: No realistic large-scale system validation
MAJOR comments: 3
  - R1-W1: Convergence guarantee / multiple random seeds
  - R2-W3: GPU vs. CPU timing comparison fairness
  - R3-W2: Insufficient recent references
MINOR comments: 4
  - R1-W2: Computational complexity clarification
  - R1-W3: Base MVA justification reference
  - R2-W2: DeepOPF retraining confirmation
  - R3-W3: Figure B&W readability (already fixed)

=== REVIEWER-BY-REVIEWER PLAN ===

--- Reviewer 1 (Methodology Expert) ---
[C1] CRITICAL: Convergence guarantee and multiple random seeds
  Action: Run training with 5 random seeds, report mean and std for all
    metrics. Add convergence statistics paragraph. Discuss why physics
    loss landscape is expected to be well-behaved (reference to recent
    PINN convergence theory).
  Status: PENDING — requires 1 week of GPU compute time

[C2] MAJOR: Computational complexity clarification
  Action: Revise complexity analysis. Physics loss evaluation is O(|N|^2)
    per forward pass. Total per-inference is O(N_hidden + |N|^2). Add
    a sentence clarifying this and discuss that for large systems,
    sparse Y-bus reduces to O(|N| * max_degree).
  Status: PENDING — text revision only

[C3] MINOR: Base MVA justification
  Action: Add citation to IEEE Std 280-2021 for 100 MVA base convention.
  Status: PENDING — text revision only

--- Reviewer 2 (Domain Expert) ---
[C4] CRITICAL: Generalization to out-of-distribution loading
  Action: Design out-of-distribution test: train on 80%-120% loading,
    test on (a) 130% loading, (b) 150% loading, (c) load reversal
    scenarios, (d) correlated load spikes. Report accuracy and
    feasibility degradation curves as loading moves away from training
    distribution. Add new figure (Fig. 7) and discussion.
  Status: PENDING — requires 3 days of experiments

[C5] MAJOR: GPU vs. CPU timing fairness
  Action: Provide CPU-only PINN timing (PyTorch CPU mode). Report both
    GPU and CPU timing in Table II. Acknowledge hardware advantage in
    text. This may reduce speedup claim from "two orders" to "one order"
    on CPU, which is still significant.
  Status: PENDING — requires 1 day of re-timing experiments

[C6] MINOR: DeepOPF retraining confirmation
  Action: Add sentence in Case Study: "DeepOPF is retrained on the
    identical AC-OPF dataset with the same training/validation split
    using the architecture specified in [ref]."
  Status: PENDING — text revision only

--- Reviewer 3 (Applications Expert) ---
[C7] CRITICAL: No realistic large-scale system
  Action: Add Polish 2746-bus system (available in Matpower) as a
    fourth test system. Train PINN, run all comparisons. This is the
    highest-effort item (~1 week for training + evaluation) but
    directly addresses the reviewer's core concern.
  Status: PENDING — requires 1 week of GPU compute + analysis

[C8] MAJOR: Insufficient recent references
  Action: Add 5 recent references (2024-2026) on learning-based OPF,
    PINNs for power systems, and neural OPF solvers. Update Introduction
    related work paragraphs.
  Status: PENDING — literature search + text revision

[C9] MINOR: Figure B&W readability
  Action: ALREADY FIXED in pre-submission revision (see pes-figure-standard
    output). Confirm with reviewer that fixes address their concern.
  Status: DONE

=== PAGE BUDGET ===
Current pages: 9.5
Target pages: 10.0 (max)
New content needed: ~1.5 pages
  - Polish 2746-bus results: +0.5 page (new rows in Tables II and III,
    new data points in Fig. 5)
  - Out-of-distribution analysis: +0.5 page (new Fig. 7, paragraph)
  - Convergence statistics: +0.2 page
  - Additional references: +0.1 page (5 new refs add ~5 lines)
  - Text clarifications: +0.2 page

Strategy to fit (save 1.0 page):
  1. Compress Introduction related work by 200 words (-0.2 page)
  2. Merge Table I (parameters) into running text (-0.2 page)
  3. Move computational complexity analysis details to appendix (-0.3 page)
  4. Tighten Proposed Method description (-0.3 page)
  Net: 9.5 + 1.5 - 1.0 = 10.0 pages (exactly at limit)

=== RESPONSE LETTER DRAFT (excerpt for R2-C4) ===

---
**Comment [R2.C4]** (Page 7, Line 22):
"The authors have not demonstrated that the method generalizes to loading
conditions outside the training distribution. Real-time dispatch must
handle unpredictable load variations, including extreme events."

**Author Response**:
We thank the reviewer for this important observation. We have conducted
additional experiments to evaluate out-of-distribution generalization.
Specifically, we trained the PINN on loading conditions ranging from 80%
to 120% of the base case, and tested on: (a) 130% loading, (b) 150%
loading, (c) localized load spikes at individual buses, and (d) load
reversal scenarios (negative load at select buses simulating distributed
generation).

Results show that the PINN maintains solutions within 0.8% of optimal
cost at 130% loading and within 2.1% at 150% loading, with feasibility
rates of 98.2% and 94.7% respectively. Performance degrades gracefully
rather than catastrophically, consistent with the smooth physics loss
landscape. These results are presented in the new Fig. 7 and discussed
in Section IV-D.

We note that for operational deployment, a safety mechanism such as
fallback to Matpower when the PINN's confidence metric falls below a
threshold would be prudent, as discussed in the revised Conclusion.

**Location of Change**:
Section IV-D (new subsection), Page 8, Lines 15-32. New Fig. 7 on Page 9.

---

=== RESUBMISSION CHECKLIST ===
- [ ] All 9 reviewer comments addressed (point-by-point)
- [ ] Response letter formatted correctly (point-by-point with page/line refs)
- [ ] Page count within limit (10 pages)
- [ ] New Fig. 7 passes B&W readability check
- [ ] All changes highlighted or tracked
- [ ] Cover letter updated (mention revision, thank editor)
- [ ] Revision deadline not exceeded (3 months)

=== STRATEGIC RECOMMENDATION ===
This Major Revision is addressable. The two CRITICAL items (generalization
test + Polish 2746-bus) require new experiments but are within the 3-month
deadline. Estimated total revision effort: 2-3 weeks of computation +
1 week of writing. The reviewer concerns are fair and addressing them will
significantly strengthen the paper. Recommend addressing all items and
resubmitting well before the deadline.

WARNING: This is NOT a soft acceptance. R2 and R3's concerns are
substantive. If the Polish 2746-bus results are poor, consider
acknowledging the limitation honestly and proposing a modified scope
for the paper.

【Next】-> pes-submission-checklist (run final check before resubmitting)
```

---

## Skill 14: pes-conference-extension

**Trigger**: "Extending my PES GM conference paper to TPWRS journal"

**Scenario**: The authors previously published a 6-page conference paper at IEEE PES General Meeting 2025 titled "PINN-Based Approach for Fast OPF Solutions." They want to extend it to this TPWRS journal submission.

### Output

```
【Conference Extension Analysis】
Conference: 2025 IEEE PES General Meeting (6 pages)
Journal target: IEEE Transactions on Power Systems (TPWRS)
Status: ASSESSMENT

【New Content Inventory】
| Section                | Conf Pages | Journal Pages | Status    | Description                          |
|------------------------|-----------|---------------|-----------|--------------------------------------|
| Introduction           | 1.0       | 1.3           | EXTENDED  | +5 refs, +gap analysis, +contributions|
| Problem Formulation    | 1.5       | 1.5           | CARRIED   | Same AC-OPF formulation              |
| Proposed Method        | 1.5       | 2.5           | EXTENDED  | +constraint loss, +complexity analysis|
| Case Study             | 1.5       | 3.0           | NEW/EXTENDED | +IEEE 300-bus, +scalability,       |
|                        |           |               |           | +sensitivity analysis, +1000 scenarios|
| Conclusion             | 0.5       | 0.3           | CARRIED   | Tightened from conference version    |
| References             | ~0        | 0.7           | EXTENDED  | 15 -> 38 references                  |
| Abstract               | ~0        | 0.2           | NEW       | Full journal abstract (185 words)    |

【New Content Ratio】
NEW pages: 3.0 (full Case Study expansion + abstract + sensitivity)
EXTENDED pages: 4.3 (Introduction, Method, References, Case Study additions)
CARRIED pages: 2.2 (Problem Formulation, Conclusion core)

Calculation:
  New Content Ratio = (3.0 + 0.5 * 4.3) / 9.5 = (3.0 + 2.15) / 9.5 = 5.15 / 9.5 = 54.2%

  WAIT — 54.2% is below the 60% threshold. Let me recalculate with
  specific itemization:

  Truly NEW content:
  - Abstract (0.2 page): NEW
  - Constraint-aware loss function (0.5 page in Method): NEW
  - Computational complexity analysis (0.3 page in Method): NEW
  - IEEE 300-bus results (0.5 page in Case Study): NEW
  - Scalability analysis with 3-system plot (0.4 page): NEW
  - Sensitivity analysis on lambda weights (0.3 page): NEW
  - 1000-scenario testing (replaces 100-scenario conf version): EXTENDED
  Total NEW: 2.2 pages

  EXTENDED content:
  - Introduction expanded related work (+5 refs, +gap analysis): 0.3 page
  - Case Study expanded baselines (DC-OPF added): 0.3 page
  - References (15 -> 38): 0.5 page
  Total EXTENDED: 1.1 pages

  CARRIED content:
  - Problem Formulation (AC-OPF equations): 1.5 pages
  - PINN architecture description (core): 1.0 page
  - IEEE 30/118-bus results (from conference): 1.0 page
  - Conclusion core: 0.3 page
  Total CARRIED: 3.8 pages

  Revised New Content Ratio = (2.2 + 0.5 * 1.1) / (2.2 + 1.1 + 3.8)
                            = (2.2 + 0.55) / 7.1
                            = 2.75 / 7.1 = 38.7%

  This is significantly below 60%. The journal paper needs MORE new content.

【New Content Ratio — Revised Assessment】
Ratio: 38.7% (if counting conservatively)
Ratio: 54.2% (if counting generously — treating all expanded Case Study as NEW)
Target: >= 60%
Verdict: NEEDS MORE — currently FAILS the 60% threshold

【Expansion Recommendations — to reach 65%】
1. [High yield] Add Polish 2746-bus system results (+0.5 page NEW) — brings
   ratio to ~43%. This was also suggested by pes-reviewer-pes R3.
2. [High yield] Add out-of-distribution generalization analysis (+0.5 page NEW)
   — brings ratio to ~47%.
3. [High yield] Expand Problem Formulation with reformulation discussion:
   compare AC-OPF with SOCP/SDP relaxations and explain why PINN approach
   is preferable (+0.5 page NEW) — brings ratio to ~51%.
4. [High yield] Add binding-constraint analysis: which voltage/thermal
   limits are active at the OPF solution (+0.3 page NEW) — brings ratio
   to ~53%.
5. [High yield] Add training methodology section: data generation pipeline,
   hyperparameter selection, cross-validation (+0.5 page NEW) — brings
   ratio to ~57%.
6. [Medium yield] Add 5+ new references from 2024-2026 with expanded
   discussion (+0.3 page EXTENDED) — brings ratio to ~59%.
7. [Medium yield] Add practical deployment discussion: integration with
   EMS/SCADA, retraining frequency (+0.3 page NEW) — brings ratio to ~62%.

Items 1-4 + 7 would bring the ratio to approximately 65% — PASS.

【Self-Citation Text】
"A preliminary version of this work was presented at the 2025 IEEE Power
& Energy Society General Meeting [1]."

[1] A. Author, B. Author, and C. Author, "PINN-Based Approach for Fast
    OPF Solutions," in Proc. IEEE PES General Meeting, 2025, pp. 1-5.

【Cover Letter Disclosure】
"Dear Editor,

We submit the manuscript 'Physics-Informed Neural Network for Fast AC
Optimal Power Flow' for consideration in IEEE Transactions on Power
Systems.

We disclose that a preliminary version of this work appeared as:
  A. Author et al., 'PINN-Based Approach for Fast OPF Solutions,' in
  Proc. IEEE PES General Meeting, 2025.

The journal version contains approximately 65% new content, including:
  - A constraint-aware training strategy with voltage and thermal limit
    penalties (Section III)
  - Computational complexity analysis and training methodology
  - Validation on IEEE 300-bus and Polish 2746-bus systems (in addition
    to IEEE 30/118-bus from the conference)
  - Out-of-distribution generalization analysis
  - Binding-constraint analysis and voltage profile insights
  - Comprehensive scalability testing with 1000 loading scenarios

We believe this work substantially extends the conference version and
is suitable for TPWRS."

【Action Required】
Before submitting, implement at least 4 of the 7 expansion recommendations
above. The Polish 2746-bus results (item 1) and out-of-distribution
analysis (item 2) are the highest-yield additions and were independently
suggested by pes-reviewer-pes. Adding these plus the reformulation
discussion and binding-constraint analysis will bring the ratio to ~65%.
```

---

## Skill 15: pes-workflow

**Trigger**: "PES paper" / "Start my TPWRS pipeline"

### Output — Full Pipeline Status

```
【PES Workflow Pipeline Status】

Paper: Physics-Informed Neural Network for Fast AC Optimal Power Flow
Target: TPWRS
Date: 2026-06-07

=== Phase 0: Planning ===
  [DONE] pes-journal-router          -> TPWRS confirmed (85% confidence)
  [DONE] pes-structure-pes           -> 6-section template applied
  [DONE] pes-test-system             -> IEEE 30/118/300-bus selected
  [DONE] pes-page-budget             -> 9.5 pages, 6 figs, 3 tables

=== Phase 1: Research (ARS integration) ===
  [DONE] ARS deep-research           -> Literature review complete
  [DONE] pes-test-system (refine)    -> Baselines: Matpower, DeepOPF, DC-OPF

=== Phase 2: Drafting ===
  [DONE] ARS academic-paper          -> First draft generated
  [DONE] pes-math-notation           -> 12 equations audited, notation clean
  [DONE] pes-abstract-pes            -> 185 words, all 5 elements present
  [DONE] pes-conclusion-pes          -> 305 words, consistent with abstract
  [DONE] pes-figure-standard         -> 3 PASS, 3 NEED FIX (B&W issues)

=== Phase 3: Quality Control ===
  [DONE] pes-substance-check         -> 83/100 STRONG, LOW desk-reject risk
  [DONE] pes-desk-reject-defense     -> GO WITH MINOR FIXES
                                        (fix 3 figures, add recent refs)

=== Phase 4: Review ===
  [DONE] pes-reviewer-pes            -> Minor Revision (7.8/10)
                                        2 CRITICAL, 3 MAJOR, 4 MINOR

=== Phase 5: Revision (hypothetical) ===
  [DONE] pes-revision-pes            -> Plan: add Polish 2746-bus,
                                        out-of-distribution analysis,
                                        multi-seed convergence stats
                                        Page budget: 10.0 pages (tight)

=== Phase 6: Conference Extension (hypothetical) ===
  [DONE] pes-conference-extension    -> 38.7% new content (NEEDS MORE)
                                        Strategy: add 4 high-yield items
                                        to reach 65%

=== Phase 7: Submission (pending figure fixes) ===
  [PENDING] pes-submission-checklist -> 27/28 PASS
                                        BLOCKER: 3 figures need B&W fixes
                                        After fixes: GO

=== CURRENT STATUS ===
  Status: READY TO SUBMIT after figure fixes
  Blocking items:
    1. Fix Fig. 2: add line styles + markers for convergence curves
    2. Fix Fig. 3: add line styles + markers for voltage comparison
    3. Fix Fig. 6: change jet colormap to viridis/cividis
  Estimated time to unblock: 1-2 hours
  Next action: Fix figures -> re-run pes-submission-checklist -> SUBMIT

=== SKILL DEPENDENCY MAP (completed path) ===

  pes-journal-router ────────> TPWRS confirmed
      |
      v
  pes-structure-pes ──> pes-page-budget ──> pes-test-system
      |                                       |
      v                                       v
    [ARS deep-research]              [ARS academic-paper]
      |                                       |
      +───────────────────────────────────────+
      |                                       |
      v                                       v
  pes-math-notation ──> pes-abstract-pes ──> pes-conclusion-pes
      |                                       |
      v                                       v
  pes-figure-standard ──────────────> pes-substance-check (83/100)
                                          |
                                          v
                                  pes-desk-reject-defense (GO)
                                          |
                                          v
                                  pes-reviewer-pes (Minor Revision)
                                          |
                                   +──────┴──────┐
                                   v             v
                            pes-revision-pes  (submit)
                                   |
                                   v
                            pes-submission-checklist (27/28 -> fix figs -> GO)

  pes-conference-extension ──> (38.7% -> expansion plan to reach 65%)
```

---

## Cross-Skill Consistency Summary

This worked example demonstrates how all 15 skills interconnect:

| Skill | Key Output | Feeds Into |
|-------|-----------|------------|
| `pes-journal-router` | TPWRS confirmed | All subsequent skills |
| `pes-structure-pes` | 6-section template | `pes-page-budget`, drafting |
| `pes-page-budget` | 9.5 pages, 6 figs, 3 tables | All writing phases |
| `pes-test-system` | IEEE 30/118/300-bus, 3 baselines | Case Study section |
| `pes-math-notation` | 12 equations, clean notation | Problem Formulation |
| `pes-abstract-pes` | 185 words, 5-element structure | Consistency check with Conclusion |
| `pes-conclusion-pes` | 305 words, consistent with Abstract | Final manuscript |
| `pes-figure-standard` | 3 PASS, 3 need B&W fix | Submission gate |
| `pes-substance-check` | 83/100 STRONG | `pes-desk-reject-defense` |
| `pes-reviewer-pes` | Minor Revision, 7.8/10 | `pes-revision-pes` |
| `pes-desk-reject-defense` | GO WITH MINOR FIXES | `pes-submission-checklist` |
| `pes-submission-checklist` | 27/28 PASS, GO after fig fixes | Submit |
| `pes-revision-pes` | 2 CRITICAL, plan to address | Resubmission |
| `pes-conference-extension` | 38.7% -> 65% plan | Expansion before submission |
| `pes-workflow` | Full pipeline status | All skills coordinated |

**Key takeaway**: The skills form a complete pipeline. Running them in order catches issues early (wrong journal, weak substance, notation errors) and prevents the common PES desk-reject reasons before submission. The worked example above shows that even a strong paper (83/100 substance, 7.8/10 review score) has fixable issues (B&W figures, recent references, one more baseline) that the skills identify systematically.
