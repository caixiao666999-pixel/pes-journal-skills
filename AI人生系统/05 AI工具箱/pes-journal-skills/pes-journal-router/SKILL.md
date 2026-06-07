---
name: pes-journal-router
description: Use when deciding which IEEE PES journal to target (TPWRS, TSG, or TSTE), checking journal fit, or when the user asks "TPWRS or TSG?", "is my paper right for TSTE?", or "which PES journal?". Evaluates paper topic, system level, and methodology to recommend the best-fit journal.
---

# PES Journal Router (pes-journal-router)

## Why This Skill Exists

IEEE PES has three major Transactions journals covering overlapping power-system topics. Submitting to the wrong venue is the #2 desk-reject reason across all three. This skill evaluates your paper's topic, system level, methodology, and core question to route it to TPWRS, TSG, or TSTE — or flag it as out-of-scope for PES.

## When to Trigger

- "Where should I submit my paper?"
- "TPWRS or TSG for this paper?"
- "Is my paper right for TSTE?"
- "Check if my topic fits [journal name]"
- Before starting to write, when the target journal is undecided
- After ARS deep-research completes, before ARS academic-paper intake

## The Three-Journal Decision Tree

### Step 1: System Level (Primary Discriminator)

| System Level | Primary Journal | Key Signal |
|---|---|---|
| Transmission / bulk power system | **TPWRS** | OPF, state estimation, unit commitment, transmission planning, wholesale markets |
| Distribution / grid edge / microgrid | **TSG** | Active distribution networks, demand response, EV-grid, smart metering, DER at distribution |
| Renewable generation + grid interface | **TSTE** | Wind/solar/hydro generation, battery storage, fuel cells, grid integration of renewables |

### Step 2: Core Question Match

| Journal | Core Question | Your Paper Must Answer |
|---|---|---|
| **TPWRS** | "What grid decision does this change?" | The paper must articulate a specific grid operational, planning, or market decision that improves |
| **TSG** | "How does this make the grid smarter?" | The paper must involve intelligent/communicative/cyber-physical aspects at the grid edge |
| **TSTE** | "How does this advance sustainable energy?" | The paper must involve renewable/sustainable energy generation and its grid integration |

### Step 3: Scope Check (Hard Out-of-Scope Signals)

**TPWRS out-of-scope:**
- Power quality (harmonics, flicker, voltage dips)
- Protection (relays, breakers, coordination)
- Smart sensors, smart meters, AMI infrastructure
- Blockchain technologies
- Rural electrification, energy communities
- Policy, socioeconomic, regulatory aspects

**TSG out-of-scope:**
- Transmission-level RES integration
- DER hardware/internal controls without grid interaction
- Transmission protection
- PLC communications
- Economic/pricing frameworks for DR/DSM (belongs in TEMPR)

**TSTE out-of-scope:**
- Microgrid design without renewable generation characteristics
- Power converter design without network consideration
- Stand-alone systems without grid connection
- Feasibility studies without new modeling methodology
- Resource assessment not tied to grid operations

### Step 4: Journal Profile Comparison

| Dimension | TPWRS | TSG | TSTE |
|---|---|---|---|
| Impact Factor | 7.2 | 9.8 | 10.0 |
| System level | Transmission, bulk | Distribution, edge | Generation + grid interface |
| Sponsor | PES only | 10 joint societies | 7 joint societies |
| Review model | Single-anonymous | Single-anonymous | **Double-anonymous** |
| Publication | Bimonthly | 6 issues/year | Quarterly |

## Venue Routing Table

| Paper Topic | Primary | Alternate | Why |
|---|---|---|---|
| OPF / SCOPF methods | TPWRS | — | Bulk system optimization |
| Transmission expansion planning | TPWRS | — | System-level planning |
| Electricity market design | TPWRS | — | Market = system-level |
| Voltage stability analysis | TPWRS | TSG (if distribution) | Depends on network level |
| State estimation | TPWRS | TSG (if distribution) | Depends on network level |
| Demand response algorithms | TSG | — | Grid edge intelligence |
| Microgrid optimization | TSG | TSTE (if renewable) | Distribution-level |
| EV-grid integration | TSG | — | Grid edge interaction |
| Cybersecurity for grid | TSG | — | Cyber-physical |
| Smart metering analytics | TSG | — | AMI + data analytics |
| Wind farm grid integration | TSTE | TPWRS (if transmission ops) | Renewable generation |
| Solar PV grid integration | TSTE | TSG (if distribution) | Renewable generation |
| Battery storage + grid | TSTE | TSG (if distribution) | Storage = sustainable |

## Special Cases

### Renewable energy papers: the triple-junction problem
A paper about wind/solar can belong to any of the three:
- **TPWRS**: "How does wind uncertainty affect transmission OPF?" → transmission system operation perspective
- **TSG**: "How does distributed solar change distribution grid management?" → distribution edge perspective
- **TSTE**: "How does wind turbine generator design affect grid integration?" → renewable generation technology perspective

### Double-anonymous review (TSTE only)
If routing to TSTE: warn the user that review is double-anonymous. No author-identifying information may appear in the manuscript body, and self-citations must be anonymized ("In [1], a method was proposed..." not "In our previous work [1]...").

## Output Format

```
【Journal Fit Assessment】
【Paper Topic】[one sentence]
【System Level】transmission | distribution | generation interface
【Core Question Match】[which journal's core question the paper answers]

【Primary Recommendation】TPWRS | TSG | TSTE (confidence: X%)
  - Fit: [2-3 sentence explanation]
  - Risk signals: [none / specific risks]
  - Out-of-scope check: [PASS / WARNING with detail]

【Alternate Journal】TPWRS | TSG | TSTE | NONE (confidence: X%)
  - Reason: [why alternate, not primary]

【Review Model】single-anonymous | double-anonymous
【TSTE Warning】[if applicable: double-anonymous requirements]

【Next】pes-structure-pes for [journal] methodology paper template
```

## Anti-patterns

- **Do not** recommend a journal based solely on Impact Factor — fit matters more than IF for acceptance probability
- **Do not** route a purely blockchain/crypto paper to any PES journal — all three explicitly exclude it
- **Do not** ignore the double-anonymous requirement when recommending TSTE — it affects the entire writing process
- **Do not** treat "power system" as sufficient for routing — system level (transmission/distribution/generation) is the primary discriminator
