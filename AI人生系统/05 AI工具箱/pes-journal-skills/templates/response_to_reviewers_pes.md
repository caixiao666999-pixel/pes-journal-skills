# PES Point-by-Point Response to Reviewers Template

> Structured template for IEEE PES journal revision responses.
> Guiding principle: Every comment gets a response. Every change is traceable.

---

## Document Header

> Fill in the bracketed items.

**Manuscript ID**: [PES-XXXXX-202X]
**Journal**: [IEEE Transactions on Power Systems / IEEE Trans. Smart Grid / IEEE Trans. Sustainable Energy]
**Title**: [FULL PAPER TITLE]
**Submission Date (original)**: [YYYY-MM-DD]
**Revision Date**: [YYYY-MM-DD]
**Revision Round**: [1st / 2nd / 3rd]

---

## General Response to Reviewers

> A brief (1--2 paragraph) note thanking the reviewers and summarizing major changes.

Dear Editor and Reviewers,

We sincerely thank the editor and all reviewers for their thoughtful and constructive comments, which have substantially improved the quality of this manuscript. We have carefully addressed each comment and believe the revised paper is significantly strengthened as a result.

The major changes include:
1. [MAJOR CHANGE 1, e.g., "Added validation on the IEEE 300-bus system and a realistic 2383-bus Polish system (Section V-C)"]
2. [MAJOR CHANGE 2, e.g., "Expanded the discussion of convergence properties with a formal proof sketch (Appendix A)"]
3. [MAJOR CHANGE 3, e.g., "Added a comparison with three additional state-of-the-art methods (Table IV)"]

A detailed point-by-point response follows. All changes in the revised manuscript are highlighted in [blue text / redline mode].

---

## Response Format Per Comment

> Use this template for each reviewer comment. Copy as many times as needed.

### Comment [R1.C1] -- Category: [CRITICAL / MAJOR / MINOR]

**Reviewer's Comment** (italicized):

> *"[EXACT QUOTE OF THE REVIEWER'S COMMENT]"*

**Author Response**:

[RESPONSE TEXT]

[If addressing with evidence, cite specific results, equations, or new analysis.]

[If disagreeing (rare), explain respectfully with evidence.]

**Location of Change**: [Section X, Page Y, Line Z] / [New Appendix Z] / [No change needed: EXPLANATION]

---

## Category Definitions

| Category | Definition | Requirement |
|:---------|:-----------|:------------|
| **CRITICAL** | Fundamental concern about validity, correctness, or scope | Must fully address with new analysis or substantial revision. Do not dismiss. |
| **MAJOR** | Significant concern about method, results, or presentation | Must address with explanation, additional experiments, or text revision. |
| **MINOR** | Clarification, typo, minor suggestion | Acknowledge and fix. Brief response is sufficient. |

> **Rule**: Address ALL CRITICAL and MAJOR comments with substantive responses. MINOR comments must be acknowledged even if the fix is trivial.

---

## Tone Guidelines

### DO:
- Thank the reviewer for each comment (brief, not effusive).
- State what was done before explaining why.
- Use evidence: new experiments, added proofs, cited literature.
- Be direct: "We agree with this observation and have [ACTION]."
- Acknowledge valid criticisms gracefully.

### DO NOT:
- Use defensive language ("the reviewer seems to misunderstand...").
- Dismiss a comment without evidence ("we believe this is not an issue").
- Be condescending ("as is well known in the literature...").
- Write lengthy justifications for minor points.
- Ignore or partially address a CRITICAL or MAJOR comment.

### Phrases for Common Situations:

| Situation | Suggested Phrasing |
|:----------|:-------------------|
| Agreeing | "We agree with this insightful comment and have..." |
| Clarifying a misunderstanding | "We appreciate this observation. To clarify, the proposed method does [X], and we have revised the text on [page/line] to make this explicit." |
| Adding new analysis | "Following the reviewer's suggestion, we have conducted [NEW ANALYSIS] and added the results in [LOCATION]." |
| Respectful disagreement | "We appreciate this concern. While [REVIEWER'S POINT] is valid in [CONTEXT], our work focuses on [DIFFERENT CONTEXT] because [REASON]. We have added a discussion of this scope limitation in [LOCATION]." |
| Minor fix | "We thank the reviewer for catching this. The text has been corrected." |

---

## Example Response: Common Reviewer Concern

> Reviewer says: "The test system is too small (only IEEE 14-bus). This is not convincing for a PES journal paper."

### Comment [R1.C3] -- Category: MAJOR

**Reviewer's Comment**:

> *"The authors only test on the IEEE 14-bus system. For a transaction paper, this is insufficient. The method should be validated on larger, more realistic systems to demonstrate scalability."*

**Author Response**:

We sincerely thank the reviewer for this important observation. We fully agree that validation on larger systems is essential for demonstrating the practical applicability of the proposed method.

In the revised manuscript, we have extended the case studies to include:
1. **IEEE 118-bus system**: With 54 generators and 186 branches, demonstrating scalability to medium-scale systems.
2. **IEEE 300-bus system**: A widely used benchmark in PES literature for large-scale validation.
3. **Polish 2383-bus system**: A realistic transmission grid model that validates computational tractability on systems with thousands of buses.

The results (new Table IV and Fig. 8) show that the proposed method maintains a computation time under 15 ms on the 2383-bus system, which is well within real-time dispatch requirements. The solution quality gap remains below 0.5% across all test systems, confirming that scalability is not a concern.

**Location of Change**: Section V, Subsections C and D (new), Pages 10--14; new Table IV and Fig. 8.

---

## PES-Specific Rules

### Revision Timeline
- **Standard resubmission window**: 3 months from decision letter date.
- **Extension requests**: Contact the editor before the deadline with a brief justification.
- **Late resubmission without extension**: May be treated as a new submission.

### Page Budget Considerations
- **TPWRS**: 8 pages standard + 2 pages for references/appendix. Additional pages require editor approval and incur overlength charges.
- **TSG**: 8 pages standard + 2 pages for references/appendix.
- **TSTE**: 8 pages standard + 2 pages for references/appendix.
- **Tip**: If new experiments significantly increase page count, consider moving detailed results to an appendix or supplementary material.

### Formatting the Revised Manuscript
- Highlight all changes (blue text or redline).
- Provide both a **marked-up version** and a **clean version**.
- Include a separate **response letter** (this document).

### Common PES Reviewer Concerns (Prepare For)
1. Test system too small -- always validate on at least IEEE 118-bus or larger.
2. Comparison with state-of-the-art insufficient -- include at least 3 recent methods.
3. Stochastic/unrealistic assumptions -- justify or test sensitivity.
4. Missing computational complexity analysis -- provide Big-O or empirical scaling.
5. Practical implementation barriers ignored -- discuss in a dedicated subsection.

---

## Full Response Document Template

> Copy and fill. Repeat the comment block for each reviewer comment.

---

**Manuscript ID**: [PES-XXXXX-202X]
**Journal**: [JOURNAL NAME]
**Title**: [PAPER TITLE]
**Revision Round**: [1st / 2nd / 3rd]
**Date**: [YYYY-MM-DD]

## General Response

[1--2 paragraphs summarizing major changes]

---

## Reviewer 1

### Comment R1.C1 -- Category: [CRITICAL / MAJOR / MINOR]

**Reviewer's Comment**:

> *"[EXACT QUOTE]"*

**Author Response**:

[RESPONSE]

**Location of Change**: [SECTION / PAGE / LINE]

---

### Comment R1.C2 -- Category: [CRITICAL / MAJOR / MINOR]

[REPEAT STRUCTURE]

---

## Reviewer 2

### Comment R2.C1 -- Category: [CRITICAL / MAJOR / MINOR]

[REPEAT STRUCTURE]

---

## Reviewer 3

[REPEAT FOR EACH REVIEWER]

---

*Template version: 2026-06-07 | Part of PES Journal Skills toolkit*
