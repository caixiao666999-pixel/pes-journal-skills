---
name: pes-page-budget
description: Use when planning paper length for IEEE PES journals. Calculates word count, figure, and table budgets optimized for the 10-page two-column IEEE format. Triggers on: page budget, 10 page limit, paper too long, cut pages, IEEE column budget.
---

# PES Page Budget Strategy (pes-page-budget)

## Why This Skill Exists

All three PES Transactions enforce a **10-page hard cap** at initial submission. Papers exceeding 10 pages are returned without review — not rejected on merit, but administratively. This is the most common preventable rejection. The budget must be planned BEFORE writing, not discovered after.

## When to Trigger

- "How long should each section be?"
- "My paper is too long, what should I cut?"
- "Plan my page budget for TPWRS"
- After pes-structure-pes confirms the paper structure
- Before starting to write any section

## Key Conversion Factors

| Metric | IEEE Two-Column Value |
|---|---|
| Words per page (text only) | ~1000 words |
| Words per page (with figures) | ~800 words |
| Single-column figure width | 3.5 inches (8.89 cm) |
| Double-column figure width | 7.16 inches (18.19 cm) |
| Figure cost (single-column) | ~0.3 page |
| Figure cost (double-column) | ~0.5 page |
| Table cost (small, 4-6 rows) | ~0.2 page |
| Table cost (medium, 8-12 rows) | ~0.3 page |
| Table cost (large, 12+ rows) | ~0.4 page |
| Reference cost (per 10 entries) | ~0.2 page |

## Standard Budget Allocation (6 figures, 3 tables)

| Section | Pages | Words | Figures | Tables |
|---|---|---|---|---|
| Abstract | 0.2 | 150-200 | 0 | 0 |
| Introduction | 1.3 | 1100 | 0 | 0 |
| Problem Formulation | 1.5 | 1200-1500 | 1 | 1 |
| Proposed Method | 2.5 | 1800-2200 | 2 | 0 |
| Case Study | 3.0 | 1800-2200 | 3 | 2 |
| Conclusion | 0.3 | 250-350 | 0 | 0 |
| References | 0.7 | (35-45 refs) | 0 | 0 |
| **TOTAL** | **9.5** | **~7300** | **6** | **3** |
| **Buffer** | **0.5** | | | |

## Emergency Cut Priorities

When the paper exceeds 10 pages, cut in this order:

1. **First cut**: Merge or eliminate small tables (move parameter details to text)
2. **Second cut**: Reduce figure count (move supplementary figures to appendix or remove)
3. **Third cut**: Compress Introduction related work by 200 words
4. **Fourth cut**: Move sensitivity analysis details to appendix
5. **Last resort**: Compress Case Study secondary results (never cut main results)

## What NOT to Cut

- Main result table/figure (Case Study core evidence)
- Problem formulation equations (essential for reproducibility)
- Novelty statement in Proposed Method
- At least 2 baseline comparisons
- Contributions list in Introduction

## Post-Acceptance Rules

- Final papers may be up to 12 pages without overlength charges
- Pages 11-12: $250 per page (papers submitted Jan 1 2024+)
- Voluntary page charges: $110/page for first 12 pages (not obligatory)
- IEEE PES has a global annual page budget — even if you pay, the journal discourages excessively long papers

## Output Format

```
【Page Budget Plan】
【Target Journal】TPWRS | TSG | TSTE
【Format】IEEE two-column, 10-page hard cap

【Section Allocation】
| Section | Pages | Words | Figures | Tables |
|---|---|---|---|---|
[dynamic allocation based on paper needs]

【Total Figures】[N] (max recommended: 6-7)
【Total Tables】[N] (max recommended: 3-4)

【Emergency Cut Priority】
  1. [specific cut 1]
  2. [specific cut 2]
  3. [specific cut 3]

【Post-Acceptance Budget】
  - Current plan: [X] pages
  - Available expansion: up to 12 pages ($250/page for pages 11-12)

【Next】pes-math-notation before drafting Problem Formulation
```

## Anti-patterns

- **Do not** budget exactly 10.0 pages — leave 0.3-0.5 page buffer for LaTeX spacing adjustments
- **Do not** count figures as "free space" — every figure costs column inches
- **Do not** cut Proposed Method or Case Study to save space — cut Introduction first
- **Do not** exceed 7 figures + 4 tables — more visual elements compress text below viable levels
- **Do not** discover the page limit after writing — plan before the first draft
