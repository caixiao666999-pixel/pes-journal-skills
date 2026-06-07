---
name: pes-desk-reject-defense
description: Pre-submission desk-reject risk assessment for each PES journal. Checks top 5 desk-reject reasons and provides defense scorecard. Use as final quality gate before submission. Triggers on: desk reject, pre-submission, submission risk.
---

# PES Desk-Reject Defense

## Why This Skill Exists

PES journals desk-reject approximately 30-40% of submissions before they reach peer review. The reasons are predictable and preventable. This skill systematically checks your manuscript against the known desk-reject signals for your target journal, giving you a risk scorecard and actionable fixes BEFORE you submit. One avoided desk rejection saves 3-6 months of lost time.

**Critical context**: PES journals enforce a **3-month resubmission wait** after rejection. A **second rejection from the same journal is permanent** — you can never submit that paper there again. Getting it right the first time is not optional; it is existential.

## When to Trigger

- User says: "desk reject", "pre-submission", "submission risk", "提交风险", "desk reject 风险"
- User says: "ready to submit" or "准备投了" — run this as a mandatory gate
- User asks "will my paper get desk rejected?"
- After completing `pes-reviewer-pes` review, before final submission
- As the final quality gate before any PES journal submission

## TPWRS — Top 5 Desk-Reject Signals

### Signal 1: Generic Optimization + Power Case
**Risk**: HIGH
**Detection**: The core method is a standard optimization algorithm (GA, PSO, etc.) applied to a power system problem without domain-specific adaptation.
**Defense**: Show what power-system-specific modifications were made to the algorithm. Prove that domain knowledge (network topology, physical constraints, operational rules) was essential to the method design, not just bolted on as constraints.

### Signal 2: No Transmission Relevance
**Risk**: HIGH
**Detection**: Paper deals purely with distribution-level, component-level, or market-level topics without transmission system connection.
**Defense**: TPWRS = Transmission. Explicitly state how the work impacts transmission planning, operation, or markets. If it does not, target TSG or TSTE instead.

### Signal 3: Insufficient Novelty
**Risk**: MEDIUM
**Detection**: Incremental extension of the authors' own prior work without significant new contribution.
**Defense**: Clearly articulate the delta from prior work in the introduction. Use a contribution table comparing this paper vs. previous publications. Ensure at least one qualitatively new result, not just parameter tuning.

### Signal 4: Poor English Quality
**Risk**: MEDIUM
**Detection**: Grammar errors interfere with comprehension; sentences require re-reading.
**Defense**: Professional English editing before submission. Use tools (Grammarly, Writefull) but also have a native speaker review. The abstract and introduction must be flawless.

### Signal 5: Out of Scope
**Risk**: HIGH
**Detection**: Paper topic does not match the journal's Aims & Scope.
**Defense**: Read the journal scope statement. Quote it in the cover letter and explicitly map your contribution to the scope. If you cannot map it, you are targeting the wrong journal.

## TSG — Top 5 Desk-Reject Signals

### Signal 1: No Smart Grid Component
**Risk**: HIGH
**Detection**: Traditional power system analysis without smart grid technology integration.
**Defense**: Explicitly identify the smart grid technology (AMI, DERMS, V2G, demand response, IoT sensors, etc.) and show how it changes the problem formulation or solution.

### Signal 2: Pure Transmission Work
**Risk**: HIGH
**Detection**: No distribution-level or customer-level component at all.
**Defense**: TSG focuses on smart grid = distribution edge. If the work is purely transmission, target TPWRS instead.

### Signal 3: Hardware-Only Without Grid Intelligence
**Risk**: MEDIUM
**Detection**: Component-level hardware design with no grid-level intelligence, control, or optimization.
**Defense**: Show how the hardware connects to grid-level decision-making. Pure hardware papers belong in IEEE Transactions on Energy Conversion or similar.

### Signal 4: PLC / Power Quality Focus
**Risk**: MEDIUM
**Detection**: Paper primarily about power line communication or harmonic analysis without smart grid context.
**Defense**: Reframe within smart grid: how does this enable/protect/improve smart grid operation? If it cannot be reframed, target a different journal.

### Signal 5: No Distribution Element
**Risk**: HIGH
**Detection**: Work that could be entirely described in a transmission context.
**Defense**: TSG editorial policy requires distribution-level relevance. Add distribution system test cases or explicitly address distribution network challenges.

## TSTE — Top 5 Desk-Reject Signals

### Signal 1: No Renewable Generation Focus
**Risk**: HIGH
**Detection**: Paper addresses power system topics without central renewable energy generation integration.
**Defense**: TSTE = Sustainable Energy. The renewable generation component must be central, not peripheral. Wind, solar, hydro, geothermal, biomass, or hydrogen must be the focus, not just a load scenario.

### Signal 2: Microgrid Without Renewables
**Risk**: HIGH
**Detection**: Microgrid paper with only conventional generation.
**Defense**: Add renewable generation sources to the microgrid model. If the work is fundamentally about conventional microgrids, target TSG instead.

### Signal 3: Feasibility Without Methodology
**Risk**: MEDIUM
**Detection**: Paper shows something is technically possible but provides no generalizable methodology.
**Defense**: TSTE expects methodological contributions, not just feasibility demonstrations. Extract general principles, algorithms, or design guidelines from the feasibility study.

### Signal 4: Stand-Alone System Without Grid Interface
**Risk**: MEDIUM
**Detection**: Paper studies a completely islanded system with no grid connection consideration.
**Defense**: Address grid-connected mode, transition between islanded and grid-connected, or explain why grid interface is irrelevant (with justification). Pure stand-alone studies need strong justification for TSTE.

### Signal 5: No Grid Interface Analysis
**Risk**: MEDIUM
**Detection**: Renewable generation studied in isolation without grid integration challenges.
**Defense**: Add grid integration aspects: power quality, voltage regulation, frequency support, protection coordination, or market participation.

## Risk Scoring

For each signal, assess:

| Level | Meaning | Action |
|-------|---------|--------|
| LOW | Paper clearly passes this check | Document why it passes |
| MEDIUM | Some concern exists | Fix before submission |
| HIGH | Paper likely triggers this signal | Major revision required |

### Overall Recommendation

- **ALL LOW** → GO: Submit with confidence
- **Any MEDIUM, no HIGH** → CAUTION: Fix MEDIUM items, then submit
- **Any HIGH** → NO-GO: Do not submit until HIGH items are resolved

## Additional Pre-Submission Checks

- [ ] Page count within journal limit (TPWRS/TSG/TSTE: 10 pages normal, 14 pages max with overlength charges)
- [ ] IEEE two-column format verified
- [ ] Abstract is 150-200 words, single paragraph
- [ ] At least 30 references cited
- [ ] All figures readable in grayscale
- [ ] Cover letter prepared and journal-specific
- [ ] ORCID for corresponding author ready
- [ ] AI disclosure statement prepared (if applicable)

## Output Format

```
【Desk-Reject Risk Assessment】

Target Journal: [TPWRS / TSG / TSTE]
Manuscript Title: [title]
Date: [YYYY-MM-DD]

=== SIGNAL-BY-SIGNAL ASSESSMENT ===

Signal 1: [name]
Risk: [LOW / MEDIUM / HIGH]
Evidence: [why this risk level]
Defense Action: [what to do, or N/A if LOW]

Signal 2: [name]
...

Signal 5: [name]
Risk: [LOW / MEDIUM / HIGH]
Evidence: [why this risk level]
Defense Action: [what to do, or N/A if LOW]

=== ADDITIONAL CHECKS ===
Page count: PASS / FAIL ([X] pages, limit [Y])
Format: PASS / FAIL
Abstract length: PASS / FAIL ([X] words)
Reference count: PASS / FAIL ([X] references)
Figure quality: PASS / FAIL
Cover letter: READY / NOT READY
ORCID: READY / NOT READY

=== OVERALL VERDICT ===
HIGH signals: [count]
MEDIUM signals: [count]
LOW signals: [count]

Recommendation: GO / CAUTION / NO-GO

[If CAUTION]: Fix these MEDIUM items before submitting:
1. ...
2. ...

[If NO-GO]: Do NOT submit. Address these HIGH signals first:
1. ...
2. ...

=== REMINDER ===
- 3-month resubmission wait after rejection
- Second rejection = PERMANENT BAN from this journal
- Consider alternative journals if fundamental scope mismatch exists

【Next】→ pes-submission-checklist (run complete submission gate)
【Next】→ pes-reviewer-pes (run domain-specific peer review)
```

## Anti-patterns

- **Do not** skip this check because "the paper is good" — even strong papers get desk-rejected for scope mismatch
- **Do not** ignore HIGH signals and submit anyway — the 3-month wait + permanent ban on second rejection makes this reckless
- **Do not** confuse TPWRS scope with TSG or TSTE scope — each has distinct editorial boundaries
- **Do not** assume the editor will give you the benefit of the doubt — PES editors use these exact 5 signals as desk-reject heuristics
- **Do not** submit without a cover letter that explicitly maps your contribution to the journal scope
- **Do not** forget the page count — papers exceeding limits are returned without review
- **Do not** treat MEDIUM signals as acceptable — resolve them before submission or you risk a borderline desk reject
- **Do not** resubmit to the same journal within 3 months of rejection — the system will flag and auto-reject
