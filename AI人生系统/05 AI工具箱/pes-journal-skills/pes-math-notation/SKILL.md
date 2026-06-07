---
name: pes-math-notation
description: Verify mathematical notation conventions for PES papers: per-unit system usage, bus model formulations, optimization standard forms, and IEEE equation formatting. Use when writing Problem Formulation, checking math notation. Triggers on: math notation, per-unit system, bus model, OPF formulation.
---

# PES Math Notation Skill

## Why This Skill Exists

PES reviewers are notation pedants. A single inconsistency — mixing per-unit and actual values, or leaving a variable undefined — can trigger a "poor presentation quality" comment that derails an otherwise strong paper. This skill enforces the notation conventions that TPWRS, TSG, and TSTE reviewers expect, so your Problem Formulation section survives the notation audit without revision.

## When to Trigger

- Writing or revising the Problem Formulation section
- Checking math notation consistency across the paper
- Converting between per-unit and actual values
- Setting up OPF, SCOPF, or other optimization formulations
- Any time you write equations involving bus models, power flow, or network variables

## Per-Unit Conventions

**Rule**: All electrical quantities in transmission papers must be in per-unit unless explicitly stated otherwise.

- **Base MVA**: Typically 100 MVA. State this explicitly: "All values are in per unit on a 100 MVA base."
- **Base kV**: Define per voltage level: "Base voltages are 230 kV for the 230 kV level, 115 kV for the 115 kV level, etc."
- **Exception**: Distribution papers (TSG) may use actual values (kW, kV) when appropriate — state which convention is used.

### Per-Unit Conversion Checklist
- [ ] Base MVA explicitly stated in the paper
- [ ] Base kV stated for each voltage level
- [ ] All impedances in pu (not Ohms)
- [ ] All power quantities in pu (not MW/MVar) — unless reporting results
- [ ] Results tables may show both pu and actual values for clarity

## Standard Bus Model Notation

Use these symbols consistently throughout the paper. Do not invent alternatives.

| Quantity | Symbol | Unit |
|----------|--------|------|
| Active power injection at bus i | P_i | pu or MW |
| Reactive power injection at bus i | Q_i | pu or MVar |
| Voltage magnitude at bus i | V_i | pu |
| Voltage angle at bus i | theta_i | rad or deg |
| Active power demand at bus i | P_{d,i} | pu or MW |
| Reactive power demand at bus i | Q_{d,i} | pu or MVar |
| Bus admittance matrix | Y_bus | — |
| Conductance (real part of Y_ij) | G_ij | pu |
| Susceptance (imaginary part of Y_ij) | B_ij | pu |
| Line conductance | g_ij | pu |
| Line susceptance | b_ij | pu |
| Line reactance | x_ij | pu |
| Line resistance | r_ij | pu |
| Tap ratio | t_i | — |
| Phase shifter angle | phi_i | rad |

### Power Balance Equations (Standard Form)

```
P_i = V_i * sum_j(V_j * (G_ij * cos(theta_i - theta_j) + B_ij * sin(theta_i - theta_j)))
Q_i = V_i * sum_j(V_j * (G_ij * sin(theta_i - theta_j) - B_ij * cos(theta_i - theta_j)))
```

## Optimization Standard Form

All optimization problems must follow this structure:

```
min  f(x)                          (objective)
s.t. g(x) = 0                      (equality constraints)
      h(x) <= 0                    (inequality constraints)
```

Followed immediately by a **"where" block**:

```
where:
  x = [V, theta, P_g] in R^n       (decision variables)
  f(x) = sum_i (a_i * P_{g,i}^2 + b_i * P_{g,i} + c_i)  (generation cost)
  g(x) = [power balance equations]   (network physics)
  h(x) = [generation limits, voltage limits, line limits]  (operating limits)
```

### Notation Rules for Optimization
- Decision variables: lowercase bold (x, u, z)
- Objective function: f or specific name (e.g., C_gen for generation cost)
- Equality constraints: g(x) = 0
- Inequality constraints: h(x) <= 0 (use <= not < or >=)
- Define every variable in the "where" block with units
- State the dimension: "x in R^n, where n = 2N + N_g"

## IEEE Equation Formatting

### Numbering
- Consecutive numbering: (1), (2), (3), ... throughout the paper
- Do NOT restart numbering per section
- Number only referenced equations
- Use (1a), (1b) for sub-equations

### Alignment
- Align at relation symbols (=, <=, >=)
- Use `\begin{align}` or `\begin{IEEEeqnarray}`
- Break long equations at + or - operators, with operator at start of new line

### Inline Math
- Single variables: italic ($x$, $V_i$)
- Subscripts that are variables: italic ($P_i$)
- Subscripts that are labels: roman ($P_{\text{max}}$, $V_{\text{ref}}$)
- Units: roman, with thin space before unit ($5\;\text{MW}$, not $5 MW$)

## Matrix and Vector Conventions

| Type | Style | Examples |
|------|-------|----------|
| Matrices | Bold uppercase | **Y**, **H**, **J**, **B** |
| Vectors | Bold lowercase | **x**, **p**, **v**, **lambda** |
| Sets | Calligraphic | $\mathcal{N}$ (buses), $\mathcal{G}$ (generators), $\mathcal{E}$ (edges) |
| Scalars | Italic | $n$, $m$, $P_i$, $V_i$ |

### Set Notation
- Bus set: $\mathcal{N} = \{1, 2, ..., N\}$
- Generator set: $\mathcal{G} \subseteq \mathcal{N}$
- Branch set: $\mathcal{E} \subseteq \mathcal{N} \times \mathcal{N}$
- Use $i \in \mathcal{N}$ not "for all buses"
- Use $|\mathcal{N}|$ for cardinality, not $N$ (unless defined as $N = |\mathcal{N}|$)

## Variable Definition Rules

**Every variable must be defined at first use with units.**

### Template
```
$V_i$ — voltage magnitude at bus $i$ (pu)
$P_{g,i}$ — active power generation at bus $i$ (MW)
$theta_i$ — voltage angle at bus $i$ (rad)
$c_i$ — marginal cost of generator $i$ ($/MWh)
```

### Units Reference
| Quantity | Preferred Unit | Alternative |
|----------|---------------|-------------|
| Active power | pu | MW |
| Reactive power | pu | MVar |
| Voltage magnitude | pu | kV (distribution) |
| Voltage angle | rad | deg |
| Impedance | pu | Ohm (distribution) |
| Cost | $/MWh | $/h |
| Time | s | h |
| Angle | rad | deg (state which) |

## Common Errors to Avoid

1. **Mixing per-unit and actual values** in the same equation or table without labeling
2. **Different symbols for the same quantity** — e.g., using both $V_i$ and $|V_i|$ for voltage magnitude
3. **Undefined variables** — every symbol in every equation must appear in a "where" block or inline definition
4. **Inconsistent subscript style** — mixing italic and roman subscripts
5. **Missing units** on numerical values in text ("The voltage is 1.05" — 1.05 what?)
6. **Reusing symbols** — using $lambda$ for both Lagrange multipliers and loading factor
7. **Ambiguous summation** — always specify index range: $\sum_{i \in \mathcal{G}}$ not $\sum_i$
8. **Wrong constraint direction** — standard is $h(x) \leq 0$, not $h(x) \geq 0$

## Output Format

When checking or generating math notation, structure output as:

```
【Math Notation Report】

【Per-Unit Check】
- Base MVA: [stated/missing]
- Base kV: [stated/missing]
- Inconsistencies: [list]

【Symbol Consistency】
- Symbols used: [list with definitions]
- Conflicts: [list]
- Undefined: [list]

【Equation Formatting】
- Numbering: [correct/issues]
- Alignment: [correct/issues]
- Inline math: [correct/issues]

【Variable Definitions】
- All defined: [yes/no]
- Missing units: [list]
- First-use violations: [list]

【Next】Apply corrections to the manuscript section.
```

## Anti-patterns

- **Do not** use MW and pu interchangeably within the same formulation without explicit conversion statements
- **Do not** assume the reader knows your notation — define everything, even "obvious" quantities like $V_i$
- **Do not** use $|$V$|$ for voltage magnitude in running text; use $V_i$ and state "voltage magnitude"
- **Do not** number equations that are never referenced in the text
- **Do not** use non-standard symbols when standard PES notation exists (e.g., do not use $\hat{V}$ when $V$ is conventional)
- **Do not** leave the "where" block incomplete — every symbol in the optimization formulation must be defined
- **Do not** use Greek letters for non-standard purposes ($lambda$ for loading, $mu$ for Lagrange multiplier is standard; swapping them is not)
