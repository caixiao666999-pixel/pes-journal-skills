---
name: pes-abstract-pes
description: Write PES-specific abstracts: 150-200 words, single paragraph, self-contained, with quantified results. Use when writing or reviewing the abstract. Triggers on: PES abstract, write abstract, IEEE abstract.
---

# PES Abstract Writing Skill

## Why This Skill Exists

The abstract is the most-read and most-judged part of any PES paper. Reviewers form their initial opinion based on the abstract alone. A well-structured abstract with quantified results signals rigorous work; a vague abstract without numbers signals hand-waving. This skill enforces the 150-200 word, single-paragraph, self-contained structure that TPWRS, TSG, and TSTE editors expect.

## When to Trigger

- Writing the abstract for a new PES paper
- Revising an abstract after reviewer feedback
- Checking an existing abstract against PES conventions
- Converting a conference abstract to a journal version

## 5-Part Structure

A PES abstract must contain exactly these five elements, in this order:

### Part 1: Background (1 sentence)
- Establish the domain and context
- Start broad but relevant — do not explain what a power grid is
- Example: "Optimal power flow (OPF) is fundamental to power system operation, yet its nonconvexity remains a computational challenge for real-time applications."

### Part 2: Problem (1 sentence)
- State the specific gap or limitation this paper addresses
- Must be concrete, not vague
- Example: "Existing convex relaxation methods either produce loose bounds or fail to converge under heavy loading conditions."
- Anti-example: "There are still many challenges in this area." (too vague)

### Part 3: Method (2-3 sentences)
- Describe the proposed approach at a conceptual level
- Include the key technical idea without drowning in detail
- Name the method class (convex relaxation, decomposition, learning-based, etc.)
- Example: "We propose a tight quadratic convex relaxation (QCR) that strengthens the standard SOCP relaxation through valid inequalities derived from the McCormick envelope. The proposed formulation is solved via an augmented Lagrangian method with warm-starting from a DC-OPF solution."

### Part 4: Key Results with Numbers (1-2 sentences)
- **Must include at least one quantified result**
- Report the most impressive metric: computation speedup, optimality gap, accuracy
- Use specific numbers with units or percentages
- Example: "On the IEEE 118-bus and Polish 3012-bus systems, the proposed method reduces computation time by 45% compared to SDP-based approaches while maintaining solutions within 0.1% of global optimality."
- Anti-example: "Simulation results demonstrate the effectiveness of the proposed method." (no numbers — instant reviewer skepticism)

### Part 5: Significance (1 sentence)
- Why this matters to the PES community
- What capability does this unlock
- Example: "The approach enables real-time OPF solutions for large-scale transmission systems with guaranteed near-optimality."

## Word Count and Format Rules

| Rule | Requirement | Consequence of Violation |
|------|-------------|--------------------------|
| Word count | 150-200 words (HARD limit) | Editor may desk-reject or require revision |
| Paragraphs | Single paragraph, no line breaks | Formatting violation |
| Self-contained | No citations, no undefined acronyms | Unreadable in isolation |
| Quantified results | At least 1 numerical result | "No evidence of effectiveness" |
| Tense | Present or past, consistent | Inconsistency distracts |

## Self-Contained Rules

The abstract must be fully understandable without reading the paper. This means:

### No Citations
- Write "[1]" nowhere in the abstract
- If you need to reference prior work, describe it: "Existing convex relaxation methods..." not "The method in [1]..."

### No Undefined Acronyms
- Define at first use: "optimal power flow (OPF)", not just "OPF"
- Exception: universally known terms that do not need expansion (IEEE, MW)
- Common PES acronyms to define: OPF, SCOPF, SOCP, SDP, MILP, DER, ESS, VVO, NR, PF

### No Section References
- Do not write "as shown in Section IV" or "described in detail later"
- The abstract must stand alone

### No Forward References
- Do not reference figures, tables, or appendices
- Do not reference "the proposed algorithm" without saying what it does

## Voice and Tone

### Acceptable
- "We propose..." (active, first person)
- "This paper presents..." (acceptable but less preferred)
- "A method is proposed that..." (passive, acceptable)
- Past tense for completed work: "We evaluated...", "Tests showed..."

### Not Acceptable
- "In this paper, we try to..." (hedging — do not use "try", "attempt", "seek to")
- "To the best of our knowledge, this is the first..." (save for introduction)
- "A novel method is proposed that may potentially..." (no "may potentially")
- "Preliminary results suggest..." (this is a journal, not a conference abstract)

## Quantified Results Checklist

Include at least one of these:
- [ ] Percentage improvement: "reduces computation time by 45%"
- [ ] Absolute performance: "solves the 3012-bus system in 2.3 seconds"
- [ ] Accuracy metric: "within 0.1% of global optimality"
- [ ] Comparison metric: "outperforms [method type] by 30% in convergence speed"
- [ ] Scale validation: "validated on systems up to 3012 buses"

### Reporting Results Correctly
- Include both metric and comparison: "reduces X by Y% compared to Z"
- Include test system size: "on the IEEE 118-bus system"
- Do not cherry-pick: report the representative result, not the best-case outlier

## Keywords

- Up to 10 keywords from the IEEE keyword database
- Order: domain-specific first, method-specific second
- Example: "Optimal power flow, convex relaxation, quadratic programming, power system optimization, computational efficiency, real-time operation, transmission systems, IEEE 118-bus system."
- Check IEEE Xplore keyword suggestions for standard terms

## Template

```
[Background context, 1 sentence]. [Specific problem or gap, 1 sentence].
[Proposed method description, 2-3 sentences]. [Key result with
quantified comparison, 1-2 sentences]. [Significance statement, 1 sentence].
```

### Example (186 words)

```
Optimal power flow (OPF) is fundamental to economical and secure
power system operation, yet its nonconvex nature poses persistent
computational challenges for real-time applications. Existing convex
relaxation methods either produce loose bounds on large systems or
fail to converge under stressed operating conditions. We propose a
tightened quadratic convex relaxation (QCR) that augments the standard
SOCP relaxation with McCormick-derived valid inequalities and a
warm-starting strategy based on DC-OPF solutions. The resulting
formulation is solved via an augmented Lagrangian method with adaptive
penalty parameter tuning. On the IEEE 118-bus and Polish 3012-bus
test systems, the proposed method reduces average computation time by
45% compared to SDP-based approaches while maintaining solutions
within 0.1% of global optimality across 1200 random loading scenarios.
The approach enables deterministic near-optimal OPF solutions for
large-scale transmission systems within the time frame required for
real-time dispatch.
```

## Output Format

```
【PES Abstract Draft】

【Word Count】[number] words
【Structure Check】
- Background: [present/missing] — "[excerpt]"
- Problem: [present/missing] — "[excerpt]"
- Method: [present/missing] — "[excerpt]"
- Quantified Result: [present/missing] — "[excerpt]"
- Significance: [present/missing] — "[excerpt]"

【Self-Contained Check】
- Undefined acronyms: [list]
- Citations found: [yes/no]
- Section references: [yes/no]

【Quantified Results】
- Metrics included: [list]
- Missing metrics: [list what should be added]

【Suggested Keywords】
[list up to 10 from IEEE keyword database]

【Draft Abstract】
[full text]

【Next】Review with pes-conclusion-pes for consistency between abstract claims and conclusion.
```

## Anti-patterns

- **Do not** exceed 200 words — this is a hard IEEE limit, not a suggestion
- **Do not** use "this paper" more than once; vary with "we propose" or passive constructions
- **Do not** include citations [1] in the abstract — it must be self-contained
- **Do not** use hedge language ("to the best of our knowledge", "preliminary results suggest") — this is a journal paper
- **Do not** write "simulation results show the effectiveness" without numbers — state the specific improvement
- **Do not** define acronyms you never use again in the abstract
- **Do not** describe the paper structure ("Section II presents...") — the abstract is about content, not navigation
- **Do not** split the abstract into multiple paragraphs — IEEE format requires a single paragraph
