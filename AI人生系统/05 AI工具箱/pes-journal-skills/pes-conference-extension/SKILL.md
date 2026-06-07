---
name: pes-conference-extension
description: Conference-to-journal extension verification and strategy. Ensures 60% new content requirement is met and guides the expansion of PES conference papers into full journal submissions. Use when extending a conference paper. Triggers on: conference extension, expand conference paper, 60% new content.
---

# PES Conference-to-Journal Extension Skill

## Purpose

IEEE PES requires that journal extensions of conference papers contain at least **60% substantively new content**. This skill quantifies the gap, plans the expansion, and verifies compliance before submission. It applies to **all PES conferences** (General Meeting, T&D, ISGT, PowerTech, PSCC, etc.) extending into PES journals (TPWRS, TSG, TSTE, etc.).

---

## 1. The 60% New Content Rule

### Rule Statement

> A journal paper based on a prior conference publication must contain at least 60% new technical content relative to the conference version. Reformatting, rewording, or reorganizing existing content does **not** count toward the 60%.

### Scope

- Applies PES-wide across all PES-sponsored conferences and transactions.
- Covers both full papers and short/letter extensions.
- The rule is enforced at editorial discretion; borderline cases invite desk rejection.

### Self-Citation Requirement

The journal paper **must** cite the conference paper with a disclosure statement:

> "A preliminary version of this work was presented at [Conference Name], [Year] [ref]."

This citation must appear in the introduction or a dedicated acknowledgments/footnote section.

---

## 2. Cover Letter Disclosure

The cover letter **must** disclose the conference version:

```
Dear Editor,

We submit the manuscript "[Title]" for consideration in [Journal].

We disclose that a preliminary version of this work appeared as:
  [Authors], "[Conf Title]," in Proc. [Conference], [Year]. [Ref]

The journal version contains approximately [X]% new content, including:
  - [New contribution 1]
  - [New contribution 2]
  - [New contribution 3]

We believe this work substantially extends the conference version
and is suitable for [Journal].
```

Failure to disclose is grounds for rejection and may trigger ethical review.

---

## 3. New Content Quantification Methodology

### Step 1: Inventory the Conference Paper

Create a section-by-section inventory of the conference paper:

| Section | Pages | Key Content |
|---------|-------|-------------|
| Intro | ~1.0 | Problem statement, contributions |
| Formulation | ~2.0 | Mathematical model |
| Method | ~2.0 | Algorithm description |
| Case Study | ~2.0 | Test system, results |
| Conclusion | ~0.5 | Summary |
| **Total** | **~7.5** | |

### Step 2: Identify What Is New

For each section, tag content as:

- **[NEW]**: Not present in conference version at all
- **[EXTENDED]**: Present in conference but significantly deepened (new proofs, new scenarios, new analysis)
- **[CARRIED]**: Substantively identical to conference version

### Step 3: Calculate New Content Ratio

```
New Content Ratio = (NEW pages + 0.5 x EXTENDED pages) / Total journal pages
```

**Target**: >= 60%. Aim for 65-70% to have safety margin.

### Step 4: Generate Compliance Report

Output format:

```
【Conference Extension Compliance Report】
Conference paper: [Citation]
Journal target: [Journal]
Total journal pages (est.): [N]

Section-by-section breakdown:
  - Section X: [X.X] pages — [NEW/EXTENDED/CARRIED] — [description]
  - ...

New content ratio: [X.X%]
Verdict: [PASS >= 60% / NEEDS MORE < 60%]
Gap: [X.X%] additional new content needed
Recommended additions: [specific suggestions]
```

---

## 4. Expansion Strategy by Section

### 4.1 Introduction

| Strategy | New Content Yield |
|----------|-------------------|
| Expand literature review with 5-8 additional references | Medium |
| Add detailed gap analysis table | Medium |
| Clearly delineate new contributions vs. conference version | High |
| Add motivational examples or real-world context | Medium |

### 4.2 Problem Formulation

| Strategy | New Content Yield |
|----------|-------------------|
| Add proofs of convexity, existence, or uniqueness | High |
| Expand from single-period to multi-period formulation | High |
| Add additional constraints (network, stability, reserve) | High |
| Derive equivalent reformulations (SOCP, SDP, MILP) | High |
| Compare with alternative formulations | Medium |

### 4.3 Methodology / Algorithm

| Strategy | New Content Yield |
|----------|-------------------|
| Add convergence proof or analysis | High |
| Extend algorithm to handle larger scale (decomposition) | High |
| Add computational complexity analysis | High |
| Introduce parallel/distributed variant | High |
| Compare with 2-3 alternative algorithms | High |

### 4.4 Case Study

| Strategy | New Content Yield |
|----------|-------------------|
| Add a second (larger) test system (e.g., IEEE 118-bus or 300-bus) | High |
| Expand from single scenario to multi-scenario analysis | High |
| Add sensitivity analysis on key parameters | High |
| Add scalability tests (computation time vs. system size) | High |
| Compare with 2-3 benchmark methods (not just one) | High |
| Add realistic data considerations (forecast errors, outages) | Medium |

### 4.5 Discussion / Additional Analysis (NEW section)

| Strategy | New Content Yield |
|----------|-------------------|
| Add a Discussion section (often absent in conference papers) | High |
| Practical implementation considerations | Medium |
| Limitations and future work (expanded) | Medium |
| Generalizability analysis | Medium |

---

## 5. What Counts as New Content vs. Not

### Counts as New Content

- New mathematical formulations, constraints, or objective functions
- New theorems, proofs, or analytical results
- New test systems, scenarios, or case studies
- New numerical results, tables, or figures
- New algorithms or algorithmic variants
- New comparison benchmarks
- Sensitivity analysis, parametric studies
- Extended discussion, practical implications
- New references and expanded literature review

### Does NOT Count as New Content

- Reformatting from conference template to journal template
- Rewording or paraphrasing existing sentences
- Reorganizing section order
- Translating equations from one notation to another
- Adding minor clarifications or typo fixes
- Splitting a section into subsections without new substance
- Changing figure style or color scheme
- Adding acknowledgments or author bios

### Gray Zone (Proceed with Caution)

- Translating code/algorithm description into pseudocode — partial credit only
- Expanding a table with one additional column — marginal
- Adding numerical precision to previously approximate results — marginal

---

## 6. Workflow

```
Input: Conference paper (PDF or text) + Target journal

Step 1: Inventory conference paper sections
Step 2: Identify planned expansion areas
Step 3: Quantify new content ratio
Step 4: If < 60%:
    → Recommend specific additions (prioritize High-yield strategies)
    → Re-quantify after planned additions
Step 5: Verify self-citation is included
Step 6: Generate cover letter disclosure paragraph
Step 7: Output compliance report with 【】 markers
```

---

## 7. Output Format

All outputs use 【】 markers for machine-readable sections:

```
【Conference Extension Analysis】
Conference: [name, year]
Journal target: [name]
Status: [assessment]

【New Content Inventory】
| Section | Conf Pages | Journal Pages | NEW | EXTENDED | CARRIED |
|---------|-----------|---------------|-----|----------|---------|
| ...     | ...       | ...           | ... | ...      | ...     |

【New Content Ratio】
Ratio: [X.X%]
Target: >= 60%
Verdict: [PASS / FAIL]

【Expansion Recommendations】
(If FAIL or marginal:)
1. [Specific recommendation with estimated page yield]
2. [Specific recommendation with estimated page yield]
...

【Self-Citation Text】
(Ready-to-insert citation and disclosure statement)

【Cover Letter Disclosure】
(Ready-to-insert cover letter paragraph)
```

---

## 8. Anti-Patterns

| Anti-Pattern | Why It Fails | What to Do Instead |
|-------------|-------------|-------------------|
| Count reformatting as new content | Editors will notice; invites desk rejection | Only count substantive technical additions |
| Submit without citing the conference paper | Violates IEEE ethics policy; may trigger plagiarism detection | Always include self-citation with disclosure |
| Assume "more pages = more new content" | Page count alone is meaningless; content must be substantively new | Measure by section-level delta analysis |
| Copy-paste conference paper as skeleton and patch | Results in a disjointed paper that reviewers dislike | Restructure from scratch, incorporating conference results as a subset |
| Use identical figures from conference | Signals low effort to reviewers | Recreate figures with additional data, scenarios, or improved presentation |
| Claim "all results are new" without evidence | Not credible; reviewers will compare | Provide honest, section-by-section breakdown |
| Skip the cover letter disclosure | Editor may discover the conference paper independently; loss of trust | Always disclose proactively in cover letter |
| Submit to a different PES journal hoping editors won't notice | PES journals share conference paper databases | Disclose regardless of target journal |

---

## 9. Quick Checklist

Before submitting a conference extension:

- [ ] Self-citation included in introduction with disclosure wording
- [ ] Cover letter discloses conference version
- [ ] New content ratio >= 60% (aim for 65-70%)
- [ ] At least 2 sections have High-yield expansion
- [ ] Case study has additional test system or scenarios
- [ ] Figures are not identical to conference version
- [ ] Literature review has 5+ new references
- [ ] No more than 40% of text is carried from conference version
