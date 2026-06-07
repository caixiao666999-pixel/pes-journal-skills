---
name: pes-revision-pes
description: PES-aware revision coach handling journal-specific revision rules: 3-month resubmission wait, second-rejection permanence, reviewer response formatting. Use when revising after PES journal review. Triggers on: PES revision, resubmission, reviewer response.
---

# PES Revision Coach

## Why This Skill Exists

Revision is where papers are won or lost at PES journals. Unlike some publishers where "Major Revision" is a soft acceptance, PES journals treat it seriously — many revised papers are still rejected. PES has unique rules: a 3-month resubmission wait after rejection, and a second rejection from the same journal means a **permanent ban** on that manuscript. This skill guides you through the revision process with PES-specific rules, response formatting, and strategic decisions about whether to resubmit or redirect.

## When to Trigger

- User says: "PES revision", "resubmission", "reviewer response", "修改意见回复", "revision", "revise and resubmit"
- User receives reviewer comments from any PES journal
- User asks how to respond to specific reviewer critiques
- User asks whether to resubmit to the same journal or try a different one
- User says: "got major revision from TPWRS/TSG/TSTE"

## PES Timeline Rules

### Rule 1: 3-Month Resubmission Wait After Rejection

- If your paper is **rejected**, you CANNOT resubmit it to the **same journal** for **3 months** from the decision date.
- This applies even if you make major revisions.
- You CAN submit to a **different PES journal** immediately.
- The 3-month clock starts from the editor's decision email date, not the submission date.

### Rule 2: Second Rejection = Permanent Ban

- If a paper is rejected from a PES journal, revised, resubmitted to the **same journal**, and rejected again, it can **never be submitted to that journal again**.
- This is a hard system-level rule, not editorial discretion.
- Implication: your revised version must be substantially better, not just marginally improved.

### Rule 3: Revision Deadline

- PES journals typically give **3 months** to submit a revised manuscript after a "Revise and Resubmit" decision.
- Extensions are possible but must be requested before the deadline.
- Missing the deadline without extension = treated as withdrawal.

## Understanding PES Decision Categories

| Decision | Meaning | What to do |
|----------|---------|------------|
| Accept | Paper is accepted as-is or with minor edits | Celebrate. Make minor edits promptly. |
| Minor Revision | Paper is likely to be accepted after small changes | Address all points carefully. High success rate. |
| Major Revision | Paper needs significant changes. **NOT provisionally accepted.** | Take it seriously. Many major revisions are still rejected. Address every point thoroughly. |
| Reject | Paper is not suitable for this journal | Analyze feedback. Decide: resubmit later (same journal) or redirect (different journal). |

**Critical**: A "Major Revision" at PES is NOT a soft acceptance. The paper will be sent back to the original reviewers, and they can still recommend rejection. Treat it with the same seriousness as a new submission.

## Response to Reviewers Format

### Structure (Point-by-Point)

For each reviewer comment, use this format:

```
---
**Comment [R1.C1]** (Page X, Line Y):
"[Exact quote of the reviewer's comment]"

**Author Response**:
[Your response. Be specific, respectful, and thorough.]

**Location of Change**:
Section X.X, Page Y, Lines Z1-Z2. [Or: "No change needed because..."]
---
```

### Tone Guidelines

- **Respectful always** — even when the reviewer is wrong, be polite and educational, not confrontational.
- **Specific** — cite exact page and line numbers where changes were made.
- **Transparent** — if you disagree with a reviewer, explain why with evidence (citations, additional analysis), not just assertions.
- **Complete** — address EVERY comment, even minor ones. Skipping comments signals disrespect.
- **Concise where possible** — do not write a 2-page response to a 1-line comment. Match response length to comment importance.

### Handling Different Comment Types

**Agree and fix** (most common):
> We agree with the reviewer. We have [specific change]. Please see Section X.X, Page Y.

**Agree partially** (compromise):
> We agree that [aspect] could be improved. We have [specific change]. However, we maintain [original approach] because [evidence]. We have added clarification in Section X.X.

**Disagree with evidence** (use sparingly):
> We appreciate the reviewer's perspective. However, we respectfully note that [counter-evidence from literature or new analysis]. We have added a discussion of this point in Section X.X to clarify our reasoning.

**Request for additional work**:
> As suggested, we have conducted [additional analysis/experiment]. The results are presented in Section X.X, Figure Y. [Brief summary of findings and how they support/modify conclusions].

## Page Budget Management

PES journals enforce strict page limits. Revision often requires adding content (new analysis, additional explanations, extra figures), which threatens the page budget.

### Strategies to Stay Under 10 Pages

1. **Move detailed proofs to appendix** — PES journals allow supplementary material.
2. **Condense literature review** — if reviewers did not ask about it, tighten the text.
3. **Merge related figures** — combine two small figures into one panel figure.
4. **Use table instead of text** — a well-designed table can replace a paragraph of results description.
5. **Shorten the introduction** — reviewers rarely ask for more introduction text.
6. **Remove redundancy** — re-read the paper for repeated statements and eliminate them.
7. **Optimize equations** — remove intermediate steps, keep only essential derivations inline.

### Page Budget Tracking

After making all revision changes, verify:
- [ ] Total page count <= 10 pages (or <= 14 with overlength charges accepted)
- [ ] New content added does not push critical figures to inconvenient page locations
- [ ] References did not grow excessively (each reference line costs space)

## TSTE Double-Anonymous Revision

When revising for **TSTE**, additional rules apply:

- **Response letter must not reveal author identity** — use third person throughout.
  - WRONG: "In our previous work [1], we showed..."
  - RIGHT: "In [1], it was shown that..."
- **New citations added during revision must also be anonymized** if they are self-citations.
- **Acknowledgments remain anonymized** — do not add identifying funding information until after acceptance.
- **New figures/data added during revision** must not contain identifying information (institution logos, lab names, etc.).

## Rejection Recovery: Decision Tree

```
Paper rejected from [Journal X]
│
├─ Was the rejection primarily SCOPE-related?
│   ├─ YES → Resubmit to a better-scoped journal (different PES journal or other publisher)
│   │         Do NOT wait 3 months for same journal — scope mismatch will not change.
│   └─ NO → Continue below
│
├─ Were reviewer concerns addressable?
│   ├─ YES, with reasonable effort (1-2 months)
│   │   ├─ Do you believe this journal is the best fit?
│   │   │   ├─ YES → Wait 3 months. Address ALL concerns. Resubmit to same journal.
│   │   │   │        WARNING: Second rejection = permanent ban. Be confident in revision.
│   │   │   └─ NO → Submit to a different journal immediately (no wait required).
│   │   └─ Already rejected once from this journal?
│   │       ├─ YES → CANNOT resubmit. Choose different journal.
│   │       └─ NO → See above
│   └─ NO, fundamental concerns (flawed methodology, insufficient data)
│       └─ Do substantial new research first, then decide on journal.
│           This is not a revision — it is a new paper.
│
├─ Was the rejection UNFAIR?
│   ├─ You can appeal, but PES appeal success rate is < 5%.
│   │   Only appeal if there is clear evidence of reviewer error or bias.
│   └─ Better use of time: revise and submit elsewhere.
│
└─ Time-sensitive? (thesis deadline, promotion clock)
    ├─ YES → Submit to a different journal with faster turnaround.
    └─ NO → Take time for thorough revision, then resubmit strategically.
```

## Revision Priority Framework

Address reviewer comments in this order:

1. **CRITICAL** — concerns that, if not addressed, will lead to rejection regardless of other improvements:
   - Fundamental methodology errors
   - Incorrect formulation
   - Missing key baselines
   - Invalid assumptions affecting main conclusions

2. **MAJOR** — important concerns that significantly improve the paper:
   - Additional experiments or test cases requested
   - Missing sensitivity analysis
   - Unclear explanations of core contributions
   - Insufficient literature review gaps

3. **MINOR** — improvements that polish but do not change conclusions:
   - Writing clarity, grammar, typo fixes
   - Figure formatting improvements
   - Additional citations suggested
   - Minor notation changes

**Rule**: Never skip a comment. Even MINOR comments must receive a response. "Addressed" or "Fixed as suggested" is acceptable for trivial points.

## Output Format

```
【PES Revision Report】

Target Journal: [TPWRS / TSG / TSTE]
Decision Received: [Accept / Minor Revision / Major Revision / Reject]
Revision Deadline: [YYYY-MM-DD]
Days Remaining: [X]

=== DECISION ANALYSIS ===
Verdict: [Clear path to acceptance / Significant work needed / Consider redirecting]
Key Risk: [what could still cause rejection]

=== COMMENT PRIORITIZATION ===
CRITICAL comments: [count]
MAJOR comments: [count]
MINOR comments: [count]

=== REVIEWER-BY-REVIEWER PLAN ===

--- Reviewer 1 ---
[C1] CRITICAL: [summary]
  Action: [planned response]
  Status: PENDING / IN PROGRESS / DONE

[C2] MAJOR: [summary]
  Action: [planned response]
  Status: PENDING / IN PROGRESS / DONE

...

--- Reviewer 2 ---
...

=== PAGE BUDGET ===
Current pages: [X]
Target pages: [Y]
New content needed: ~[Z] pages
Strategy to fit: [condense LR / merge figures / move to appendix / ...]

=== TSTE DOUBLE-ANONYMOUS CHECK (if applicable) ===
Response letter anonymized: PASS / FAIL / N/A
New self-citations anonymized: PASS / FAIL / N/A
Acknowledgments still anonymized: PASS / FAIL / N/A

=== RESPONSE LETTER DRAFT ===
[Generate point-by-point response following the format above]

=== RESUBMISSION CHECKLIST ===
- [ ] All reviewer comments addressed (point-by-point)
- [ ] Response letter formatted correctly
- [ ] Page count within limit
- [ ] New figures pass B&W readability check
- [ ] All changes highlighted or tracked
- [ ] Cover letter updated (mention revision, thank editor)
- [ ] TSTE: all anonymous checks pass
- [ ] Revision deadline not exceeded

=== STRATEGIC RECOMMENDATION ===
[If Major Revision]: This is NOT a soft acceptance. [X] critical items must be fully addressed. Estimated revision effort: [low/medium/high].
[If Reject]: [Recommendation on same journal vs. different journal with reasoning]

【Next】→ pes-submission-checklist (run final check before resubmitting)
【Next】→ pes-desk-reject-defense (re-assess desk-reject risk for revised manuscript)
```

## Anti-patterns

- **Do not** treat a PES "Major Revision" as a provisional acceptance — many major revisions are still rejected
- **Do not** skip any reviewer comment, even if it seems trivial — unanswered comments are the #1 cause of second-round rejection
- **Do not** resubmit to the same PES journal within 3 months of rejection — the system will flag it
- **Do not** resubmit to the same journal after a second rejection — it is permanently banned
- **Do not** be confrontational with reviewers — respectful disagreement with evidence is fine; hostility guarantees rejection
- **Do not** add significant new content without managing the page budget — exceeding page limits is grounds for return
- **Do not** forget to anonymize the response letter for TSTE revisions — revealing author identity during revision violates double-anonymous protocol
- **Do not** ignore the editor's decision letter in favor of individual reviewer comments — the editor's summary tells you what they actually care about
- **Do not** submit a revision without a cover letter thanking the editor and summarizing key changes
- **Do not** assume the same reviewers will be lenient the second time — they are often stricter on revised manuscripts
- **Do not** appeal a rejection unless you have clear evidence of reviewer error — the success rate is below 5% and it delays redirecting the paper
