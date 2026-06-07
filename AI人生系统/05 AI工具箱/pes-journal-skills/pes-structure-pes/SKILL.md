---
name: pes-structure-pes
description: Use when planning or outlining a PES methodology paper for IEEE TPWRS, TSG, or TSTE. Overrides ARS generic structure patterns with PES-specific section ordering and content requirements. Triggers on: PES paper structure, methodology paper outline, IEEE power paper outline.
---

# PES Methodology Paper Structure (pes-structure-pes)

## Why This Skill Exists

PES methodology papers follow a distinct canonical structure that differs from generic IMRaD. The most important difference: PES papers do NOT have a separate Literature Review section or a Discussion section. Related work integrates into Introduction, and insights embed into Case Study. Using the wrong structure signals unfamiliarity with the venue.

## When to Trigger

- "Help me outline my PES paper"
- "What structure should my TPWRS paper follow?"
- "PES methodology paper template"
- After pes-journal-router confirms the target journal
- Before ARS academic-paper plan mode

## Canonical PES Methodology Paper Structure

```
Abstract (0.2 page, 150-200 words)
I. Introduction (~1.3 pages, ~1100 words)
   - Background and motivation
   - Related work (integrated, 2-3 paragraphs, NOT a separate section)
   - Contributions (numbered list, 3-4 items)
   - Paper organization statement
II. Problem Formulation (~1.5 pages, ~1200-1500 words)
   - System model description
   - Mathematical model (objective function + constraints)
   - Assumptions and simplifications
III. Proposed Method (~2.5 pages, ~1800-2200 words)
   - Method overview and novelty statement
   - Algorithm/mechanism description
   - Computational complexity analysis (if applicable)
IV. Case Study (~3.0 pages, ~1800-2200 words)
   - Test system description
   - Parameter settings and implementation details
   - Baseline comparison methods
   - Numerical results and analysis
   - Sensitivity analysis / scalability test
V. Conclusion (~0.3 pages, 250-350 words)
References (~0.7 pages, 30-50 entries)
```
Total: ~9.5 pages with 0.5 page buffer

## Section-by-Section Content Requirements

### Abstract
- Single paragraph, 150-200 words, self-contained
- Structure: background(1 sentence) > problem(1) > method(2-3) > key result with numbers(1-2) > significance(1)
- No citations, no undefined acronyms, no forward references
- Must include at least one quantified result

### I. Introduction
- **Background** (3-4 sentences): establish the power-system context and why it matters
- **Related work** (2-3 paragraphs, INTEGRATED into Introduction):
  - Organize by approach category, NOT paper-by-paper
  - End each paragraph with how this paper differs
  - Cite seminal works AND recent (last 2 years) papers
- **Contributions** (numbered list, 3-4 items):
  - Each contribution must be specific and falsifiable
  - First contribution: the core methodological advance
  - Avoid "for the first time" unless verifiably true
- **Paper organization**: "The remainder of this paper is organized as follows. Section II..."

### II. Problem Formulation
- **System model**: describe the physical power system (network topology, components, operating conditions)
- **Mathematical model**:
  - Objective function: min/max f(x) — state what x represents
  - Equality constraints: power flow equations, physical laws
  - Inequality constraints: operational limits (voltage, thermal, capacity)
  - Use standard form: min ... s.t. ... where ...
- **Assumptions**: explicitly state and justify each simplification
- Per-unit system: required for TPWRS (transmission), recommended for TSG/TSTE

### III. Proposed Method
- **Method overview**: one paragraph summary of the approach before details
- **Novelty statement**: what makes this different from existing methods and WHY it should work for this problem
- **Algorithm description**: step-by-step, with pseudocode if applicable
- **Convergence/complexity**: required for iterative methods; state time complexity O(...)
- **Key equations**: number all equations; define every variable at first use

### IV. Case Study
- **Test system**: name and cite the standard system (IEEE 14/30/57/118/300-bus for transmission; 33/69/123-bus for distribution)
- **Parameters**: state all parameter values and their sources
- **Baselines**: minimum 2 recent methods from the literature; state why these are fair comparisons
- **Results**:
  - Start with main result table/figure
  - Then ablation/sensitivity analysis
  - Each result should map to a stated contribution
- **Scalability**: test on at least 2-3 different system sizes for TPWRS; demonstrate generalizability

### V. Conclusion
- Restate contributions (NOT section-by-section summary)
- Key finding with the strongest evidence
- One honest limitation
- Specific, bounded future work (not "apply to other domains")
- 250-350 words

## Journal-Specific Structural Variations

### TPWRS
- Standard structure as above
- Problem Formulation MUST demonstrate transmission system physics
- Case Study MUST use transmission-scale test systems (min 30-bus)

### TSG
- Same structure, but may add a subsection on communication/data requirements if relevant
- Case Study typically uses distribution-scale systems (33/69/123-bus)
- If cybersecurity is involved, add a threat model subsection in Problem Formulation

### TSTE
- Same structure, but Introduction should establish the renewable energy context early
- Problem Formulation may include renewable generation model (wind turbine, PV array)
- Case Study MUST include realistic renewable profiles (not just load data)
- Double-anonymous: NO author names, affiliations, or self-identifying references in manuscript

## What NOT to Include

- NO separate "Literature Review" section
- NO "Discussion" section (insights go into Case Study subsections)
- NO "Preliminaries" section unless the background is genuinely non-standard
- NO appendix in the initial submission (save page budget)

## Output Format

```
【PES Structure Template】
【Journal】TPWRS | TSG | TSTE
【Paper Type】Methodology

Section 1: Abstract
  【Budget】0.2 page, 150-200 words
  【Key Elements】background > problem > method > quantified result > significance

Section 2: Introduction
  【Budget】1.3 pages, ~1100 words
  【Key Elements】background > related work (2-3 paragraphs) > contributions (3-4 items) > organization

Section 3: Problem Formulation
  【Budget】1.5 pages, ~1200-1500 words
  【Key Elements】system model > mathematical model (min/s.t./where) > assumptions

Section 4: Proposed Method
  【Budget】2.5 pages, ~1800-2200 words
  【Key Elements】overview > novelty > algorithm > complexity

Section 5: Case Study
  【Budget】3.0 pages, ~1800-2200 words
  【Key Elements】test system > parameters > baselines > results > sensitivity

Section 6: Conclusion
  【Budget】0.3 pages, 250-350 words
  【Key Elements】contributions restated > key finding > limitation > specific future work

References: 30-50 entries, IEEE numbered format
【Total Page Budget】~9.5 pages (0.5 page buffer)
【Next】pes-page-budget for column-inch allocation
```

## Anti-patterns

- **Do not** add a separate "Literature Review" section — PES methodology papers integrate related work into Introduction
- **Do not** add a "Discussion" section — embed insights in Case Study subsections
- **Do not** separate "Preliminaries" from "Problem Formulation" — merge them
- **Do not** put algorithm pseudocode in Case Study — it belongs in Proposed Method
- **Do not** write contributions as vague statements — each must be specific and falsifiable
