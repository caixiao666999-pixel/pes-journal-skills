---
name: pes-substance-check
description: Use to verify that a PES paper has genuine power-system contribution, not just "generic optimization algorithm + power system test case." This is the #1 desk-reject reason across all three journals. Run before submission. Triggers on: substance check, desk reject risk, power system contribution, novelty check.
---

# Power System Substance Check (pes-substance-check)

## Why This Is the Most Important PES Check

The #1 desk-reject reason for ALL THREE PES journals is: **"Generic optimization/ML algorithm applied to a power system test case without genuine power-system contribution."**

A paper that proposes a new optimization algorithm and demonstrates it on IEEE 118-bus is NOT a TPWRS paper. It is an optimization paper that happens to use power data. PES editors can spot this pattern in the abstract.

## When to Trigger

- "Is my paper deep enough for TPWRS?"
- "Check if my paper has enough power system substance"
- "Will my paper get desk-rejected?"
- After drafting the paper, before ARS academic-paper-reviewer
- After ARS integrity verification (Stage 2.5)

## The Substance Scoring Framework (0-100)

| Dimension | Max Points | What Earns Points |
|---|---|---|
| **Problem formulation exploits PS physics** | 25 | Objective/constraints use power flow equations, Kirchhoff's laws, network topology, Y-bus model |
| **Method handles PS-specific constraints** | 20 | Algorithm explicitly addresses voltage limits, thermal limits, ramp rates, N-1 contingency |
| **Results reveal PS insights** | 20 | Analysis shows voltage profiles, line flow patterns, congestion, stability margins |
| **Domain-specific baselines used** | 15 | Compares against PS-specific methods (Matpower, standard OPF solvers) |
| **Assumptions are PS-relevant** | 10 | Simplifications justified by power-system practice |
| **Practical significance stated** | 10 | Paper articulates which grid decision changes |

### Score Interpretation

| Score | Verdict | Action |
|---|---|---|
| 80-100 | **STRONG** | Genuine PS contribution; proceed to submission |
| 65-79 | **ADEQUATE** | Passes the substance bar; minor improvements possible |
| 50-64 | **WEAK** | Risks desk rejection; significant improvements needed |
| Below 50 | **FAIL** | Likely "generic algorithm + PS test case"; major rework required |

## The "Generic Optimization + Power Case" Detection Test

Answer these 5 questions. If 3+ are "Yes," the paper has a generic-optimization problem:

1. **Could the algorithm work on ANY network optimization problem** (water, gas, transportation) without modification?
2. **Is the power system ONLY used as a test case** to demonstrate algorithm performance?
3. **Do the results only report algorithm metrics** (convergence speed, optimality gap) without PS insights?
4. **Would removing the power system context make the paper essentially unchanged?**
5. **Are the baselines only generic algorithms** (GA, PSO, gradient descent) without PS-specific methods?

## Journal-Specific Substance Requirements

### TPWRS
- [ ] Problem formulation uses transmission system physics (AC/DC power flow, Y-bus)
- [ ] Method addresses transmission-level constraints (line flow, voltage, generator limits)
- [ ] Case study uses transmission-scale test systems (minimum 30-bus; 118-bus preferred)
- [ ] Results show transmission-level insights (congestion, voltage profiles, transfer limits)
- [ ] A grid operator or planner could use the results

### TSG
- [ ] Paper involves intelligent/communicative/cyber aspects of the grid
- [ ] Method addresses distribution-level challenges (unbalanced loads, DER coordination)
- [ ] Smart grid component is central, not peripheral
- [ ] Results demonstrate smart grid benefits (demand flexibility, DER coordination)
- [ ] The "smart" aspect is necessary for the method to work

### TSTE
- [ ] Paper directly involves renewable/sustainable energy generation
- [ ] Renewable generation characteristics are central to the formulation
- [ ] Method addresses renewable-specific challenges (intermittency, forecasting, grid codes)
- [ ] Results show renewable energy integration insights
- [ ] The sustainable energy context is essential, not incidental

## Improvement Strategies

### If "Problem formulation does not exploit PS physics":
- Include AC power flow constraints instead of treating as generic optimization
- Add network topology considerations (line reactances, bus admittance matrix)
- Justify why PS structure matters for algorithm performance

### If "Results do not reveal PS insights":
- Add voltage magnitude profiles across buses
- Show line flow congestion patterns
- Report locational marginal prices or nodal prices
- Analyze which constraints are binding and why

### If "Domain-specific baselines missing":
- Replace at least one generic baseline with a PS-specific method
- Cite and compare with methods from recent TPWRS/TSG/TSTE papers

## Output Format

```
【Substance Check Report】
【Target Journal】TPWRS | TSG | TSTE
【Paper Title】[title]

【Substance Score】[0-100]/100
  - Problem formulation exploits PS physics: [0-25]
  - Method handles PS-specific constraints: [0-20]
  - Results reveal PS insights: [0-20]
  - Domain-specific baselines used: [0-15]
  - Assumptions are PS-relevant: [0-10]
  - Practical significance stated: [0-10]

【Generic Optimization Detection】
  Q1 (works on any network): YES/NO
  Q2 (PS as test case only): YES/NO
  Q3 (only algorithm metrics): YES/NO
  Q4 (removable PS context): YES/NO
  Q5 (no PS baselines): YES/NO
  【Verdict】PASS / WARNING / FAIL

【Desk-Reject Risk】LOW | MEDIUM | HIGH

【Improvement Recommendations】
  1. [Priority: HIGH] [specific recommendation]
  2. [Priority: MEDIUM] [specific recommendation]

【Next】pes-desk-reject-defense for comprehensive pre-submission check
```

## Anti-patterns

- **Do not** pass a paper that applies a generic ML algorithm to OPF without explaining WHY the OPF structure matters
- **Do not** score above 70 if the only power-system element is the test case
- **Do not** treat computational speedup alone as sufficient contribution — "faster" without PS insight is a CS paper
- **Do not** overlook the distinction between "novel algorithm FOR power systems" (good) and "novel algorithm TESTED ON power systems" (desk-reject risk)
