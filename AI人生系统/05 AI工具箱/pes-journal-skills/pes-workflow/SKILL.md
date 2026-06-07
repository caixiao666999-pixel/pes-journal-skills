---
name: pes-workflow
description: PES journal writing orchestrator that dispatches 14 PES sub-skills and coordinates with academic-research-skills (ARS). Use when writing methodology papers targeting IEEE TPWRS, TSG, or TSTE. Triggers on: PES paper, power systems paper, TPWRS, TSG, TSTE, IEEE PES submission.
---

# PES Workflow Router

## Overview

This is the **router**. It does not replace any specialized skill. It tells you **which `pes-*` skill to use** at the current stage of your PES journal paper.

**Academic Research Skills (ARS)** handles the generic academic pipeline (deep research, paper drafting, review). **PES skills** layer on domain-specific constraints (page limits, test systems, notation, reviewer expectations).

The router answers one question: *"I am at stage X of my PES paper. Which skill should I invoke right now?"*

---

## 2. ARS State Detection Protocol

Before routing, detect whether ARS is already running:

### Check for ARS Artifacts

| Artifact Present | ARS Stage | Meaning |
|-----------------|-----------|---------|
| RQ Brief exists | Stage 1 done | Research questions are defined |
| Paper Draft exists | Stage 2 done | First draft is written |
| Review Reports exist | Stage 3 done | Peer review simulation complete |

### If ARS Is Not Running

Recommend starting with ARS `deep-research` first:

> "PES skills work best alongside ARS. Recommend starting with `/deep-research` to ground your paper in the literature before applying PES-specific overlays."

PES skills are overlays that run **before** or **alongside** ARS stages, not replacements.

---

## 3. Routing Table

Map your current situation to the correct skill:

| You Are Saying... | Invoke This Skill | What It Does |
|-------------------|-------------------|-------------|
| "Not sure which PES journal fits my topic" | `pes-journal-router` | Matches topic to TPWRS / TSG / TSTE based on scope and audience |
| "Need PES paper structure" | `pes-structure-pes` | Section-by-section template with PES conventions |
| "How to fit everything in 10 pages" | `pes-page-budget` | Page allocation strategy and section-level budget |
| "Writing Problem Formulation" | `pes-math-notation` | Notation standards, symbol conventions, equation formatting |
| "Designing Case Study section" | `pes-test-system` | Test system selection, benchmark choice, result presentation |
| "Writing the abstract" | `pes-abstract-pes` | PES abstract conventions, word-count strategy |
| "Writing the conclusion" | `pes-conclusion-pes` | PES conclusion structure, contributions recap, future work |
| "Creating figures and tables" | `pes-figure-standard` | PES figure quality standards, axis labels, color conventions |
| "Check if paper has enough depth" | `pes-substance-check` | Verifies power system methodology substance requirements |
| "What's my desk reject risk?" | `pes-desk-reject-defense` | Pre-submission desk reject risk assessment and mitigation |
| "Need PES-specific review" | `pes-reviewer-pes` | Simulates PES reviewer perspective, domain-specific critiques |
| "Final pre-submission check" | `pes-submission-checklist` | Comprehensive submission readiness checklist |
| "Revising after reviewer comments" | `pes-revision-pes` | Revision strategy, point-by-point response templates |
| "Extending my conference paper" | `pes-conference-extension` | 60% new content quantification and expansion strategy |

---

## 4. Default Order (Full Pipeline)

For a paper starting from scratch, invoke skills in this sequence:

```
Phase 0: Planning
  pes-journal-router          → Pick the right journal
  pes-structure-pes           → Get the section skeleton
  pes-test-system             → Choose test systems early
  pes-page-budget             → Allocate pages before writing

Phase 1: Research (hand off to ARS)
  ARS deep-research           → Literature review, gap analysis
  (PES overlays run here: pes-test-system refines benchmarks)

Phase 2: Drafting (hand off to ARS with PES overlays)
  ARS academic-paper          → Generate draft
  pes-math-notation           → Clean up formulation section
  pes-test-system             → Write case study section
  pes-abstract-pes            → Write abstract
  pes-conclusion-pes          → Write conclusion
  pes-figure-standard         → Design figures and tables

Phase 3: Quality Control
  pes-substance-check         → Verify technical depth
  pes-desk-reject-defense     → Check for red flags

Phase 4: Review (alongside ARS reviewer)
  pes-reviewer-pes            → PES-domain review simulation

Phase 5: Revision (if needed)
  pes-revision-pes            → Address reviewer comments

Phase 6: Submission (final gate)
  pes-submission-checklist    → Comprehensive pre-flight check
```

---

## 5. ARS Integration Points

PES skills overlay ARS at specific stages. Do not duplicate ARS functionality:

| ARS Stage | ARS Skill | PES Overlay (run BEFORE or ALONGSIDE) | What PES Adds |
|-----------|-----------|---------------------------------------|---------------|
| Research | `deep-research` | `pes-journal-router` | Narrows search to target journal scope |
| Structure | `academic-paper` | `pes-structure-pes`, `pes-page-budget` | Enforces PES section conventions and page limits |
| Drafting — Formulation | `academic-paper` | `pes-math-notation` | PES notation standards, symbol tables |
| Drafting — Case Study | `academic-paper` | `pes-test-system` | Test system selection, benchmark tables |
| Drafting — Abstract | `academic-paper` | `pes-abstract-pes` | PES abstract conventions (150-250 words) |
| Drafting — Conclusion | `academic-paper` | `pes-conclusion-pes` | PES conclusion structure |
| Drafting — Figures | `academic-paper` | `pes-figure-standard` | PES figure quality standards |
| Review | `reviewer` | `pes-reviewer-pes` | Domain-specific reviewer persona |
| Revision | `revision` | `pes-revision-pes` | PES-specific response strategies |
| Submission | — | `pes-submission-checklist` | PES submission requirements |

### Integration Principle

> ARS provides the **skeleton and muscle**. PES skills provide the **domain-specific skin** — the conventions, expectations, and constraints that make a paper feel like it belongs in a PES transaction.

---

## 6. Decision Shortcuts

Rapid heuristics for common questions:

### "I have a deadline in 2 days. What's the minimum I should check?"

```
pes-submission-checklist → pes-desk-reject-defense → pes-abstract-pes
```

### "My paper got desk-rejected. What now?"

```
pes-desk-reject-defense → identify the issue →
  if scope mismatch → pes-journal-router
  if insufficient depth → pes-substance-check
  if formatting → pes-structure-pes + pes-page-budget
```

### "I'm stuck on the formulation section."

```
pes-math-notation → ensures clean notation →
  if model too simple → pes-substance-check (for depth guidance)
  if model too complex → pes-page-budget (for space allocation)
```

### "Reviewer says my test system is inadequate."

```
pes-test-system → select appropriate system →
  pes-substance-check → verify depth →
  update pes-page-budget
```

### "I'm not sure if my paper is TPWRS or TSG."

```
pes-journal-router → provides definitive answer
```

### "I have a conference paper and want to extend it."

```
pes-conference-extension → quantify gap →
  if < 60% → expansion strategy →
  then proceed with normal pipeline from Phase 2
```

---

## 7. Anti-Patterns

| Anti-Pattern | Why It Fails | What to Do Instead |
|-------------|-------------|-------------------|
| Skip `pes-substance-check` | Paper may lack power system depth; reviewers will notice | Always run substance check before submission |
| Run all 14 skills at once | Information overload; contradictory suggestions | Follow the phased pipeline; invoke 1-3 skills per phase |
| Duplicate ARS functionality with PES skills | Wastes time; creates inconsistencies | Use PES skills as overlays, not replacements |
| Use `pes-workflow` to do the actual writing | This is a router, not a writer | Route to the specific skill, then to ARS for execution |
| Ignore `pes-page-budget` until the end | Paper will be too long or sections will be unbalanced | Budget pages before writing; adjust as you go |
| Apply TPWRS conventions to a TSTE paper | Each journal has distinct expectations | Run `pes-journal-router` first to confirm target |
| Skip `pes-desk-reject-defense` | 30%+ of PES submissions are desk-rejected | Always run this check; it takes 5 minutes and saves months |
| Treat `pes-reviewer-pes` as a replacement for real peer review | AI review cannot replace human reviewers | Use it to catch obvious issues before submission, not as a substitute |

---

## 8. Skill Dependency Map

```
pes-journal-router ─────────────────────────────────────────────┐
    │                                                           │
    v                                                           │
pes-structure-pes ──> pes-page-budget ──> pes-test-system       │
    │                                       │                   │
    v                                       v                   │
  [ARS deep-research]              [ARS academic-paper]         │
    │                                       │                   │
    ├───────────────────────────────────────┤                   │
    │                                       │                   │
    v                                       v                   │
pes-math-notation ──> pes-abstract-pes ──> pes-conclusion-pes   │
    │                                       │                   │
    v                                       v                   │
pes-figure-standard ──────────────> pes-substance-check         │
                                        │                       │
                                        v                       │
                                pes-desk-reject-defense         │
                                        │                       │
                                        v                       │
                                pes-reviewer-pes                │
                                        │                       │
                                 ┌──────┴──────┐                │
                                 v             v                │
                          pes-revision-pes  (submit)            │
                                 │                              │
                                 v                              │
                          pes-submission-checklist <────────────┘

pes-conference-extension ──> (injects into Phase 2 or later)
```

---

## 9. Quick Reference: Which Skills for Which Phase?

| Phase | Mandatory Skills | Optional Skills |
|-------|-----------------|-----------------|
| 0. Planning | `pes-journal-router`, `pes-structure-pes`, `pes-page-budget` | `pes-test-system` |
| 1. Research | (ARS `deep-research`) | `pes-test-system` |
| 2. Drafting | `pes-math-notation`, `pes-test-system` | `pes-abstract-pes`, `pes-conclusion-pes`, `pes-figure-standard` |
| 3. QC | `pes-substance-check`, `pes-desk-reject-defense` | — |
| 4. Review | `pes-reviewer-pes` | (ARS `reviewer`) |
| 5. Revision | `pes-revision-pes` | — |
| 6. Submit | `pes-submission-checklist` | — |
| Conference extension | `pes-conference-extension` | (injects at any phase) |
