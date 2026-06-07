---
name: pes-conclusion-pes
description: Write PES-specific conclusions: concise summary, no new claims, bounded future work. Use when writing or reviewing the conclusion. Triggers on: PES conclusion, write conclusion, IEEE conclusion.
---

# PES Conclusion Writing Skill

## Why This Skill Exists

PES conclusions are routinely bloated with section-by-section summaries, unsubstantiated new claims, or vague future work. Reviewers flag these as "Conclusion does not accurately reflect contributions" or "Future work is too generic." This skill enforces a tight, claims-bounded conclusion that matches what the Case Study actually demonstrated and gives reviewers nothing to complain about.

## When to Trigger

- Writing the Conclusion section of a PES journal paper
- Revising the conclusion after reviewer feedback
- Checking conclusion consistency against abstract and results
- Converting a conference conclusion to a journal version (needs tightening, not expanding)

## Target Specifications

| Property | Requirement |
|----------|-------------|
| Word count | 250-350 words for a 10-page paper |
| Structure | 4-part: contributions, findings, limitation, future work |
| New claims | ZERO — every claim must trace to Case Study results |
| New citations | ZERO — no references in the Conclusion |
| Section summary | NONE — do not walk through sections I, II, III... |

## 4-Part Structure

### Part 1: Contribution Restatement (2-3 sentences)

Restate the paper's contributions in past tense, as factual statements. These should mirror the contribution list from the Introduction but be phrased as accomplishments, not promises.

**Template**:
```
This paper proposed [method name], a [method type] for [problem].
The main contributions are: (1) [contribution 1], (2) [contribution 2],
and (3) [contribution 3].
```

**Example**:
```
This paper proposed a tightened quadratic convex relaxation (QCR)
for the AC-OPF problem. The main contributions include the derivation
of McCormick-based valid inequalities that tighten the SOCP relaxation,
an augmented Lagrangian solution algorithm with adaptive warm-starting,
and a theoretical bound on the optimality gap.
```

**Check**: Can each contribution statement be verified in the Case Study section? If not, rewrite it.

### Part 2: Key Findings (1-2 sentences)

State the most important result(s) with numbers. These must appear in the Case Study tables/figures — no new numbers in the Conclusion.

**Template**:
```
Numerical experiments on [test systems] demonstrate that the proposed
method [key metric] compared to [baseline], while maintaining [quality metric].
```

**Example**:
```
Numerical experiments on IEEE 118-bus and Polish 3012-bus systems
demonstrate that QCR reduces computation time by 45% compared to
SDP-based methods, while maintaining solutions within 0.1% of global
optimality across 1200 loading scenarios.
```

**Check**: Is every number in this paragraph also in the Results section? If not, move it or remove it.

### Part 3: Limitation (1 sentence)

Acknowledge the primary limitation honestly. Reviewers respect this; omitting it is a red flag.

**Template**:
```
The current formulation assumes [assumption], which limits
applicability to [scope restriction].
```

**Examples**:
- "The current formulation assumes balanced three-phase operation and does not account for unbalanced loads in distribution networks."
- "The method relies on convex relaxations that may produce infeasible solutions under extreme loading conditions, requiring a post-processing recovery step."
- "The scalability analysis is limited to systems with up to 3012 buses, and performance on interconnection-scale systems remains untested."

**Check**: Is this limitation actually addressed by your future work? It should be.

### Part 4: Future Work (1-2 sentences)

Must be specific and bounded. Each future work item should be a concrete extension, not a wish.

**Template**:
```
Future work will focus on [specific extension], including [specific
technical direction].
```

**Good examples** (specific, bounded):
- "Future work will extend the formulation to three-phase unbalanced distribution systems by incorporating phase-coupling constraints."
- "Future work will integrate the QCR formulation into a security-constrained OPF framework with corrective switching actions."
- "Ongoing work addresses the extension to multi-period OPF with battery storage and renewable uncertainty via robust optimization."

**Bad examples** (vague, unbounded):
- "Future work will explore more complex systems." (what systems? what complexity?)
- "The method can be applied to other optimization problems in power systems." (which ones?)
- "Further improvements to the algorithm will be investigated." (what improvements?)

## Consistency Check: Abstract vs. Conclusion

The conclusion must be consistent with the abstract. Check:

| Abstract Claim | Conclusion Match |
|----------------|-----------------|
| Method described | Same method name and type |
| Key result quoted | Same numbers or more conservative |
| Significance stated | Reflected in contribution restatement |
| No claim in abstract missing from conclusion | |
| No claim in conclusion absent from abstract | |

**Rule**: If the abstract claims "reduces time by 45%", the conclusion must not say "reduces time by up to 50%" unless the results section supports the 50% figure.

## Words and Phrases to Avoid

| Avoid | Why | Replace With |
|-------|-----|-------------|
| "In conclusion, ..." | Redundant — reader knows this is the conclusion | Start directly with contribution statement |
| "To summarize, ..." | Signals section-by-section summary incoming | Restate contributions, do not summarize |
| "In summary, ..." | Same as above | Same as above |
| "In this paper, we have presented a comprehensive study of ..." | Too vague | "This paper proposed [specific method] for [specific problem]" |
| "future work will be conducted" | Passive and vague | "Future work will extend..." |
| "more realistic scenarios" | What is unrealistic about current ones? | Name the specific scenario class |
| "the proposed method shows promising results" | "Promising" is hedging | State the actual result with numbers |
| "extensive simulations" | Subjective — how many? | "Simulations on [N] systems across [M] scenarios" |

## Transition from Results to Conclusion

Do not add transitional paragraphs between Results and Conclusion. The Conclusion section starts immediately with contribution restatement.

**Do not** write: "Based on the simulation results presented above, we can draw the following conclusions:"

**Instead**, start directly: "This paper proposed [method] for [problem]."

## Output Format

```
【PES Conclusion Draft】

【Word Count】[number] words (target: 250-350)
【Structure Check】
- Contribution restatement: [present/missing] — [excerpt]
- Key findings with numbers: [present/missing] — [excerpt]
- Limitation: [present/missing] — [excerpt]
- Future work: [present/missing] — [excerpt]

【Claims Audit】
- Claims traceable to Results: [list]
- Claims NOT in Results: [list — MUST REMOVE]
- New citations: [list — MUST REMOVE]

【Consistency with Abstract】
- Method name matches: [yes/no]
- Numbers consistent: [yes/no]
- Significance aligned: [yes/no]

【Vague Language Check】
- Hedge words found: [list]
- Section summaries found: [list]
- Generic future work found: [list]

【Draft Conclusion】
[full text]

【Next】Cross-check with pes-abstract-pes to ensure abstract and conclusion are consistent.
```

## Anti-patterns

- **Do not** write a section-by-section summary ("Section II introduced..., Section III proposed..., Section IV tested...") — this wastes the reader's time
- **Do not** introduce new claims or results not present in the Case Study section
- **Do not** cite new references in the Conclusion — all citations belong in earlier sections
- **Do not** begin with "In conclusion" or "To summarize" — start directly with your contributions
- **Do not** write vague future work like "applying to more complex systems" — name the specific extension
- **Do not** claim your method is "promising" — state what it actually achieved with numbers
- **Do not** exceed 350 words for a standard 10-page paper — the conclusion is not the place for extended discussion
- **Do not** repeat the abstract verbatim — the conclusion should reflect accomplishment (past), the abstract reflects the paper (present)
