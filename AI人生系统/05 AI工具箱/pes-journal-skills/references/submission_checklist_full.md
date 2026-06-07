# Submission Checklist — IEEE PES Journals

> Comprehensive 30+ item submission compliance checklist for TPWRS, TSG, and TSTE.

*Last verified: 2026-06-07*

---

## How to Use This Checklist

Each item follows this format:

```
[ ] ## Item Title
    Requirement: What is required
    Pass Criteria: How to verify compliance
    Fix: What to do if it fails
```

Work through each section systematically before submitting. A single "FAIL" in any critical item (marked with [CRITICAL]) is grounds for desk rejection.

---

## 1. Format Compliance

### [CRITICAL] 1.1 Page Count

- **[ ]** Page count within 10-page limit (including references, figures, tables)
  - **Requirement**: Maximum 10 pages in IEEE two-column format at initial submission. Final publication allows 12 pages.
  - **Pass Criteria**: Open the compiled PDF and check page count. Every page counts, including the reference list and appendix.
  - **Fix**: Move detailed proofs to an appendix or supplementary material. Compress figures. Reduce redundant text. Use `\vspace{-Xmm}` to tighten spacing (within reason).

### [CRITICAL] 1.2 IEEE Template

- **[ ]** Manuscript uses official IEEE conference/journal template
  - **Requirement**: Use the IEEEtran.cls template (version 1.8b or later). Do not use modified or custom templates.
  - **Pass Criteria**: The LaTeX source includes `\documentclass[journal]{IEEEtran}` or equivalent. The PDF matches IEEE two-column layout exactly.
  - **Fix**: Download the latest template from https://www.ieee.org/conferences/publishing/templates.html. Transfer content to the clean template.

### 1.3 Font Compliance

- **[ ]** All text uses Times New Roman (or Computer Modern) at correct sizes
  - **Requirement**: Body text at 10pt, figure captions at 8-9pt, table text at 8-10pt. Use standard IEEE font conventions.
  - **Pass Criteria**: No non-standard fonts. If using LaTeX with IEEEtran, this is automatic. If using Word, verify font settings.
  - **Fix**: Replace any non-standard fonts. Ensure figure text is not too small when printed at column width.

### 1.4 Margins and Column Layout

- **[ ]** Correct margins and two-column layout throughout
  - **Requirement**: Two-column format with 0.75-inch margins on all sides. No full-width text except the title block and abstract.
  - **Pass Criteria**: Visual inspection of PDF. No text overflowing margins. No single-column sections in the body.
  - **Fix**: Check for `\onecolumn` commands in the body. Ensure all equations fit within column width.

### 1.5 Section Numbering

- **[ ]** Standard IEEE section numbering (I, II, A, B, 1), 2))
  - **Requirement**: Use Roman numerals for top-level sections, capital letters for subsections, Arabic numerals for sub-subsections. Example: "III. METHODOLOGY", "A. Problem Formulation", "1) Objective Function".
  - **Pass Criteria**: Verify against IEEE PES published papers. No decimal numbering (e.g., "3.1.2").
  - **Fix**: Update section numbering to IEEE convention.

### 1.6 Reference Style

- **[ ]** IEEE reference style (numbered, bracketed)
  - **Requirement**: Citations use numbered brackets [1], [2], etc. Reference list is numbered in order of appearance. Format: Author(s), "Title," *Journal Name*, vol. X, no. Y, pp. Z1-Z2, Month Year.
  - **Pass Criteria**: Compare against IEEE reference style guide. No author-date citations (e.g., "Smith et al., 2024" is wrong; use "[1]").
  - **Fix**: Convert all citations to numbered IEEE style. Use BibTeX with IEEEtran.bst for automatic formatting.

### 1.7 Abstract Length

- **[ ]** Abstract is 150-200 words
  - **Requirement**: The abstract must be between 150 and 200 words. ScholarOne enforces this at submission.
  - **Pass Criteria**: Count words in the abstract. Must be strictly within range.
  - **Fix**: Trim verbose sentences or expand overly terse abstracts. Every word should contribute information.

### 1.8 Keywords

- **[ ]** 3-8 keywords provided in IEEE standard format
  - **Requirement**: Include an "Index Terms" section after the abstract with 3-8 keywords from the IEEE standard keyword list where possible.
  - **Pass Criteria**: Keywords are present, formatted as "Index Terms--keyword1, keyword2, keyword3."
  - **Fix**: Add or trim keywords. Prefer IEEE standard terminology. Avoid overly generic terms.

### 1.9 Equation Numbering

- **[ ]** All equations are numbered consecutively
  - **Requirement**: Equations numbered (1), (2), (3), etc. throughout the paper. Only equation arrays that are referenced as a group may share a number.
  - **Pass Criteria**: Every displayed equation has a number. No gaps in numbering.
  - **Fix**: Add numbers to all equations or remove unnecessary display equations.

### 1.10 Page Numbers and Headers

- **[ ]** No page numbers or running headers in the submitted manuscript
  - **Requirement**: The submitted PDF should not include page numbers or running headers. These are added during production.
  - **Pass Criteria**: Check PDF headers and footers — should be blank.
  - **Fix**: Remove `\markboth`, `\pagestyle`, or `\thispagestyle` commands that add headers.

---

## 2. Author Requirements

### [CRITICAL] 2.1 Complete Author Information

- **[ ]** All authors listed with full names, affiliations, and email addresses
  - **Requirement**: Provide complete affiliation (department, institution, city, country) and email for each author.
  - **Pass Criteria**: No missing affiliations. Use superscript numbers for multiple affiliations. ORCID IDs are recommended.
  - **Fix**: Collect missing information from all co-authors before submission.

### 2.2 Corresponding Author

- **[ ]** Exactly one corresponding author designated with contact email
  - **Requirement**: One author must be designated as the corresponding author with a reliable email address.
  - **Pass Criteria**: The corresponding author is clearly marked (footnote or email). The email address is institutional (preferred) or stable personal email.
  - **Fix**: Designate the corresponding author. Avoid using graduate student emails that may expire.

### 2.3 Author Order Agreement

- **[ ]** Author order is agreed upon by all co-authors
  - **Requirement**: All co-authors have agreed to the author list and order before submission.
  - **Pass Criteria**: Written confirmation (email) from all co-authors acknowledging the manuscript and author order.
  - **Fix**: Send the final manuscript to all co-authors for review and explicit approval of the author list.

### 2.4 No Ghost or Gift Authorship

- **[ ]** All listed authors made substantial contributions; no contributors are omitted
  - **Requirement**: IEEE follows ICMJE authorship criteria. Each author must have contributed to: (1) conception/design, OR data collection/analysis, AND (2) drafting/revising the manuscript, AND (3) final approval.
  - **Pass Criteria**: Each author can describe their specific contribution. No one is included solely for providing data or lab access without intellectual contribution.
  - **Fix**: Add missing contributors as authors. Remove individuals who do not meet authorship criteria (acknowledge them instead).

### 2.5 ORCID IDs

- **[ ]** ORCID IDs provided for all authors (recommended, increasingly required)
  - **Requirement**: IEEE strongly recommends ORCID IDs for all authors. Some IEEE journals are moving toward requiring ORCID for the corresponding author.
  - **Pass Criteria**: ORCID IDs are included in the manuscript header or ScholarOne submission form.
  - **Fix**: Register for free at https://orcid.org/ and add the ID to the manuscript.

---

## 3. Figure Compliance

### [CRITICAL] 3.1 Resolution and Format

- **[ ]** All figures at minimum 300 DPI; vector graphics preferred for diagrams
  - **Requirement**: Raster images at 300 DPI minimum at column width (3.5 inches) or full width (7.16 inches). Line art at 600 DPI. Vector formats (PDF, EPS) preferred for diagrams and plots.
  - **Pass Criteria**: Zoom into the figure at 200% — no pixelation. Check figure file properties for DPI.
  - **Fix**: Regenerate figures at higher resolution. For MATLAB, use `print('-dpdf', '-r300', filename)`. For Python/matplotlib, use `plt.savefig(filename, dpi=300, bbox_inches='tight')`.

### [CRITICAL] 3.2 Readability at Column Width

- **[ ]** All figure text (labels, legends, annotations) readable when printed at column width
  - **Requirement**: Text within figures must be at least 6pt when printed at column width (3.5 inches for single-column figures, 7.16 inches for double-column).
  - **Pass Criteria**: Print the figure at actual column width. All text is legible without magnification. Axis labels, tick labels, and legends are readable.
  - **Fix**: Increase font sizes in figures. For MATLAB: `set(gca, 'FontSize', 12)`. For matplotlib: `plt.rcParams.update({'font.size': 12})`. Move legends outside the plot area if they overlap data.

### 3.3 Color Accessibility

- **[ ]** Figures are understandable in grayscale; colorblind-safe palettes used
  - **Requirement**: IEEE prints in grayscale for the print edition. Figures must be interpretable without color. Use different line styles (solid, dashed, dotted) and markers (circle, square, triangle) in addition to color.
  - **Pass Criteria**: Convert the figure to grayscale (or print in black and white). All curves/elements are distinguishable.
  - **Fix**: Add distinct line styles and markers. Use colorblind-safe palettes (e.g., Paul Tol's scheme, seaborn's `colorblind` palette). Never rely solely on red/green distinction.

### 3.4 Figure Captions

- **[ ]** All figures have descriptive captions below the figure
  - **Requirement**: Captions are placed below figures. Each caption describes what is shown and the key takeaway. Example: "Fig. 1. Voltage profiles of IEEE 118-bus system under the proposed method (blue solid) and conventional approach (red dashed). The proposed method maintains voltage within [0.95, 1.05] p.u. at all buses."
  - **Pass Criteria**: Each figure can be understood from its caption alone without reading the body text.
  - **Fix**: Expand terse captions. Add "what" and "why" to each caption.

### 3.5 No Repurposed Figures Without Permission

- **[ ]** No figures reproduced from other sources without proper credit and permission
  - **Requirement**: If a figure is adapted from another source, it must have explicit permission (for copyrighted figures) and proper attribution: "Adapted from [Ref]."
  - **Pass Criteria**: All figures are original, or properly attributed with permission evidence.
  - **Fix**: Request permission from the publisher (IEEE Copyright Form allows reuse within IEEE with attribution in many cases). Redraw the figure in your own style when possible.

---

## 4. Table Compliance

### 4.1 Table Formatting

- **[ ]** Tables use IEEE standard format (horizontal rules only, no vertical lines)
  - **Requirement**: IEEE table style uses only horizontal rules (top, below header, bottom). No vertical lines. No grid formatting.
  - **Pass Criteria**: Tables match the style in published IEEE PES papers. Use `\hline` or `\toprule`/`\midrule`/`\bottomrule` in LaTeX.
  - **Fix**: Remove vertical lines. Remove internal horizontal rules except below the header row.

### 4.2 Table Captions

- **[ ]** All tables have descriptive captions above the table
  - **Requirement**: Captions are placed above tables (unlike figures, which are below). Captions describe the table content and highlight key comparisons.
  - **Pass Criteria**: Each table is self-explanatory from its caption and column headers alone.
  - **Fix**: Move captions above tables. Add description of what the table shows.

### 4.3 Numeric Precision

- **[ ]** Numerical values in tables use consistent and appropriate precision
  - **Requirement**: Use consistent decimal places within each column. Avoid excessive precision (e.g., reporting "0.00012345 MW" instead of "0.123 MW" when the base values are in MW).
  - **Pass Criteria**: All values in a column have the same number of decimal places. Precision matches the significance of the metric.
  - **Fix**: Round values appropriately. Use scientific notation for very large or small numbers.

---

## 5. Content Quality

### [CRITICAL] 5.1 Clear Problem Statement

- **[ ]** The paper states the problem and its significance in the first page
  - **Requirement**: By the end of the introduction, the reader should know: (1) what problem is being addressed, (2) why it matters, (3) what the current state of the art is, (4) what gap exists, and (5) what the paper contributes.
  - **Pass Criteria**: A reader familiar with the general area (but not the specific sub-topic) can understand the problem after reading the introduction.
  - **Fix**: Restructure the introduction with explicit paragraphs for: context, problem, literature review, gap, contributions.

### [CRITICAL] 5.2 Explicit Contribution Statement

- **[ ]** Contributions are listed explicitly (numbered or bulleted)
  - **Requirement**: State 3-5 specific, verifiable contributions. Not "we study X" but "we propose Y which achieves Z improvement over existing methods."
  - **Pass Criteria**: Contributions are specific, falsifiable, and not vague. Example: "1) A MILP formulation for multi-period OPF that reduces computation time by 40% compared to [Ref] on IEEE 118-bus."
  - **Fix**: Rewrite vague contributions as specific claims with quantifiable outcomes.

### [CRITICAL] 5.3 Mathematical Formulation Completeness

- **[ ]** All variables, parameters, sets, and operators are defined
  - **Requirement**: Every symbol used in the formulation must be defined either at first use or in a nomenclature table. Standard notation conventions should be followed.
  - **Pass Criteria**: A reader can reproduce the formulation from the paper alone. No undefined symbols. No notation inconsistency (e.g., using both $P_g$ and $P_G$ for the same quantity).
  - **Fix**: Create a nomenclature table if there are many symbols. Verify all symbols are defined at first use. Use consistent notation throughout.

### 5.4 Literature Review Adequacy

- **[ ]** Literature review covers at least 20 references, including recent (last 3 years) publications
  - **Requirement**: The literature review should demonstrate thorough knowledge of the field. Include both foundational works and very recent papers (2023-2026). Cite papers from the target journal (TPWRS/TSG/TSTE).
  - **Pass Criteria**: At least 20 references cited in the literature review. At least 30% are from the last 3 years. Papers from the target journal are represented.
  - **Fix**: Search recent issues of the target journal for related work. Use Google Scholar "cited by" and "related articles" to find recent papers. Add missing references.

### 5.5 Reproducibility

- **[ ]** Sufficient detail for reproduction (parameters, solver settings, hardware)
  - **Requirement**: Report all parameter values, solver settings (tolerances, gaps), hardware specifications (CPU, RAM, cores), convergence criteria, and computation times.
  - **Pass Criteria**: A reader with access to the same solver and test data could reproduce the results within reasonable tolerance.
  - **Fix**: Add a "Simulation Setup" or "Implementation Details" subsection with all parameter values and solver settings.

### 5.6 Limitations Discussion

- **[ ]** Paper discusses limitations and assumptions
  - **Requirement**: Explicitly state the assumptions made and their potential impact on the results. Discuss limitations of the proposed approach.
  - **Pass Criteria**: There is a paragraph or section acknowledging assumptions, simplifications, and scenarios where the method may not perform well.
  - **Fix**: Add a "Discussion" or "Limitations" section. Address: what happens when assumptions are violated, what scenarios were not tested, computational bottlenecks.

### 5.7 Conclusion Specificity

- **[ ]** Conclusion restates contributions with specific quantitative results
  - **Requirement**: The conclusion should summarize the key findings with specific numbers (e.g., "reduces computation time by 40% on IEEE 118-bus"). Avoid vague statements like "the proposed method shows promising results."
  - **Pass Criteria**: Every claim in the conclusion is backed by a specific result from the paper. No new information or claims in the conclusion.
  - **Fix**: Replace vague statements with specific quantitative results. Cross-reference tables and figures.

---

## 6. Journal-Specific Checks

### TPWRS-Specific

- **[ ]** **Transmission-level focus**: The paper addresses a transmission-level power system problem
  - **Requirement**: The core problem and validation must be at the transmission level. Distribution-only problems belong in TSG.
  - **Pass Criteria**: Test systems are transmission-scale (IEEE 118-bus or larger). The problem is formulated for bulk power system operation/planning.
  - **Fix**: Reframe the problem for transmission context or consider submitting to TSG instead.

- **[ ]** **Scalability demonstrated**: Validation includes at least IEEE 118-bus and one larger system
  - **Requirement**: TPWRS reviewers expect validation on systems of realistic scale. IEEE 14/30-bus alone is insufficient.
  - **Pass Criteria**: At least two test systems, with the largest being 118-bus or above.
  - **Fix**: Add a larger test system (IEEE 300-bus, Polish 2746-bus) to demonstrate scalability.

- **[ ]** **State-of-the-art comparison**: Compare against at least 2-3 recent methods from TPWRS/TSG
  - **Requirement**: Benchmarks should include methods published in the last 5 years, not just classic/standard methods.
  - **Pass Criteria**: At least 2 comparison methods from recent TPWRS/TSG publications are included.
  - **Fix**: Search TPWRS and TSG for recent related work and implement or cite their results for comparison.

### TSG-Specific

- **[ ]** **Distribution system modeling**: Distribution-level test systems used (IEEE 33/69/123-bus or similar)
  - **Requirement**: The paper uses appropriate distribution system models with realistic parameters.
  - **Pass Criteria**: Test system is a recognized distribution feeder. Load profiles are realistic (time-varying, multi-type).
  - **Fix**: Replace transmission test systems with distribution equivalents. Add time-varying load profiles.

- **[ ]** **DER/Smart grid component**: Paper includes a clear smart grid technology component
  - **Requirement**: The paper must address a technology or methodology relevant to smart grids (AMI, DR, DER, microgrids, etc.).
  - **Pass Criteria**: The smart grid component is central to the methodology, not just a peripheral application.
  - **Fix**: Strengthen the smart grid motivation. Connect the methodology to specific smart grid technologies.

- **[ ]** **Data source justification**: Load and renewable profiles are from recognized sources
  - **Requirement**: All data used in simulations should be from recognized, citable sources.
  - **Pass Criteria**: Load profiles cite NREL, OpenEI, or utility data. Renewable profiles cite NREL Wind/Solar Toolkit or equivalent.
  - **Fix**: Replace synthetic/arbitrary data with profiles from recognized databases. Cite the specific dataset and version.

### TSTE-Specific

- **[ ]** **Renewable modeling rigor**: Renewable sources are modeled with uncertainty, not as deterministic negative loads
  - **Requirement**: Renewable generation must include uncertainty representation (scenarios, robust sets, stochastic, probabilistic).
  - **Pass Criteria**: Renewable profiles are from realistic databases and uncertainty is modeled. No fixed-capacity "negative load" simplification.
  - **Fix**: Use scenario-based or stochastic modeling for renewables. Cite data source for renewable profiles.

- **[ ]** **Sustainability metrics**: Paper includes quantitative sustainability measures (emissions, curtailment, capacity factor)
  - **Requirement**: The paper must include at least one quantitative sustainability metric beyond cost.
  - **Pass Criteria**: Carbon emissions, CO2 reduction percentage, renewable curtailment rate, or similar metrics are reported.
  - **Fix**: Add emission calculation. Report curtailment rates. Include capacity factor analysis.

---

## 7. TSTE Double-Anonymous Compliance

### [CRITICAL] 7.1 No Author Names in Manuscript

- **[ ]** Author names and affiliations removed from the manuscript file
  - **Requirement**: The submitted PDF must not contain any author names, affiliations, or biographical information. These are entered separately in ScholarOne.
  - **Pass Criteria**: Search the PDF for all author names and institution names. None should appear in the body, headers, footers, or metadata.
  - **Fix**: Remove the author block from the manuscript. Check `\author{}`, `\IEEEauthorblockN`, `\thanks{}`, and `\markboth{}`.

### [CRITICAL] 7.2 No Self-Identifying References

- **[ ]** Self-citations use third-person phrasing
  - **Requirement**: References to the authors' own prior work must be written in third person, as if referring to someone else's work.
  - **Pass Criteria**: No "In our previous work [X]" or "We previously proposed [X]." Use "In [X], a method was proposed..." or "The approach in [X] considers..."
  - **Fix**: Rewrite all self-references in third person. This applies to the entire manuscript, including the introduction and conclusion.

### 7.3 No Institutional Identifiers in Case Studies

- **[ ]** Case study descriptions do not reveal the authors' institution or region
  - **Requirement**: If the case study uses a real power system, avoid naming it in a way that reveals the authors' location. Use generic descriptions.
  - **Pass Criteria**: "A provincial power grid in [region]" instead of "The Sichuan power grid" (if authors are from Sichuan). "A utility-scale wind farm in [country]" instead of the specific farm name.
  - **Fix**: Replace specific geographic or institutional names with generic descriptions. If the system is anonymized, explain that.

### 7.4 File Metadata Clean

- **[ ]** PDF file metadata (properties) contains no author-identifying information
  - **Requirement**: The PDF file's properties (Author, Title, Subject, Keywords, Creator, Producer) must not reveal author identity.
  - **Pass Criteria**: Right-click the PDF > Properties > Details. All fields are blank or contain only the paper title without author names.
  - **Fix**: Use PDF metadata cleaning tools. In LaTeX, add `\hypersetup{pdfauthor={},pdftitle={Paper Title}}`. Use `exiftool -all= file.pdf` to strip metadata.

### 7.5 Acknowledgments Removed

- **[ ]** Acknowledgments section removed from the submitted manuscript
  - **Requirement**: Acknowledgments (funding sources, collaborator names) must be removed for double-blind review. They are added after acceptance.
  - **Pass Criteria**: No "Acknowledgment" section in the submitted manuscript.
  - **Fix**: Comment out or delete the acknowledgment section. Save it separately to add during the final submission after acceptance.

---

## Pre-Submission Final Check

After completing all sections above, verify:

```
Total items checked:     __ / 35
Critical items passed:   __ / 10 (ALL must pass)
Journal-specific passed: __ / 7
TSTE-specific passed:    __ / 5 (TSTE only; N/A for TPWRS/TSG)
```

**Submission Rule**: Do NOT submit if any [CRITICAL] item fails. Fix it first.

### Common Post-Check Actions

| Issue Found | Action |
|-------------|--------|
| Over 10 pages | Move proofs to supplementary. Compress figures. Trim redundant text. |
| Figures unreadable | Regenerate at higher DPI. Increase font sizes. Use vector format. |
| Missing comparison methods | Search recent issues of target journal. Implement at least 2 recent methods. |
| Self-identifying content (TSTE) | Systematic search-replace. Use third person. Clean PDF metadata. |
| Abstract over 200 words | Remove filler phrases. Keep only: problem, method, results, conclusion. |
| No sustainability metrics (TSTE) | Add emission calculation. Report curtailment. Include LCOE analysis. |

---

*Last verified: 2026-06-07. IEEE policies are updated annually. Check the IEEE Author Portal for the latest requirements before each submission.*
