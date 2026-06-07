---
name: pes-test-system
description: Guide test system selection for PES papers: IEEE standard test systems, realistic assumptions, data sourcing, and journal-specific expectations. Use when designing Case Study. Triggers on: test system, IEEE bus, case study design, simulation setup.
---

# PES Test System Selection Skill

## Why This Skill Exists

Test system selection is the first thing a PES reviewer checks. Too small and your method looks trivial; too large and reviewers question reproducibility. Wrong type (transmission test on a distribution paper) signals the author does not understand the domain. This skill ensures your Case Study section matches journal expectations and survives the "is this validated sufficiently?" review question.

## When to Trigger

- Designing the Case Study / Simulation Results section
- Selecting test systems for a new paper
- Reviewer asks for "more comprehensive validation"
- Comparing against baseline methods
- Writing the data availability statement

## Transmission Systems (TPWRS / TSTE)

### Standard Test Systems

| System | Buses | Use Case | Notes |
|--------|-------|----------|-------|
| IEEE 14-bus | 14 | Conceptual demonstration only | Too small for publication alone |
| IEEE 30-bus | 30 | Minimum acceptable for TPWRS | Standard OPF testbed |
| IEEE 57-bus | 57 | Medium-scale validation | Good for methodological papers |
| IEEE 118-bus | 118 | Preferred minimum for TPWRS | De facto standard for OPF papers |
| IEEE 300-bus | 300 | Large-scale demonstration | Shows scalability |
| Polish 2746-bus | 2746 | Large-scale realistic | Available in Matpower |
| Polish 3012-bus | 3012 | Large-scale realistic | Available in Matpower |
| PEGASE 1354-bus | 1354 | European-style grid | Available in Matpower |
| PEGASE 2869-bus | 2869 | European-style grid | Available in Matpower |
| ARTERIE 6093-bus | 6093 | Very large-scale | Available in Matpower |

### TPWRS Expectations
- **Minimum**: IEEE 30-bus + one larger system (118-bus preferred)
- **Preferred**: IEEE 118-bus + Polish 2746/3012-bus
- **Must show**: Scalability across at least 3 different sizes
- **Loading scenarios**: Base case + at least 2 stressed conditions (e.g., 110%, 120% loading)

## Distribution Systems (TSG / TSTE)

### Standard Test Systems

| System | Buses | Use Case | Notes |
|--------|-------|----------|-------|
| IEEE 33-bus | 33 | Radial distribution standard | Most common baseline |
| IEEE 69-bus | 69 | Larger radial distribution | Second most common |
| IEEE 123-bus | 123 | Multi-phase, unbalanced | For advanced distribution papers |
| PG&E 69-bus | 69 | Alternative radial system | Less common |
| IEEE 8-bus | 8 | Microgrid papers | Very small, use with larger systems |

### Modified Distribution Systems
- DER integration: Add PV/bus-mounted generation at specified buses
- EV charging: Add time-varying loads at designated buses
- Storage: Add ESS at candidate buses with charge/discharge modeling
- **Important**: Document all modifications explicitly. State "The base IEEE 33-bus system is modified by adding..."

### TSG Expectations
- **Minimum**: IEEE 33-bus + IEEE 69-bus or 123-bus
- **DER papers**: Must include renewable profiles, not just static DER injection
- **Must show**: Performance under varying DER penetration levels

## TSTE-Specific Requirements

TSTE papers must include **time-series validation** beyond static test systems:

### Required Data Sources
| Data Type | Source | URL/Reference |
|-----------|--------|---------------|
| Wind profiles | NREL Wind Toolkit | https://www.nrel.gov/grid/wind-toolkit.html |
| Solar irradiance | NREL NSRDB / PVWatts | https://nsrdb.nrel.gov/ |
| Load profiles | IEEE RTS-96 | IEEE standard |
| EV charging | NREL EVI-Pro | https://www.nrel.gov/transportation/evi-pro.html |
| Price signals | PJM / CAISO historical | Market data |

### Time-Series Requirements
- Minimum 24-hour simulation with hourly resolution
- Preferred: 8760-hour (full year) or representative week/season
- Must show at least 3 scenarios: low / medium / high renewable penetration
- Correlated profiles: wind and solar should be co-located and time-correlated, not independent

## Baseline Comparison Requirements

### Required Baselines
1. **At least 2 recent methods** (published within last 5 years)
2. **At least 1 PS-specific method** as ground truth:
   - OPF papers: Matpower DC-OPF or AC-OPF solution
   - Power flow: Newton-Raphson (Matpower)
   - State estimation: WLS estimator
   - Economic dispatch: standard lambda-iteration or Matpower
3. **Fair comparison**: Same test system, same assumptions, same objective
4. **Reproducibility**: Provide parameter settings for all baseline methods

### Comparison Metrics (Standard)
| Metric | Use When | Unit |
|--------|----------|------|
| Optimality gap | OPF methods | % |
| Computation time | All methods | s |
| Voltage violation | Power quality | pu or V |
| Line loading | Congestion | % |
| Convergence rate | Iterative methods | # iterations |
| Solution quality | Heuristic methods | % of optimal |

## Data Sourcing and Citation

### Must Cite
- Test system source: "The IEEE 118-bus test system data is obtained from [ref]."
- Modified systems: Cite original + document modifications
- Software: "Simulations are performed using Matpower 7.1 [ref]."
- Commercial solvers: "The optimization problem is solved using Gurobi 10.0 [ref]."

### Source References
| Source | Citation | URL |
|--------|----------|-----|
| IEEE test systems | University of Washington archive | https://labs.ece.uw.edu/pstca/ |
| Matpower cases | Zimmerman et al. (2011) | https://matpower.org/ |
| NREL data | NREL technical report | https://www.nrel.gov/ |
| Polish systems | Matpower case files | Included in Matpower |

## Scalability Testing Protocol

Test on at least 3 system sizes, reporting:

| Metric | Small | Medium | Large |
|--------|-------|-------|-------|
| System size | 30-57 bus | 118-300 bus | 2746+ bus |
| Computation time | report | report | report |
| Optimality gap | report | report | report |
| Memory usage | optional | report | report |
| Convergence | report | report | report |

### Scalability Plot Standard
- X-axis: number of buses (log scale if range > 10x)
- Y-axis: computation time (log scale)
- Show: your method + all baselines on same plot
- Include: trend line or curve fit

## Reviewer Red Flags

These will trigger immediate reviewer concern:

1. **Only IEEE 14-bus for TPWRS** — too trivial, automatic "insufficient validation"
2. **No baseline comparison** — reviewers cannot assess improvement without reference
3. **Synthetic data unlabeled** — if you generate data, state it explicitly
4. **Single operating point** — must test under multiple loading/generation scenarios
5. **Missing system parameters** — reviewer must be able to reproduce results
6. **Unfair baseline comparison** — tuning your method but using default parameters for baselines
7. **No scalability evidence** — claiming a method is "scalable" without testing on large systems

## Output Format

```
【Test System Report】

【Selected Systems】
- Primary: [name, bus count, source]
- Secondary: [name, bus count, source]
- Scalability: [name, bus count, source]

【Journal Alignment】
- Target journal: [TPWRS/TSG/TSTE]
- Minimum met: [yes/no — explain]
- Journal-specific additions: [list]

【Baselines】
- Method 1: [name, year, source]
- Method 2: [name, year, source]
- PS ground truth: [method, software, version]

【Data Sources】
- Test system data: [cite]
- Renewable profiles: [cite or "N/A"]
- Software: [cite with version]

【Scenario Design】
- Loading levels: [list]
- Renewable penetration: [list] (if applicable)
- Time horizon: [duration, resolution] (if applicable)

【Completeness Checklist】
- [ ] All system sources cited
- [ ] Modifications documented
- [ ] Scalability tested on 3+ sizes
- [ ] Baselines include recent + PS-specific
- [ ] Comparison is fair (same assumptions)
- [ ] Data availability statement included

【Next】Proceed to case study result tables and figures.
```

## Anti-patterns

- **Do not** use IEEE 14-bus as the sole test system for a TPWRS paper — it is a toy
- **Do not** compare against only your own previous methods — include methods from other research groups
- **Do not** report only computation time without solution quality — fast but wrong is not an achievement
- **Do not** use "typical" loading without specifying what "typical" means — define base case and stress conditions
- **Do not** claim scalability without testing on at least one system with 1000+ buses
- **Do not** skip citing the test system source — reviewers will notice and ask
- **Do not** modify a standard test system without documenting every change in the paper or appendix
- **Do not** use different test systems for different methods in the comparison table — same system, same conditions
