# PES Handoff Schemas

Data contracts for PES-specific artifacts passed between PES skills and ARS.

## Schema P1: Journal Decision

**From**: pes-journal-router
**To**: pes-workflow → all downstream PES skills → ARS intake

```
Required Fields:
  target_journal: enum (TPWRS | TSG | TSTE)
  confidence: float (0.0-1.0)
  alternate_journal: enum (TPWRS | TSG | TSTE | NONE)
  system_level: enum (transmission | distribution | generation_interface)
  review_model: enum (single_anonymous | double_anonymous)
  fit_rationale: string (2-3 sentences)
  scope_warnings: list[string]
```

## Schema P2: Page Budget

**From**: pes-page-budget
**To**: pes-workflow → ARS academic-paper

```
Required Fields:
  total_pages: float
  buffer_pages: float
  section_allocations: list[{section: string, pages: float, words: int, figures: int, tables: int}]
  emergency_cut_order: list[string]
  total_figures: int
  total_tables: int
```

## Schema P3: Substance Score

**From**: pes-substance-check
**To**: pes-workflow → pes-desk-reject-defense

```
Required Fields:
  substance_score: integer (0-100)
  generic_optimization_risk: enum (LOW | MEDIUM | HIGH)
  ps_physics_exploited: boolean
  ps_specific_constraints: boolean
  ps_insights_in_results: boolean
  improvement_items: list[{priority: enum(HIGH|MEDIUM|LOW), description: string}]
```

## Schema P4: PES Review Config

**From**: pes-reviewer-pes
**To**: ARS academic-paper-reviewer

```
Required Fields:
  target_journal: enum (TPWRS | TSG | TSTE)
  reviewer_personas: list[{id: string, expertise: string, focus_areas: list[string]}]
  pes_dimensions: list[{name: string, weight: float}]
  double_anonymous: boolean
  pes_specific_concerns: list[string]
```

## Schema P5: Desk-Reject Assessment

**From**: pes-desk-reject-defense
**To**: pes-workflow → pes-submission-checklist

```
Required Fields:
  overall_risk: enum (LOW | MEDIUM | HIGH)
  recommendation: enum (GO | GO_WITH_FIXES | CAUTION | NO_GO)
  signal_scores: list[{signal: string, risk: enum, evidence: string, mitigation: string}]
  required_fixes: list[string]
  optional_improvements: list[string]
```

## Schema P6: Submission Readiness

**From**: pes-submission-checklist
**To**: pes-workflow (final gate)

```
Required Fields:
  decision: enum (GO | NO_GO)
  total_items: int
  passed: int
  failed: int
  failed_items: list[{category: string, item: string, fix: string}]
```

## ARS Integration Contract

When passing PES data to ARS, wrap in the following format:

```markdown
<!-- PES_OVERLAY_START -->
- target_journal: [from P1]
- review_model: [from P1]
- page_budget: [from P2]
- substance_score: [from P3]
<!-- PES_OVERLAY_END -->
```

This block should be placed at the top of the paper outline or ARS configuration file so that ARS agents can read PES constraints without running PES skills themselves.
