# PES Journal Skills Pack

**IEEE TPWRS / TSG / TSTE Methodology Paper Assistant**

> A PES-domain-specific extension layer for [academic-research-skills](https://github.com/anthropics/academic-research-skills) (ARS).

---

## What Is This?

The **PES Journal Skills Pack** is a curated set of 15 Claude Code skills designed specifically for researchers writing methodology papers targeting the three flagship IEEE Power & Energy Society journals:

| Journal | Abbreviation | Focus |
|---------|-------------|-------|
| IEEE Trans. Power Systems | **TPWRS** | Bulk power system planning, operation, control |
| IEEE Trans. Smart Grid | **TSG** | Smart grid technologies, DER, demand response |
| IEEE Trans. Sustainable Energy | **TSTE** | Renewable energy integration, sustainability |

This pack does **not** replace general academic skills. It layers on top of ARS, providing PES-specific domain knowledge, test system guidance, reviewer expectations, and submission compliance checks.

---

## Quick Start

### Installation

Copy the entire `pes-journal-skills/` folder into your skills directory:

```bash
# Option A: Claude Code
cp -r pes-journal-skills/ ~/.claude/skills/

# Option B: Codex CLI
cp -r pes-journal-skills/ ~/.codex/skills/
```

Or add the path to your project's `.claude/settings.json`:

```json
{
  "skills": {
    "additionalPaths": ["/path/to/pes-journal-skills"]
  }
}
```

### First Prompt

```
Use pes-workflow to tell me which skill I should use next for my PES manuscript
```

This triggers the workflow orchestrator, which inspects your manuscript state and recommends the next skill to run.

---

## Skills Overview

| # | Skill Name | Trigger | Purpose |
|---|-----------|---------|---------|
| 1 | `pes-workflow` | "PES workflow" / auto | Orchestrator: recommends next skill based on manuscript stage |
| 2 | `pes-journal-scope` | "Check journal fit" | Evaluates paper scope alignment with TPWRS/TSG/TSTE |
| 3 | `pes-novelty-check` | "Novelty check" | Compares claims against recent PES literature baseline |
| 4 | `pes-test-system` | "Test system design" | Recommends test systems and baseline comparisons per journal norms |
| 5 | `pes-formulation` | "Formulation review" | Audits mathematical formulation rigor and notation consistency |
| 6 | `pes-comparison-fairness` | "Comparison fairness" | Checks benchmark comparisons for fairness and reproducibility |
| 7 | `pes-figure-quality` | "Figure check" | Validates figures against IEEE graphics standards |
| 8 | `pes-table-format` | "Table format" | Formats tables per IEEE PES conventions |
| 9 | `pes-rebuttal` | "Draft rebuttal" | Generates structured rebuttal letters from reviewer comments |
| 10 | `pes-revision-tracker` | "Track revisions" | Maps reviewer comments to manuscript changes |
| 11 | `pes-abstract-polish` | "Polish abstract" | Optimizes abstract for 150-200 word limit and journal style |
| 12 | `pes-literature-gap` | "Literature gap" | Identifies under-cited PES sub-areas and missing references |
| 13 | `pes-double-anonymous` | "Anonymize check" | TSTE-specific: removes self-identifying content |
| 14 | `pes-reproducibility` | "Reproducibility pack" | Generates code/data availability statement and reproducibility checklist |
| 15 | `pes-submission-check` | "Final check" | Runs full 30+ item submission compliance checklist |

---

## How It Interacts with ARS

The PES skills pack follows an **overlay model**:

```
+-------------------------------------------------+
|              Your Manuscript                     |
|                                                 |
|  +-------------------+  +--------------------+  |
|  |   ARS (General)   |  | PES Skills (Domain)|  |
|  |                   |  |                    |  |
|  | - literature rev  |  | - test systems     |  |
|  | - writing quality |  | - journal scope    |  |
|  | - citation check  |  | - PES formatting   |  |
|  | - general audit   |  | - reviewer culture  |  |
|  +-------------------+  +--------------------+  |
|                                                 |
+-------------------------------------------------+
```

- **ARS** handles general academic writing: grammar, structure, citation consistency.
- **PES Skills** add domain-specific intelligence: which test systems are expected, what reviewers in TPWRS vs TSG care about, IEEE graphics compliance, overlength charge calculations.
- **Both** can run in the same session. PES skills reference ARS outputs (e.g., the literature review) but do not depend on them.

### When to Use Which

| Situation | Use ARS | Use PES Skills |
|-----------|---------|---------------|
| General paper structure and flow | Yes | No |
| Choosing between TPWRS and TSG | No | Yes |
| Test system selection and justification | No | Yes |
| Literature review completeness | Yes (general) | Yes (PES gaps) |
| Figure DPI and font size checks | No | Yes |
| Rebuttal letter structure | Yes (general) | Yes (PES reviewer culture) |
| Submission formatting compliance | No | Yes |

---

## Default Workflow Diagram

```
Idea / Draft
    |
    v
[1] pes-journal-scope -----> Wrong journal? Reroute.
    |
    v
[2] pes-literature-gap -----> Identify missing refs
    |
    v
[3] pes-novelty-check ------> Weak novelty? Strengthen or pivot.
    |
    v
[4] pes-test-system -------> Select and justify systems
    |
    v
[5] pes-formulation -------> Audit math rigor
    |
    v
[6] pes-comparison-fairness > Fair benchmarks?
    |
    v
[7] pes-figure-quality -----> IEEE graphics check
    |
    v
[8] pes-table-format ------> IEEE table check
    |
    v
[9] pes-abstract-polish ---> Optimize 150-200 words
    |
    v
[10] pes-reproducibility ---> Code/data statement
    |
    v
[11] pes-submission-check --> Full 30+ item checklist
    |
    v
    SUBMIT
    |
    v  (reviews arrive)
[12] pes-rebuttal ----------> Structured response
    |
    v
[13] pes-revision-tracker --> Map changes to comments
    |
    v
[14] pes-double-anonymous -- > (TSTE only) Anonymize
    |
    v
    RESUBMIT
```

Use `pes-workflow` at any point to get a recommendation for which skill to run next.

---

## Reference Files

| File | Description |
|------|------------|
| `references/journal_profiles.md` | Detailed profiles for TPWRS, TSG, TSTE |
| `references/test_system_catalog.md` | Test systems, data sources, baselines |
| `references/submission_checklist_full.md` | 30+ item submission compliance checklist |

---

## Directory Structure

```
pes-journal-skills/
  README.md
  references/
    journal_profiles.md
    test_system_catalog.md
    submission_checklist_full.md
```

---

## License

MIT License. See [LICENSE](LICENSE) for details.

---

*Last updated: 2026-06-07*
