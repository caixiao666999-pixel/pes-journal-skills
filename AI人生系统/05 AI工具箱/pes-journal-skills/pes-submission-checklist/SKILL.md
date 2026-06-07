---
name: pes-submission-checklist
description: Complete PES submission gate: format compliance, ORCID, AI disclosure, page count, figure check, reference format. Run as absolute final step. Triggers on: submission checklist, final check, pre-submit, ready to submit.
---

# PES Submission Checklist

## Why This Skill Exists

PES journals have strict formatting and submission requirements. A manuscript can be technically excellent but still get bounced for a missing ORCID, wrong reference format, or a figure that is unreadable in grayscale. This is the absolute final gate — run it AFTER all content revision, AFTER desk-reject risk assessment, and RIGHT BEFORE clicking "Submit" on IEEE Author Portal. Every item must pass. No exceptions.

## When to Trigger

- User says: "submission checklist", "final check", "pre-submit", "ready to submit", "准备提交", "最后检查"
- After `pes-desk-reject-defense` returns GO or CAUTION
- After all reviewer comments from `pes-reviewer-pes` are addressed
- As the last action before submitting to IEEE Author Portal
- When user says "帮我检查一下投稿材料"

## Checklist

### FORMAT

- [ ] **Page count <= 10 pages** (normal limit for TPWRS/TSG/TSTE). Overlength up to 14 pages allowed with charges, but 10 or fewer is strongly preferred.
- [ ] **IEEE two-column format** used throughout (IEEEtran class or template).
- [ ] **Abstract**: 150-200 words, single paragraph, no citations, no acronyms without definition.
- [ ] **Keywords**: 5-10 keywords provided, separated by semicolons, after the abstract.
- [ ] **IEEE numbered references** [1], [2], etc. — NOT author-year (Smith et al., 2023).
- [ ] **>= 30 references** cited in the text. Fewer than 25 is a red flag for PES reviewers.
- [ ] **Nomenclature table** provided (if the paper has many symbols). Optional but strongly recommended for PES.
- [ ] **Equations**: numbered consecutively, all symbols defined at first use.
- [ ] **Conclusion section** exists and summarizes key findings, not just repeats the abstract.

### AUTHOR

- [ ] **ORCID for corresponding author** — REQUIRED by all PES journals. No ORCID = submission blocked.
- [ ] **All co-author ORCIDs** — recommended but not mandatory for non-corresponding authors.
- [ ] **CRediT author statement** prepared: specify each author's role (Conceptualization, Methodology, Software, Writing, etc.).
- [ ] **AI disclosure in Acknowledgments** — if any AI tool was used (ChatGPT, Claude, GitHub Copilot, etc.), it MUST be disclosed. Format: "The authors used [tool name] for [purpose]. The authors take full responsibility for the content."
- [ ] **Conflict of interest statement** — required for all PES submissions.
- [ ] **Funding acknowledgment** — grant numbers and funding agencies listed.

### FIGURES

- [ ] **All figures readable in black & white / grayscale** — PES journals print in B&W. If color is essential, use patterns, markers, or hatching to differentiate.
- [ ] **All figures in vector format** (PDF, EPS, or SVG) — raster images (PNG, JPG) only for photographs. No blurry screenshots.
- [ ] **Captions below figures** — IEEE convention: figure captions below, table captions above.
- [ ] **Font sizes adequate** — all text in figures must be readable at column width (~3.5 inches). Minimum 6pt font.
- [ ] **Axis labels present** with units — every axis must have a label with correct units (or "per unit" / "p.u.").
- [ ] **Figure references** — every figure must be referenced in the text, in order (Fig. 1 before Fig. 2 before...).
- [ ] **No more than 10 figures** (soft limit) — exceeding 10 requires strong justification and may trigger page count issues.

### TABLES

- [ ] **Captions above tables** — IEEE convention.
- [ ] **Table content readable** at column width — avoid overfull tables.
- [ ] **Units stated** for all numerical values.
- [ ] **Every table referenced in the text**, in order.

### JOURNAL-SPECIFIC

- [ ] **Review type confirmed**:
  - TPWRS: single-anonymous (authors visible to reviewers)
  - TSG: single-anonymous
  - TSTE: **double-anonymous** (authors hidden from reviewers)
- [ ] **Cover letter prepared** — journal-specific, mapping contributions to scope.
- [ ] **Suggested reviewers** list prepared (5-8 names, with affiliations and emails, no conflicts of interest).
- [ ] **Opposed reviewers** list prepared (if any, with justification).

### TSTE Double-Anonymous Extra Checks

- [ ] **No author names in the manuscript body** — remove from header, acknowledgments (use "Acknowledgment" without names/funding details that could identify), and any self-citations that use "our previous work" or similar phrases.
- [ ] **No self-identifying references** — replace "In our previous work [X]" with "In [X], it was shown that...". Blinded references should use third person.
- [ ] **No identifying metadata** — check PDF properties for author names; remove file metadata before upload.
- [ ] **Acknowledgments anonymized** — remove funding agency names, grant numbers, and institutional details that could identify authors. These can be added after acceptance.
- [ ] **No identifying file names** — rename files to remove author names (e.g., "manuscript.pdf" not "Smith_TPWRS_v3.pdf").

### CONTENT QUALITY

- [ ] **Contributions explicitly stated** in the introduction (numbered list preferred: "The main contributions of this paper are: 1)... 2)... 3)...").
- [ ] **Baselines compared** — at least 2-3 recent, relevant baselines included in comparisons.
- [ ] **Test system cited** — standard IEEE test systems cited with proper reference; custom systems described in full detail.
- [ ] **All variables defined** — every symbol, variable, and parameter defined at first occurrence.
- [ ] **Reproducibility**: solver name, version, platform (CPU, RAM, OS) stated for computational experiments.
- [ ] **Limitations discussed** — at least one paragraph acknowledging limitations of the proposed approach.

## GO / NO-GO Decision

- **ALL items checked = GO**: Proceed to IEEE Author Portal submission.
- **ANY mandatory item unchecked = NO-GO**: Do not submit until resolved.

Mandatory items (failure = automatic return):
1. ORCID for corresponding author
2. Page count within limit
3. IEEE two-column format
4. IEEE numbered references
5. Abstract 150-200 words
6. AI disclosure (if AI tools were used)
7. All figures readable in B&W
8. TSTE: all double-anonymous checks pass

## IEEE Author Portal Submission Steps

1. Go to: https://ieee.atyponrex.com/ (IEEE Author Portal)
2. Select target journal
3. Upload manuscript PDF
4. Enter metadata: title, abstract, keywords, author details, ORCIDs
5. Upload cover letter
6. Enter suggested/opposed reviewers
7. Select article type (Regular Paper / Short Communication / Letter)
8. Confirm AI disclosure
9. Submit
10. Save the manuscript ID — you will need it for all correspondence

## Output Format

```
【PES Submission Checklist Report】

Target Journal: [TPWRS / TSG / TSTE]
Manuscript: [title]
Date: [YYYY-MM-DD]

=== FORMAT ===
Page count: PASS [X pages] / FAIL [X pages, limit Y]
IEEE format: PASS / FAIL
Abstract: PASS [X words] / FAIL [X words, need 150-200]
Keywords: PASS [X keywords] / FAIL
References: PASS [X refs] / FAIL [X refs, need >=30]
Equations: PASS / FAIL
Conclusion: PASS / FAIL

=== AUTHOR ===
ORCID (corresponding): READY / MISSING
CRediT statement: READY / MISSING
AI disclosure: READY / MISSING / NOT APPLICABLE
Conflict of interest: READY / MISSING
Funding acknowledgment: READY / MISSING

=== FIGURES ===
B&W readable: PASS / FAIL
Vector format: PASS / FAIL
Captions (below figures): PASS / FAIL
Font sizes: PASS / FAIL
Axis labels + units: PASS / FAIL
Figure references: PASS / FAIL
Figure count: [X] (limit ~10)

=== TABLES ===
Captions (above tables): PASS / FAIL
Readability: PASS / FAIL
Units: PASS / FAIL
Table references: PASS / FAIL

=== JOURNAL-SPECIFIC ===
Review type: [single/double anonymous] CONFIRMED / UNCLEAR
Cover letter: READY / MISSING
Suggested reviewers: READY [X names] / MISSING
Opposed reviewers: READY / N/A

=== TSTE DOUBLE-ANONYMOUS (if applicable) ===
Author names removed: PASS / FAIL / N/A
Self-identifying refs removed: PASS / FAIL / N/A
Metadata stripped: PASS / FAIL / N/A
Acknowledgments anonymized: PASS / FAIL / N/A
File names anonymized: PASS / FAIL / N/A

=== CONTENT QUALITY ===
Contributions stated: PASS / FAIL
Baselines compared: PASS [X baselines] / FAIL
Test system cited: PASS / FAIL
Variables defined: PASS / FAIL
Reproducibility info: PASS / FAIL
Limitations discussed: PASS / FAIL

=== VERDICT ===
Mandatory items: [X/Y] PASS
Total items: [X/Y] PASS

DECISION: GO / NO-GO

[If NO-GO]: Resolve these items before submitting:
1. ...
2. ...

=== SUBMISSION REMINDER ===
- Submit via IEEE Author Portal: https://ieee.atyponrex.com/
- Save your manuscript ID after submission
- Expected timeline: 1-2 weeks for desk decision, 3-6 months for full review

【Next】→ pes-revision-pes (after receiving reviewer comments)
```

## Anti-patterns

- **Do not** skip this checklist because you are in a hurry — a failed submission wastes more time than a 30-minute check
- **Do not** submit without ORCID — IEEE Author Portal will block the submission
- **Do not** forget AI disclosure — IEEE policy requires it, and hiding AI use risks retraction
- **Do not** submit color-only figures to PES journals — they print in B&W and reviewers will flag unreadable figures
- **Do not** use author-year citation format — PES journals require IEEE numbered format [1], [2]
- **Do not** submit a TSTE paper with author names in the body — double-anonymous review will be violated
- **Do not** skip the cover letter — editors use it to make scope-fit decisions during triage
- **Do not** forget to strip PDF metadata for TSTE submissions — author names in file properties violate double-anonymous review
- **Do not** submit with fewer than 30 references unless the paper is a short communication — PES reviewers expect comprehensive literature coverage
- **Do not** ignore the CRediT author statement — it is now required by IEEE
