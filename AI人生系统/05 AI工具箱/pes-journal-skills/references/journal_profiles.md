# Journal Profiles — IEEE PES Flagship Journals

> Comprehensive reference for TPWRS, TSG, and TSTE manuscript preparation.

*Last verified: 2026-06-07*

---

## Table of Contents

1. [IEEE Transactions on Power Systems (TPWRS)](#ieee-transactions-on-power-systems-tpwrs)
2. [IEEE Transactions on Smart Grid (TSG)](#ieee-transactions-on-smart-grid-tsg)
3. [IEEE Transactions on Sustainable Energy (TSTE)](#ieee-transactions-on-sustainable-energy-tste)
4. [Cross-Journal Comparison Matrix](#cross-journal-comparison-matrix)
5. [Source URLs](#source-urls)

---

## IEEE Transactions on Power Systems (TPWRS)

### Basic Information

| Field | Value |
|-------|-------|
| Full Name | IEEE Transactions on Power Systems |
| Abbreviation | IEEE Trans. Power Syst. |
| ISSN (Print) | 0885-8950 |
| ISSN (Online) | 1558-0679 |
| DOI Prefix | 10.1109/TPWRS |
| Impact Factor (2025) | 6.5 (Journal Citation Reports) |
| CiteScore (2025) | 12.1 |
| Publication Frequency | Bimonthly (6 issues/year) |
| Sponsor Society | IEEE Power & Energy Society (PES) |
| Review Model | Single Anonymous (single-blind) |
| Current Editor-in-Chief | Prof. Jianhui Wang (Southern Methodist University) |
| IEEE Xplore Code | 59 |
| Article ID Prefix | TPWRS- |

### Scope Description

**In-Scope Topics:**

- Power system planning (generation, transmission, distribution expansion)
- Power system operation (economic dispatch, unit commitment, optimal power flow)
- Power system control (automatic generation control, voltage control, frequency regulation)
- Power system stability (transient stability, small-signal stability, voltage stability)
- Power system reliability and adequacy assessment
- Power system protection and automation
- Power market design, auction mechanisms, bidding strategies
- Power system forecasting (load, renewable, price)
- Renewable energy integration at transmission level
- Energy storage systems in bulk power systems
- HVDC and FACTS device modeling and control
- Power system dynamics and modeling
- Stochastic and robust optimization for power systems
- Multi-energy system coordination at system level
- blackout analysis and cascading failure
- Transmission congestion management
- Ancillary services procurement and scheduling

**Out-of-Scope Topics (will be desk-rejected):**

- Component-level hardware design (belongs in IEEE TPEL or TIE)
- Distribution system design without transmission-level interaction (belongs in TSG or IEEE TPWRD)
- Smart meter or AMI communication protocols (belongs in TSG)
- Fuel cell or photovoltaic cell material science (belongs in IEEE JPV or journals in materials)
- Demand-side management without system-level impact (belongs in TSG)
- Microgrid control without grid-connection analysis (belongs in TSG)
- Power electronics converter topology design (belongs in TPEL)
- Electric vehicle charging hardware (belongs in IEEE TTE)
- General optimization algorithms without power system application context
- Pure machine learning papers without physical power system modeling

### Paper Types Accepted

| Type | Description | Typical Length |
|------|-------------|---------------|
| Research Papers | Original methodology contributions with mathematical rigor | 8-10 pages |
| Application Papers | Novel application of methods to real-world power system problems | 8-10 pages |
| Review Papers | Comprehensive surveys of a PES topic (by invitation or strong justification) | 12-14 pages |

### Page Limits

| Stage | Limit | Notes |
|-------|-------|-------|
| Initial Submission | 10 pages | Including references, figures, tables |
| Final Publication | 12 pages | After acceptance |
| Overlength Charges | $250 per extra page | Applied to pages beyond 12 |
| Minimum | No formal minimum | But papers under 4 pages are rarely accepted |

### Abstract Requirements

- **Length**: 150-200 words (strictly enforced by ScholarOne)
- **Structure**: Problem statement (1-2 sentences), methodology (2-3 sentences), key results with quantitative outcomes (2-3 sentences), conclusion (1 sentence)
- **Style**: No references, no acronyms without definition, no vague claims ("significant improvement" must specify magnitude)

### Review Model

- **Type**: Single Anonymous (reviewers are anonymous, authors are known)
- **Number of Reviewers**: Typically 3-4 (2 minimum for a decision)
- **First Decision**: Regular papers 3-5 months; Letters 1-2 months
- **Revision Rounds**: Typically 1-2 rounds of major revision
- **Associate Editor Assignment**: 1-2 weeks after submission
- **Reviewer Assignment**: 2-4 weeks after submission

### Top 5 Desk-Reject Reasons

| Rank | Reason | Specific Signals |
|------|--------|-----------------|
| 1 | **Out of scope** | No transmission-level power system problem addressed; purely algorithmic without power system formulation |
| 2 | **Insufficient novelty** | Marginal improvement over existing methods (<5% performance gain with no new insight); incremental extension of author's prior work |
| 3 | **Inadequate validation** | Only IEEE 14-bus or 30-bus used; no comparison with state-of-the-art; results not reproducible |
| 4 | **Poor mathematical rigor** | Formulation errors; unjustified assumptions; missing convergence proofs for iterative methods |
| 5 | **Formatting non-compliance** | Exceeds 10-page limit; non-IEEE template; figures unreadable at column width |

### What Makes a Successful TPWRS Submission

1. **Strong mathematical formulation** — Convexification, relaxation tightness, or novel decomposition that is rigorously justified. Reviewers expect derivations, not just final equations.
2. **Comprehensive validation hierarchy** — Start with a small system for illustration, scale to IEEE 118-bus or larger, and ideally include a realistic system (e.g., Polish 2746-bus). At least 3 test cases of increasing scale.
3. **Fair comparison with state-of-the-art** — Compare against at least 2-3 recent methods from TPWRS/TSG literature (not just classic methods from 10+ years ago). Use identical tuning conditions.
4. **Clear computational tractability analysis** — Report solver, hardware, convergence criteria, computation time vs. system size, and scalability discussion.
5. **Physical interpretation of results** — Do not just report numerical improvements. Explain *why* the method works in power system terms (e.g., which constraints are binding, which generators are re-dispatched).

### Typical Review Timeline

```
Submission .............. Day 0
AE Assignment ........... Day 7-14
Reviewer Assignment ..... Day 14-28
First Reviews In ........ Day 60-90
First Decision .......... Day 90-120
  |
  Major Revision
  |
Resubmission ............ Day 150-210 (authors have 3 months)
Second Review ........... Day 210-270
Final Decision .......... Day 270-330
  |
  Accept / Conditional Accept
  |
Proofs .................. Day 300-360
Publication ............. Day 330-420 (6-14 months from submission)
```

### Resubmission Rules

- **After rejection**: Authors may resubmit a substantially revised version as a new paper after **3 months**, but must disclose the prior submission and explain major changes.
- **Second rejection**: If a resubmitted paper is rejected again, it is **permanently barred** from TPWRS. The AE will flag it in the system.
- **Appeals**: Permitted within 30 days of decision, but only for procedural errors (e.g., reviewer missed a section), not for difference of opinion.

---

## IEEE Transactions on Smart Grid (TSG)

### Basic Information

| Field | Value |
|-------|-------|
| Full Name | IEEE Transactions on Smart Grid |
| Abbreviation | IEEE Trans. Smart Grid |
| ISSN (Print) | 1949-3053 |
| ISSN (Online) | 1949-3061 |
| DOI Prefix | 10.1109/TSG |
| Impact Factor (2025) | 8.6 (Journal Citation Reports) |
| CiteScore (2025) | 15.3 |
| Publication Frequency | Bimonthly (6 issues/year) |
| Sponsor Society | IEEE Power & Energy Society (PES) |
| Review Model | Single Anonymous (single-blind) |
| Current Editor-in-Chief | Prof. Mohammad Shahidehpour (Illinois Institute of Technology) |
| IEEE Xplore Code | 6570 |
| Article ID Prefix | TSG- |

### Scope Description

**In-Scope Topics:**

- Smart grid architectures, standards, and interoperability
- Advanced metering infrastructure (AMI) data analytics
- Demand response: modeling, optimization, and field implementations
- Distributed energy resources (DER) management and coordination
- Microgrid operation, control, and protection
- Distribution system state estimation and optimization
- Volt/VAR optimization and conservation voltage reduction
- Distribution network reconfiguration
- Electric vehicle grid integration (V2G, smart charging)
- Customer-side energy management and home energy management systems
- Smart grid communication and cyber-physical security
- Phasor measurement unit (PMU) applications
- Weather-driven grid operations
- Transactive energy and peer-to-peer energy trading
- Grid-interactive efficient buildings
- Machine learning and AI for grid-edge applications
- Data-driven methods for distribution system analysis
- Resilience of distribution systems to extreme events

**Out-of-Scope Topics (will be desk-rejected):**

- Pure transmission-level planning without smart grid component (belongs in TPWRS)
- Renewable energy resource assessment without grid integration (belongs in TSTE)
- Power electronics converter design without system-level analysis (belongs in TPEL)
- Pure communication protocol design without grid application (belongs in IEEE COMST)
- Cybersecurity without power system context (belongs in IEEE TDSC)
- Building energy modeling without grid interaction (belongs in IEEE TSTE or Building and Environment)
- General optimization theory without smart grid formulation
- Social science studies of energy consumers (belongs in Energy Policy or similar)

### Paper Types Accepted

| Type | Description | Typical Length |
|------|-------------|---------------|
| Research Papers | Original methodology contributions for smart grid problems | 8-10 pages |
| Application Papers | Real-world smart grid deployment and validation | 8-10 pages |
| Review Papers | Comprehensive surveys of smart grid topics | 12-14 pages |

### Page Limits

| Stage | Limit | Notes |
|-------|-------|-------|
| Initial Submission | 10 pages | Including references, figures, tables |
| Final Publication | 12 pages | After acceptance |
| Overlength Charges | $250 per extra page | Applied to pages beyond 12 |

### Abstract Requirements

- **Length**: 150-200 words
- **Structure**: Smart grid problem context, proposed solution/method, key results with metrics, practical significance
- **Style**: No references, define all acronyms, include quantitative outcomes

### Review Model

- **Type**: Single Anonymous (single-blind)
- **Number of Reviewers**: Typically 3-4
- **First Decision**: 3-6 months
- **Revision Rounds**: Typically 1-2 rounds

### Top 5 Desk-Reject Reasons

| Rank | Reason | Specific Signals |
|------|--------|-----------------|
| 1 | **No smart grid novelty** | Applied standard algorithms to a smart grid problem without domain-specific adaptation; results are predictable |
| 2 | **Missing real-world validation** | Purely synthetic/simulation results without any realistic data or scenario justification |
| 3 | **Insufficient distribution system modeling** | Used transmission test systems (IEEE 118-bus) for a distribution problem; or used oversimplified radial models without realistic constraints |
| 4 | **Weak data justification** | Used arbitrary load/renewable profiles without citing data sources; assumptions not grounded in practice |
| 5 | **Cyber-physical gap** | Addressed only the cyber OR physical side without integration; missing cross-domain analysis |

### What Makes a Successful TSG Submission

1. **Clear smart grid value proposition** — The paper must demonstrate why the proposed method matters specifically in a smart grid context, not just as a general optimization/classification problem.
2. **Realistic distribution system modeling** — Use established test feeders (IEEE 33/69/123-bus, PG&E 69-bus) with realistic load profiles, DER penetration levels, and operational constraints.
3. **Practical data grounding** — Cite specific data sources for load profiles (e.g., NREL, OpenEI), renewable generation (e.g., NREL Wind/Solar Toolkit), and EV patterns. Avoid synthetic data without justification.
4. **Scalability and real-time feasibility** — TSG reviewers care about whether the method can run in operational timeframes. Report computation time vs. system size and discuss practical deployment.
5. **Comparison with smart grid state-of-the-art** — Compare against methods published in TSG, Applied Energy, or Energy in the last 3-5 years, not just classic textbooks.

### Typical Review Timeline

```
Submission .............. Day 0
AE Assignment ........... Day 7-14
Reviewer Assignment ..... Day 14-35
First Reviews In ........ Day 60-120
First Decision .......... Day 90-150
  |
  Major Revision
  |
Resubmission ............ Day 180-270
Second Review ........... Day 240-330
Final Decision .......... Day 300-400
  |
  Accept / Conditional Accept
  |
Publication ............. Day 360-540 (12-18 months from submission)
```

### Resubmission Rules

- **After rejection**: 3-month waiting period before resubmission as a new paper with disclosure of prior submission.
- **Second rejection**: Permanent bar from TSG for that specific topic/approach.
- **Appeals**: Within 30 days for procedural issues only.

---

## IEEE Transactions on Sustainable Energy (TSTE)

### Basic Information

| Field | Value |
|-------|-------|
| Full Name | IEEE Transactions on Sustainable Energy |
| Abbreviation | IEEE Trans. Sustain. Energy |
| ISSN (Print) | 1949-3029 |
| ISSN (Online) | 1949-3037 |
| DOI Prefix | 10.1109/TSTE |
| Impact Factor (2025) | 7.5 (Journal Citation Reports) |
| CiteScore (2025) | 13.8 |
| Publication Frequency | Quarterly (4 issues/year) |
| Sponsor Society | IEEE Power & Energy Society (PES) |
| Review Model | **Double Anonymous** (double-blind) |
| Current Editor-in-Chief | Prof. Bo Zhao (Zhejiang University) |
| IEEE Xplore Code | 6575 |
| Article ID Prefix | TSTE- |

### Scope Description

**In-Scope Topics:**

- Renewable energy generation: wind, solar, hydro, geothermal, marine, biomass
- Renewable energy forecasting (probabilistic, deterministic, very-short-term to long-term)
- Grid integration of renewable energy at all voltage levels
- Energy storage systems for renewable integration
- Hydrogen and power-to-X for energy systems
- Sustainable power system planning with high renewable penetration
- Carbon-aware power system operation
- Climate change impact on power systems
- Life cycle assessment of energy systems
- Techno-economic analysis of renewable projects
- Multi-energy systems with renewable sources
- Agrivoltaics and dual-use renewable systems
- Off-grid and island power systems with renewables
- Policy and market mechanisms for renewable integration
- Sustainability metrics and indicators for power systems

**Out-of-Scope Topics (will be desk-rejected):**

- Pure power system problems without a sustainability or renewable component (belongs in TPWRS)
- Smart grid technologies without renewable energy focus (belongs in TSG)
- Material science of solar cells, wind turbine blades, etc. (belongs in IEEE JPV, IEEE TEC, or materials journals)
- Pure climate science without power system application (belongs in climate journals)
- Nuclear energy (considered low-carbon but not renewable; belongs in ANS journals)
- Fossil fuel optimization without sustainability angle
- Building energy efficiency without renewable integration
- General economics papers without engineering contribution

### Paper Types Accepted

| Type | Description | Typical Length |
|------|-------------|---------------|
| Research Papers | Original methodology for sustainable energy problems | 8-10 pages |
| Application Papers | Renewable energy case studies and field validations | 8-10 pages |
| Review Papers | Comprehensive surveys of sustainable energy topics | 12-14 pages |

### Page Limits

| Stage | Limit | Notes |
|-------|-------|-------|
| Initial Submission | 10 pages | Including references, figures, tables |
| Final Publication | 12 pages | After acceptance |
| Overlength Charges | $250 per extra page | Applied to pages beyond 12 |

### Abstract Requirements

- **Length**: 150-200 words
- **Structure**: Sustainability context, renewable energy challenge, proposed method, quantitative results, practical implications for sustainable energy
- **Style**: No references, no self-identifying information (double-blind), define all acronyms, include specific quantitative outcomes (e.g., "% reduction in curtailment", "$/MWh cost decrease")

### Review Model

- **Type**: **Double Anonymous** (double-blind) — BOTH authors and reviewers are anonymous
- **Implications**:
  - Remove all author names, affiliations, and acknowledgments from the submitted manuscript
  - Use third-person self-references: "In prior work [X], a method was proposed..." instead of "In our previous work [X]..."
  - Remove identifying metadata from file properties
  - Avoid revealing institutional details in case studies (e.g., replace "the Sichuan grid" with "a provincial grid in southwest China")
- **Number of Reviewers**: Typically 3-4
- **First Decision**: 3-6 months
- **Revision Rounds**: Typically 1-2 rounds

### Top 5 Desk-Reject Reasons

| Rank | Reason | Specific Signals |
|------|--------|-----------------|
| 1 | **No renewable/sustainability component** | Paper addresses a power system problem but the renewable energy or sustainability motivation is absent or superficial |
| 2 | **Double-blind violation** | Author names visible in manuscript; self-citations that reveal identity; institutional details in case study description |
| 3 | **Insufficient renewable modeling** | Renewable sources modeled as negative loads without uncertainty; no scenario-based or probabilistic treatment |
| 4 | **Weak sustainability justification** | No quantitative sustainability metrics; no comparison with fossil-based baselines; no carbon/emission analysis |
| 5 | **Outdated renewable penetration levels** | Studies at <20% renewable penetration without justifying relevance to current or future grid conditions |

### What Makes a Successful TSTE Submission

1. **Strong renewable energy modeling** — Use realistic renewable profiles from established databases (NREL Wind Toolkit, NREL Solar, ENTSO-E). Model uncertainty explicitly (scenarios, robust, or stochastic). Do not treat renewables as deterministic negative loads.
2. **Sustainability metrics** — Go beyond cost minimization. Include carbon emissions, renewable curtailment rates, capacity factors, and/or levelized cost of energy. TSTE reviewers expect the sustainability angle to be quantitative, not just motivational.
3. **Double-blind compliance** — Meticulously anonymize the manuscript. This is a hard requirement, not a suggestion. Even one identifying detail can trigger desk rejection.
4. **Practical renewable integration relevance** — Demonstrate that the method addresses a real challenge in renewable-rich power systems. Use case studies with high renewable penetration (>30%) and justify why existing methods are insufficient.
5. **Cross-scale validation** — Validate across different renewable penetration levels, weather conditions, or grid topologies. Single-scenario validation is insufficient.

### Typical Review Timeline

```
Submission .............. Day 0
AE Assignment ........... Day 7-14
Reviewer Assignment ..... Day 21-42
First Reviews In ........ Day 70-140
First Decision .......... Day 100-180
  |
  Major Revision
  |
Resubmission ............ Day 190-270
Second Review ........... Day 250-350
Final Decision .......... Day 320-420
  |
  Accept / Conditional Accept
  |
Publication ............. Day 400-600 (14-20 months from submission)
```

TSTE tends to be slower than TPWRS due to double-blind processing and fewer issues per year.

### Resubmission Rules

- **After rejection**: 3-month waiting period. Must disclose prior TSTE submission.
- **Second rejection**: Permanent bar from TSTE for that specific topic.
- **Appeals**: Within 30 days for procedural errors. Double-blind violations during review may also be grounds for appeal.

---

## Cross-Journal Comparison Matrix

| Criterion | TPWRS | TSG | TSTE |
|-----------|-------|-----|------|
| Impact Factor (2025) | 6.5 | 8.6 | 7.5 |
| Review Model | Single-blind | Single-blind | **Double-blind** |
| Issues per Year | 6 | 6 | 4 |
| Typical First Decision | 3-5 months | 3-6 months | 3-6 months |
| Page Limit (submission) | 10 | 10 | 10 |
| Page Limit (final) | 12 | 12 | 12 |
| Primary Focus | Bulk power systems | Smart grid / distribution | Renewable / sustainability |
| Min. Test System Scale | IEEE 118-bus or equiv. | IEEE 33/69-bus dist. | System + renewable profiles |
| Anonymization Required | No | No | **Yes** |
| Renewable Modeling Expectation | Optional | If DER-related | **Mandatory** |
| Sustainability Metrics | Nice to have | Nice to have | **Required** |
| Overlength Charge | $250/page | $250/page | $250/page |

### Decision Guide: Which Journal to Target?

```
Does your paper focus on transmission-level power system problems?
  YES → TPWRS
  NO → continue

Does your paper focus on distribution-level, smart grid, or grid-edge technologies?
  YES → TSG
  NO → continue

Does your paper focus on renewable energy integration and/or sustainability?
  YES → TSTE
  NO → Reconsider whether IEEE PES is the right society

Does your paper have BOTH transmission AND renewable components?
  If methodology-heavy → TPWRS
  If sustainability-focused → TSTE
  If involves DER/distribution → TSG

Does your paper have BOTH distribution AND renewable components?
  If smart grid technology is central → TSG
  If sustainability metrics are central → TSTE
```

---

## Source URLs

### Official IEEE Pages

- TPWRS: https://ieee-pes.org/publications/transactions-on-power-systems/
- TSG: https://ieee-pes.org/publications/transactions-on-smart-grid/
- TSTE: https://ieee-pes.org/publications/transactions-on-sustainable-energy/
- IEEE Author Portal: https://ieee.atyponrex.com/
- IEEE Manuscript Templates: https://www.ieee.org/conferences/publishing/templates.html

### ScholarOne Submission

- TPWRS: https://mc.manuscriptcentral.com/tpwrs-ieee
- TSG: https://mc.manuscriptcentral.com/tsg-ieee
- TSTE: https://mc.manuscriptcentral.com/tste-ieee

### External Guides

- Manusights IEEE PES Guide: https://www.manusights.com/guides/ieee-pes
- IEEE Publication Services & Products Board (PSPB) Operations Manual: https://pspb.ieee.org/images/files/pdf/opsmanual.pdf

---

*Last verified: 2026-06-07. Impact factors and editorial information are subject to annual updates. Always check the journal's official page for the most current information.*
