# PES Conclusion Template

> A structured template for IEEE Power & Energy Society journal paper conclusions.
> Target: 1--2 paragraphs, typically 300--500 words for a full paper.

---

## Structure Overview

| Part | Role | Sentences | Content |
|:-----|:-----|:----------|:--------|
| 1 | Contribution restatement | 2--3 | What exactly did this paper do? Be specific, not vague. |
| 2 | Key finding with evidence | 1--2 | Strongest result, stated with quantitative backing. |
| 3 | Limitation | 1 | Honest, specific admission of scope boundary. |
| 4 | Future work | 1--2 | Bounded and concrete next steps (not a wishlist). |

---

## Fill-in Template

> Replace each `[PLACEHOLDER]` with your content.

### Part 1: Contribution Restatement (2--3 sentences)

This paper presented a [METHOD NAME] for [SPECIFIC PROBLEM] in [SYSTEM CONTEXT]. The proposed approach [KEY TECHNICAL CONTRIBUTION], addressing the [SPECIFIC GAP] identified in existing [LITERATURE CATEGORY]. [OPTIONAL THIRD SENTENCE: The method was validated on LIST OF TEST SYSTEMS AND CONDITIONS.]

### Part 2: Key Finding with Evidence (1--2 sentences)

The results demonstrate that [STRONGEST QUANTITATIVE FINDING], which represents a [COMPARISON, e.g., "significant improvement over the state-of-the-art METHOD NAME"]. [OPTIONAL: In particular, SPECIFIC EVIDENCE FROM A KEY EXPERIMENT or TABLE.]

### Part 3: Limitation (1 sentence)

A limitation of this work is that [HONEST, SPECIFIC LIMITATION], which may affect applicability to [SPECIFIC SCENARIO where limitation matters].

### Part 4: Future Work (1--2 sentences)

Future work will focus on [SPECIFIC, BOUNDED NEXT STEP], with the aim of [CONCRETE GOAL]. [OPTIONAL: Additionally, BRIEF SECOND DIRECTION if naturally connected.]

---

## Filled Example: Data-Driven OPF Paper

### Part 1: Contribution Restatement

This paper presented a physics-informed neural network (PINN) framework for solving the AC optimal power flow problem in real time under high renewable penetration. The proposed approach integrates Kirchhoff's current and voltage laws as well as generator operational limits directly into the neural network training objective, thereby eliminating the need for a separate feasibility correction stage that plagues conventional data-driven surrogates. The method was extensively validated on the modified IEEE 118-bus, IEEE 300-bus, and a realistic 2383-bus Polish system under both in-distribution and out-of-distribution operating scenarios.

### Part 2: Key Finding with Evidence

The PINN-OPF framework achieves a 98.7% feasibility rate with an average cost deviation of only 0.42% from the exact AC-OPF solution, while reducing per-interval computation from 2.3 seconds to 8 milliseconds. Notably, under 10,000 out-of-distribution Monte Carlo scenarios with renewable penetration deviating up to 40% from training conditions, the proposed method retains a 94.1% feasibility rate compared to 71.3% for a standard deep neural network surrogate (Table IV).

### Part 3: Limitation

A limitation of the current framework is that the soft-constraint penalty formulation does not provide hard feasibility guarantees, meaning that a small fraction of solutions may still violate thermal limits under extreme contingencies not represented in the training data.

### Part 4: Future Work

Future work will incorporate chance-constrained formulations into the PINN loss function to provide probabilistic feasibility guarantees, and will extend the framework to security-constrained OPF (SCOPF) with N-1 contingency enumeration. Additionally, transfer learning strategies will be explored to reduce the data requirements when deploying the framework to a new grid topology.

---

## Compliance Checklist

Before finalizing your conclusion, verify:

### Content Rules
- [ ] **No new claims**: Everything in the conclusion was established in the body of the paper.
- [ ] **No new references**: The conclusion does not introduce citations not present in the main text.
- [ ] **No new data**: No tables, figures, or numerical results appear that are not already discussed.
- [ ] **Specific contributions**: Part 1 names the method and says exactly what it does (not "a novel method was proposed").
- [ ] **Quantitative evidence**: Part 2 cites specific numbers from the results section.
- [ ] **Honest limitation**: Part 3 names a real limitation (not "future work will improve everything").
- [ ] **Bounded future work**: Part 4 names specific next steps (not "future work will explore more applications").

### Style Rules
- [ ] **Present or past tense**: Use "this paper presented" or "this paper presents" (consistent throughout).
- [ ] **No hedging in findings**: State results directly ("achieves 98.7%") not ("seems to achieve").
- [ ] **Paragraph breaks**: 1--2 paragraphs; do not use section headers in the actual paper.
- [ ] **Word count**: Within 300--500 words for a full paper, 150--250 for a short/letter paper.

### Common Mistakes to Avoid
- [ ] Avoid: "In conclusion, ..." or "To summarize, ..." (just state the conclusion directly).
- [ ] Avoid: Repeating the abstract verbatim (the conclusion should be more specific).
- [ ] Avoid: Unbounded future work ("future work will explore many other applications").
- [ ] Avoid: Vague contributions ("a comprehensive framework was developed").

---

*Template version: 2026-06-07 | Part of PES Journal Skills toolkit*
