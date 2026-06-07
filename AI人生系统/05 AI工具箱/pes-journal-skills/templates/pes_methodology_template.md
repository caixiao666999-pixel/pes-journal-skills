# PES Methodology Paper Structure Template

> Full section-by-section template for IEEE Power & Energy Society journal papers.
> Based on IEEE two-column LaTeX format (IEEEtran class).
> Word/section budgets assume an 8-page Regular Research Paper.

---

## Overall Page Budget

| Section | Pages | Words (approx.) | Notes |
|:--------|:------|:----------------|:------|
| I. Introduction | 1.5 | 900--1,100 | Problem, gap, contribution, paper outline |
| II. Related Work / Literature Review | 0.5--1 | 300--600 | Can be merged into Introduction for short papers |
| III. Problem Formulation | 1--1.5 | 600--900 | Mathematical formulation, assumptions |
| IV. Proposed Method | 2--2.5 | 1,200--1,500 | Core technical contribution |
| V. Case Studies / Results | 2--2.5 | 1,200--1,500 | Experiments, comparisons, analysis |
| VI. Conclusion | 0.5 | 300--500 | Contribution, finding, limitation, future work |
| References | 0.5--1 | -- | 30--50 references typical |
| **Total** | **8 + 2 (refs)** | **~5,000--6,000** | |

---

## LaTeX Preamble Reminders

```latex
\documentclass[journal]{IEEEtran}
% For TPWRS/TSG/TSTE, use:
% \documentclass[journal]{IEEEtran}

\usepackage{amsmath,amssymb,amsfonts}
\usepackage{algorithmic}
\usepackage{algorithm}
\usepackage{graphicx}
\usepackage{textcomp}
\usepackage{xcolor}
\usepackage{booktabs}       % Professional tables with \toprule, \midrule, \bottomrule
\usepackage{bm}             % Bold math symbols
\usepackage{multirow}       % Multi-row table cells
\usepackage{hyperref}

% IEEE does NOT allow:
% - \usepackage{cite} (use \bibliographystyle{IEEEtran})
% - Custom fonts or font packages
% - \usepackage{subfig} with \listofsubfigures
```

---

## Section I: Introduction

### Content Guidance

Write LAST (after all other sections are finalized).

**Paragraph 1 -- Context and Motivation (2--3 sentences)**
- What is the broad power system problem?
- Why is it important now (renewable integration, grid modernization, etc.)?

> [BROAD PROBLEM STATEMENT]. [WHY IT MATTERS NOW]. [SCALE OF THE CHALLENGE].

**Paragraph 2 -- Current State of the Art (3--4 sentences)**
- What methods currently exist?
- Group into 2--3 categories with representative citations.
- Be specific about what each category can do.

**Paragraph 3 -- Gap / Limitation (2--3 sentences)**
- What is the specific unsolved problem or limitation?
- Why do existing methods fall short?

> However, existing approaches suffer from [LIMITATION 1], and cannot handle [LIMITATION 2]. In particular, [SPECIFIC GAP] remains an open challenge.

**Paragraph 4 -- Proposed Contribution (2--3 sentences)**
- State the contribution clearly and specifically.
- Use "This paper proposes..." (not "This paper tries to...").

> This paper proposes a [METHOD NAME] for [SPECIFIC PROBLEM]. The key idea is to [CORE INNOVATION]. The main contributions are:
> 1. [CONTRIBUTION 1: Specific and measurable]
> 2. [CONTRIBUTION 2: Specific and measurable]
> 3. [CONTRIBUTION 3: Optional, if applicable]

**Paragraph 5 -- Paper Organization (3--4 sentences)**

> The remainder of this paper is organized as follows. Section II [DESCRIBES RELATED WORK / FORMULATES THE PROBLEM]. Section III presents the proposed [METHOD NAME]. Section IV provides the case study setup and results. Section V discusses [IMPLICATIONS / SENSITIVITY]. Section VI concludes the paper.

### Word Budget: 900--1,100 words
### Figure/Table: None typically.

---

## Section II: Related Work / Literature Review

### Content Guidance

> Can be omitted for short papers; merge key citations into Introduction Paragraph 2.

**Subsection IIA -- Category 1 (e.g., Optimization-based methods)**
- 3--5 sentences covering 4--6 papers.
- End with what this category cannot do.

**Subsection IIB -- Category 2 (e.g., Learning-based methods)**
- 3--5 sentences covering 4--6 papers.
- End with what this category cannot do.

**Subsection IIC -- Positioning**
- 2 sentences summarizing the gap and how this paper fills it.

> Table I summarizes the comparison of existing methods.

### Word Budget: 300--600 words
### Figure/Table: Optional comparison table (Table I).

---

## Section III: Problem Formulation

### Content Guidance

**Subsection IIIA -- System Model**
- Describe the power system model (bus network, generators, loads, etc.).
- Define key variables and notation.
- Include a system diagram if helpful.

> Consider a [SYSTEM DESCRIPTION, e.g., transmission network with N buses and L branches]. Let [DEFINE KEY VARIABLES]. The system topology is shown in Fig. [X].

**Subsection IIIB -- Objective Function**

> The objective is to [MINIMIZE / MAXIMIZE] [OBJECTIVE]:
> \begin{equation}
>   \min_{[\DECISION VARIABLES]} \quad [OBJECTIVE FUNCTION]
> \end{equation}
> where [EXPLAIN TERMS].

**Subsection IIIC -- Constraints**
- List all constraints with clear physical meaning.
- Group by type (power flow, generator limits, line limits, etc.).

> Subject to:
> 1) Power balance constraints: [EQUATION]
> 2) Generator limits: [EQUATION]
> 3) Branch flow limits: [EQUATION]
> 4) Voltage limits: [EQUATION]
> 5) [ADDITIONAL CONSTRAINTS]

**Subsection IIID -- Challenges / Complexity**
- Why is this problem hard? (NP-hard, non-convex, stochastic, etc.)
- This motivates the need for the proposed method.

### Word Budget: 600--900 words
### Figure/Table: System diagram (Fig. 1). Notation table if many variables.

---

## Section IV: Proposed Method

### Content Guidance

**Subsection IVA -- Overview / Architecture**
- High-level description of the proposed approach.
- Include a flowchart or block diagram.

> Fig. [X] illustrates the overall architecture of the proposed [METHOD NAME]. The framework consists of [N] main stages: [LIST STAGES].

**Subsection IVB -- [Key Component 1, e.g., Feature Extraction]**
- Detailed technical description.
- Include equations, algorithms, or pseudocode.

**Subsection IVC -- [Key Component 2, e.g., Optimization Core]**
- Core algorithm or model.
- Include complexity analysis if applicable.

> The computational complexity of Algorithm [X] is O([COMPLEXITY]).

**Subsection IVD -- [Key Component 3, e.g., Convergence / Feasibility]**
- Theoretical guarantees, convergence proof, or feasibility analysis.
- This is what distinguishes a PES paper from a purely applied ML paper.

> **Proposition 1**: [STATEMENT]. *Proof*: [SKETCH OR REFERENCE TO APPENDIX].

**Subsection IVE -- Implementation Details**
- Practical considerations: parameter tuning, computational setup, software.

> The proposed method is implemented in [LANGUAGE] using [LIBRARIES]. All experiments are conducted on a machine with [SPECIFICATIONS].

### Word Budget: 1,200--1,500 words
### Figure/Table: Architecture diagram (Fig. 2), Algorithm block, complexity table.
### Placement Hint: This is the paper's core value. Allocate the most space here.

---

## Section V: Case Studies and Results

### Content Guidance

**Subsection VA -- Experimental Setup**
- Test system description (IEEE bus systems, real-world data).
- Data sources and preprocessing.
- Benchmark methods for comparison.
- Performance metrics.
- Hardware and software environment.

> The proposed method is tested on [TEST SYSTEMS]. The load and renewable generation profiles are obtained from [DATA SOURCE]. The following methods are used as benchmarks:
> 1) [BENCHMARK 1]: [BRIEF DESCRIPTION AND CITATION]
> 2) [BENCHMARK 2]: [BRIEF DESCRIPTION AND CITATION]
> 3) [BENCHMARK 3]: [BRIEF DESCRIPTION AND CITATION]

**Subsection VB -- Baseline Results**
- Main quantitative comparison (Table + Figure).
- Discuss solution quality and computational time.

> Table [X] compares the performance of all methods on the [TEST SYSTEM]. The proposed method achieves [KEY RESULT] while requiring only [TIME].

**Subsection VC -- Scalability Analysis**
- Results on progressively larger test systems.
- Show computation time scaling.

> Fig. [X] shows the computation time as a function of system size. The proposed method scales [WELL / POORLY] because [REASON].

**Subsection VD -- Sensitivity / Robustness Analysis**
- How results change with key parameters.
- Out-of-distribution or stress test results.

> Fig. [X] presents the sensitivity of [METRIC] to [PARAMETER]. The method maintains [PERFORMANCE] across [RANGE].

**Subsection VE -- Discussion**
- Interpret results. What do they mean?
- Address any unexpected findings.
- Practical implementation considerations.

### Word Budget: 1,200--1,500 words
### Figure/Table: 2--3 tables, 3--4 figures (results, convergence, sensitivity).
### Placement Hint: Each figure should make ONE clear point. Do not overcrowd.

---

## Section VI: Conclusion

### Content Guidance

> Use the `conclusion_template_pes.md` for detailed guidance.

**Paragraph 1 -- Contribution restatement (2--3 sentences)**

> This paper presented a [METHOD NAME] for [PROBLEM]. [KEY CONTRIBUTION]. The method was validated on [TEST SYSTEMS].

**Paragraph 2 -- Key finding (1--2 sentences)**

> Results demonstrate [STRONGEST QUANTITATIVE FINDING].

**Paragraph 3 -- Limitation (1 sentence)**

> A limitation is [HONEST LIMITATION].

**Paragraph 4 -- Future work (1--2 sentences)**

> Future work will [SPECIFIC NEXT STEP].

### Word Budget: 300--500 words
### Figure/Table: None.

---

## Appendix (Optional)

- Detailed proofs.
- Extended derivations.
- Additional numerical results.
- Full parameter tables.

> Appendices do not count toward the page limit in most IEEE PES journals, but check specific journal guidelines.

---

## Figure and Table Guidelines

### Figures
- Resolution: minimum 300 DPI.
- Format: vector (PDF/EPS) preferred; high-resolution PNG acceptable.
- Width: single-column (3.5 in) or double-column (7.16 in).
- Font size: minimum 8pt in the figure (readers use printed copies).
- Caption: below the figure. Describe what is shown, not just "Results."
- Example: "Fig. 3. Computation time comparison of four methods on test systems ranging from 14 to 2383 buses. The proposed PINN-OPF (red) maintains sub-second solve times across all system sizes."

### Tables
- Use `booktabs` style (`\toprule`, `\midrule`, `\bottomrule`).
- No vertical lines.
- Caption: above the table.
- Bold the best result in each column.
- Include units in column headers.

---

## Common Formatting Mistakes to Avoid

1. **Equation numbering**: All numbered equations are referenced in the text.
2. **Citation style**: IEEE uses [1], [2], not (Author, Year). Use `\cite{key}`.
3. **Abbreviations**: Define on first use: "optimal power flow (OPF)".
4. **Units**: Use SI units consistently. Use `\mathrm{}` for units in equations: `$P$ [MW]`.
5. **Active voice**: Prefer "The proposed method achieves..." over "It is achieved by..."
6. **Tense**: Use present tense for the paper's content ("Section III presents..."), past tense for experiments ("The system was tested...").
7. **Figure references**: Always reference figures in the text ("as shown in Fig. 3").
8. **No orphan figures**: Every figure must be discussed in the text.
9. **Column balance**: Balance the two columns on the last page (use `\balance` before `\end{document}` in IEEEtran).

---

## Placeholder Markers Quick Reference

When drafting, use these markers to flag incomplete sections:

| Marker | Meaning |
|:-------|:--------|
| `[LIKE THIS]` | Text to be filled in by the author |
| `[TODO: ...]` | Task to complete (e.g., `[TODO: add IEEE 300-bus results]`) |
| `[REF]` | Citation needed |
| `[FIG X]` | Figure placeholder |
| `[TBL X]` | Table placeholder |
| `[CHECK: ...]` | Verify a claim or number |
| `[FIXME]` | Known issue to resolve |

---

*Template version: 2026-06-07 | Part of PES Journal Skills toolkit*
