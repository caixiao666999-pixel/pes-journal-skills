# Test System Catalog — PES Journal Benchmarks

> Comprehensive catalog of standard test systems used in IEEE TPWRS, TSG, and TSTE methodology papers.

*Last verified: 2026-06-07*

---

## Table of Contents

1. [Transmission Systems (TPWRS)](#transmission-systems-tpwrs)
2. [Distribution Systems (TSG)](#distribution-systems-tsg)
3. [Renewable Profile Sources (TSTE)](#renewable-profile-sources-tste)
4. [Baseline Software](#baseline-software)
5. [Data Source URLs](#data-source-urls)
6. [Selection Decision Guide](#selection-decision-guide)

---

## Transmission Systems (TPWRS)

### IEEE 14-Bus System

| Property | Value |
|----------|-------|
| Buses | 14 |
| Generators | 5 (2 synchronous condensers) |
| Loads | 11 |
| Branches | 20 |
| Base MVA | 100 |
| Voltage Levels | 69 kV, 13.8 kV |
| Source | Matpower: `case14.m`; IEEE official test system archive |
| Original Reference | IEEE Committee Report, "Common Format for Exchange of Solved Load Flow Data," IEEE Trans. Power App. Syst., 1973. |

**Common Modifications:**
- Adding generator cost functions (quadratic or piecewise linear)
- Adding line flow limits and branch rate limits
- Replacing synchronous condensers with PV buses with generation bounds

**Recommended Use Case:**
- **Basic validation only.** Useful for illustrating a concept in 1-2 paragraphs with a simple example.
- **NOT sufficient as the primary test system for a TPWRS methodology paper.** Reviewers expect at least IEEE 118-bus or larger for the main validation.
- Acceptable as a supplementary "toy example" to build intuition before scaling up.

**Warning:** If IEEE 14-bus is your ONLY test system, expect a desk rejection or at minimum a reviewer comment requesting larger-scale validation.

---

### IEEE 30-Bus System

| Property | Value |
|----------|-------|
| Buses | 30 |
| Generators | 6 |
| Loads | 21 |
| Branches | 41 |
| Base MVA | 100 |
| Voltage Levels | 132 kV, 33 kV |
| Source | Matpower: `case30.m`; IEEE official test system archive |
| Original Reference | O. Alsac and B. Stott, "Optimal Load Flow with Steady-State Security," IEEE Trans. Power App. Syst., 1974. |

**Common Modifications:**
- Adding transformer tap ratios and phase shifters
- Adding generator ramp rate limits for unit commitment
- Adding emission coefficients for environmental dispatch

**Recommended Use Case:**
- **Minimum acceptable for TPWRS** — but borderline. Some reviewers will still request larger-scale validation.
- Suitable for papers focused on algorithmic proof-of-concept where the contribution is theoretical rather than computational.
- If using 30-bus as the primary system, you must also include a larger system (118-bus+) to demonstrate scalability.

---

### IEEE 57-Bus System

| Property | Value |
|----------|-------|
| Buses | 57 |
| Generators | 7 |
| Loads | 42 |
| Branches | 80 |
| Base MVA | 100 |
| Voltage Levels | 69 kV, 18 kV, 13.8 kV |
| Source | Matpower: `case57.m` |
| Original Reference | R. Billinton and S. S. Sachdeva, "Real and Reactive Power Optimization by Suboptimal Techniques," IEEE Trans. Power App. Syst., 1973. |

**Common Modifications:**
- Adding N-1 contingency definitions
- Adding bus voltage magnitude limits tighter than defaults
- Adding generator prohibited operating zones

**Recommended Use Case:**
- **Medium-scale demonstration.** Suitable as a secondary validation system paired with IEEE 118-bus.
- Useful for demonstrating that the method scales beyond the 30-bus system.
- Not commonly used as the sole primary system in TPWRS.

---

### IEEE 118-Bus System

| Property | Value |
|----------|-------|
| Buses | 118 |
| Generators | 54 |
| Loads | 91 |
| Branches | 186 |
| Base MVA | 100 |
| Voltage Levels | 138 kV, 345 kV, 161 kV, 69 kV |
| Source | Matpower: `case118.m`; IEEE PES PSDP archive |
| Original Reference | IEEE 118-Bus Test System, University of Washington Power Systems Archive. |

**Common Modifications:**
- Adding generator cost curves (often provided with quadratic coefficients)
- Adding N-1 and N-2 contingency sets
- Adding renewable generators (wind at specific buses, replacing or supplementing thermal generators)
- Adding load uncertainty scenarios
- Replacing fixed loads with time-series profiles for multi-period studies
- Adding battery energy storage systems (BESS) at selected buses

**Recommended Use Case:**
- **Standard choice for TPWRS methodology papers.** This is the most widely used primary test system in TPWRS.
- Provides enough complexity to validate scalability, convergence, and computational tractability.
- Almost all TPWRS papers on OPF, UC, economic dispatch, or planning use 118-bus as the baseline.
- **Highly recommended** to pair with at least one larger system (300-bus or Polish) for papers claiming scalability contributions.

---

### IEEE 300-Bus System

| Property | Value |
|----------|-------|
| Buses | 300 |
| Generators | 69 |
| Loads | 235 |
| Branches | 411 |
| Base MVA | 100 |
| Voltage Levels | Multiple (69-345 kV range) |
| Source | Matpower: `case300.m`; University of Illinois TCIPG |
| Original Reference | IEEE 300-Bus Test System, developed by the University of Illinois at Urbana-Champaign. |

**Common Modifications:**
- Adding detailed generator operating constraints
- Adding zonal/market area definitions
- Adding interface flow limits

**Recommended Use Case:**
- **Large-scale scalability validation.** Used to demonstrate that the proposed method handles realistically sized systems.
- Essential for papers claiming computational efficiency or scalability as a key contribution.
- Pair with 118-bus for a "small + large" validation pair.

---

### Polish Systems

| System | Buses | Generators | Loads | Branches | Source |
|--------|-------|-----------|-------|----------|--------|
| Polish 2383-bus | 2,383 | ~327 | ~1,842 | ~2,896 | Matpower: `case2383wp.m` |
| Polish 2746-bus | 2,746 | ~515 | ~2,157 | ~3,514 | Matpower: `case2746wp.m` |
| Polish 3012-bus | 3,012 | ~484 | ~2,383 | ~3,672 | Matpower: `case3012wp.m` |
| Polish 3375-bus | 3,375 | ~599 | ~2,660 | ~4,161 | Matpower: `case3375wp.m` |

**Source:** These are actual Polish transmission grid models made available through the Matpower project. They represent real power systems with realistic topology, parameters, and operating conditions.

**Recommended Use Case:**
- **Very large-scale validation.** These are the gold standard for demonstrating computational tractability in TPWRS papers.
- Using a Polish system immediately strengthens the scalability claim of any methodology paper.
- Polish 2746-bus is the most commonly used in recent TPWRS publications.
- Recommended for papers on decomposition methods, parallel computing, or any method claiming to handle realistic system sizes.

**Note:** The `wp` suffix indicates "winter peak" conditions. These systems already include realistic generator cost data, line limits, and bus voltage bounds.

---

### ARTHERE 6093-Bus System

| Property | Value |
|----------|-------|
| Buses | 6,093 |
| Generators | ~780 |
| Loads | ~4,560 |
| Branches | ~7,800 |
| Source | Matpower: `case6093.m` (from the Extra Collection / NESTA archive) |
| Notes | Represents a composite European-style transmission system |

**Recommended Use Case:**
- **Extreme scale demonstration.** Used in papers pushing computational boundaries.
- Rare in standard methodology papers; more common in TPWRS papers on high-performance computing, parallel algorithms, or massive system decomposition.

---

## Distribution Systems (TSG)

### IEEE 33-Bus Radial Distribution System

| Property | Value |
|----------|-------|
| Buses | 33 |
| Generators | 1 (substation) |
| Loads | 32 |
| Branches | 32 |
| Base MVA | 10 |
| Voltage Levels | 12.66 kV |
| Topology | Radial (single feeder) |
| Source | Matpower: `case33bw.m`; M.E. Baran and F.F. Wu, "Network reconfiguration in distribution systems for loss reduction and load balancing," IEEE Trans. Power Del., 1989. |

**Common Modifications:**
- Adding distributed generation (PV, wind) at selected buses
- Adding battery energy storage at load buses
- Adding time-varying load profiles (residential, commercial, industrial)
- Enabling network reconfiguration (normally-open tie switches)

**Recommended Use Case:**
- **Standard for basic distribution tests.** The most commonly used system in TSG papers on network reconfiguration, Volt/VAR optimization, and DER placement.
- Acceptable as a primary system for TSG papers when paired with at least one larger distribution system.
- Well-suited for papers proposing new distribution system algorithms that need a simple, well-understood baseline.

---

### IEEE 69-Bus Radial Distribution System

| Property | Value |
|----------|-------|
| Buses | 69 |
| Generators | 1 (substation) |
| Loads | 48 |
| Branches | 68 (+ 5 tie switches) |
| Base MVA | 10 |
| Voltage Levels | 12.66 kV |
| Topology | Radial (single feeder with laterals) |
| Source | J.S. Savier and D. Das, "Impact of network reconfiguration on loss allocation of radial distribution systems," IEEE Trans. Power Del., 2007; Matpower: `case69.m` |

**Common Modifications:**
- Adding high PV penetration (30-100% of peak load)
- Adding EV charging loads at residential buses
- Adding soft open points (SOP) replacing tie switches
- Adding voltage regulators and capacitor banks

**Recommended Use Case:**
- **Larger distribution system for DER integration studies.** Very common in TSG papers on DG allocation, capacity planning, and renewable hosting capacity.
- Suitable as a primary system when the contribution is on DER integration methodology.
- Pair with 33-bus for comparison or 123-bus for scalability.

---

### IEEE 123-Bus Distribution System

| Property | Value |
|----------|-------|
| Buses | 123 |
| Generators | 1 (substation) + optional DER |
| Loads | ~85 (spot and distributed) |
| Branches | ~118 (+ tie switches) |
| Base MVA | 10 |
| Voltage Levels | 4.16 kV, 0.48 kV |
| Topology | Radial with multiple laterals; supports unbalanced analysis |
| Source | IEEE PES Distribution System Analysis Subcommittee; OpenDSS models available from IEEE PES |
| Original Reference | W.H. Kersting, "Radial distribution test feeders," IEEE Trans. Power Syst., 1991 (updated). |

**Common Modifications:**
- Enabling three-phase unbalanced load flow
- Adding single-phase and two-phase laterals
- Adding rooftop PV at residential buses (per-phase)
- Adding voltage regulators with different tap settings per phase
- Adding switches for service restoration

**Recommended Use Case:**
- **Complex distribution system for unbalanced analysis.** The standard choice for TSG papers addressing three-phase unbalanced power flow, phase balancing, or asymmetrical DER impacts.
- Required for papers claiming general applicability to real distribution systems (which are inherently unbalanced).
- Supports OpenDSS integration for detailed secondary system modeling.

---

### PG&E 69-Bus System

| Property | Value |
|----------|-------|
| Buses | 69 |
| Generators | 1 (substation) |
| Loads | ~48 |
| Branches | ~71 (including tie lines) |
| Base MVA | 10 |
| Voltage Levels | 12.66 kV |
| Topology | Radial distribution feeder (based on PG&E practice) |
| Source | Matpower: `case69.m` (variant); Baran-Wu derived |
| Notes | Similar topology to IEEE 69-bus but with parameters from Pacific Gas and Electric practice |

**Common Modifications:**
- Similar to IEEE 69-bus modifications
- Often used with realistic PG&E load profiles from FERC Form 715 or utility data

**Recommended Use Case:**
- **Practical distribution feeder.** Used when a "realistic North American feeder" is needed.
- Less common than IEEE 69-bus but valued for having parameters grounded in utility practice.
- Good for papers comparing method performance across similar-sized but parameter-different feeders.

---

## Renewable Profile Sources (TSTE)

### Wind Power Profiles

| Source | Coverage | Resolution | Access |
|--------|----------|------------|--------|
| **NREL Wind Integration National Dataset (WIND) Toolkit** | Continental US | 5-min, 1-hour | https://www.nrel.gov/grid/wind-toolkit.html |
| **ENTSO-E Transparency Platform** | Europe | 15-min, 1-hour | https://transparency.entsoe.eu/ |
| **IESO (Ontario)** | Ontario, Canada | 5-min, 1-hour | http://www.ieso.ca/ |
| **Energinet** | Denmark | 15-min | https://www.energidataservice.dk/ |

**Recommended Usage:**
- For TSTE papers targeting wind integration: use NREL WIND Toolkit for US-based studies, ENTSO-E for European studies.
- Always cite the specific dataset version and time range used.
- Report the wind farm location (or region), capacity, and capacity factor.

### Solar Power Profiles

| Source | Coverage | Resolution | Access |
|--------|----------|------------|--------|
| **NREL National Solar Radiation Database (NSRDB)** | US | 30-min, 1-hour | https://nsrdb.nrel.gov/ |
| **NREL Solar Integration National Dataset (SIND) Toolkit** | US | 5-min | https://www.nrel.gov/grid/solar-toolkit.html |
| **PVGIS (EU JRC)** | Europe, Africa, Asia | 1-hour | https://re.jrc.ec.europa.eu/pvg_tools/ |
| **Open Power System Data** | Europe | 15-min, 1-hour | https://open-power-system-data.org/ |

**Recommended Usage:**
- For TSTE papers on solar integration: use NSRDB or SIND for US studies, PVGIS for European studies.
- Specify panel type (fixed, single-axis tracking, dual-axis), tilt, azimuth, and inverter loading ratio.
- Report capacity factor and annual energy yield for context.

### Load Profiles

| Source | Coverage | Resolution | Access |
|--------|----------|------------|--------|
| **NREL OpenEI Commercial/Residential Load Profiles** | US | 1-hour, 15-min | https://openei.org/ |
| **IEEE RTS-96 Load Data** | Reference system | 1-hour, weekly/seasonal | IEEE Reliability Test System |
| **ENTSO-E Load Data** | Europe | 15-min, 1-hour | https://transparency.entsoe.eu/ |
| **ERCOT Load Data** | Texas, US | 15-min | http://www.ercot.com/ |
| **PJM Load Data** | PJM territory, US | 1-hour | https://www.pjm.com/ |

**Recommended Usage:**
- Always use at least 8760-hour (1-year) profiles for renewable integration studies.
- Multi-year profiles (3-5 years) strengthen statistical robustness claims.
- Report peak load, average load, load factor, and peak-to-valley ratio.

---

## Baseline Software

### Power Flow / OPF Solvers

| Software | Language | License | Key Capabilities |
|----------|----------|---------|-----------------|
| **Matpower** | MATLAB | BSD-style (open source) | AC/DC OPF, continuation power flow, LP/MIP solvers via MIPS/MP-Opt-Model. Standard reference implementation. |
| **PYPOWER** | Python | BSD (open source) | Python port of Matpower. Good for integration with ML frameworks. |
| **Pandapower** | Python | BSD (open source) | Detailed distribution system modeling; OpenDSS integration; good for TSG papers. |
| **OpenDSS** | Delphi/COM | BSD (open source) | EPRI's distribution system simulator; three-phase unbalanced; time-series; IEEE 123-bus models. |
| **GridCal** | Python | LGPL (open source) | GUI-based; good for visualization; less commonly cited in TPWRS. |
| **PowerWorld** | C++ | Commercial | Strong for large-scale interactive analysis; good for demonstration but requires license. |
| **PSSE** | Fortran/C++ | Commercial (Siemens PTI) | Industry standard for transmission planning; commercial license required. |

### Optimization Solvers Commonly Referenced in PES Papers

| Solver | Type | License | Common Use |
|--------|------|---------|-----------|
| **Gurobi** | MIP/QP/QCP/MIQCP | Academic free | OPF, UC, expansion planning |
| **CPLEX** | MIP/QP/CP | Academic free | Similar to Gurobi; strong LP/MIP |
| **MOSEK** | Conic (SOCP/SDP) | Academic free | SOCP relaxation of OPF |
| **SCIP** | MIP | Academic free | Open-source alternative |
| **GLPK** | LP/MIP | GPL (open source) | Open-source LP/MIP |
| **IPOPT** | NLP | EPL (open source) | Interior-point NLP solver |
| **SCS** | Conic | MIT (open source) | First-order conic solver; good for large-scale |

### Recommended Solver Citation Convention

In TPWRS/TSG/TSTE papers, always report:
1. Solver name and version (e.g., "Gurobi 11.0")
2. Solver parameters used (e.g., "optimality tolerance = 1e-6", "MIP gap = 0.1%")
3. Hardware specifications (CPU model, RAM, cores used)
4. Computation time in seconds with system size
5. Whether warm-start or parallel solving was used

---

## Data Source URLs

### Test System Data

| Source | URL | Content |
|--------|-----|---------|
| Matpower | https://matpower.org/ | All IEEE test cases, Polish systems, NESTA archive |
| IEEE PES PSDP | https://site.ieee.org/psdp/ | Official IEEE test system data |
| NESTA (NICTA Energy System Test Case Archive) | https://github.com/xmheyes/nesta | Extended OPF test cases with multiple formulations |
| University of Washington Power Systems Archive | http://www2.ee.washington.edu/research/pstca/ | Classic IEEE test systems |
| IEEE PES Distribution Test Feeders | https://site.ieee.org/pes-testfeeders/ | IEEE 13/34/37/123/8500 node feeders |
| OpenDSS | https://www.epri.com/pages/sa/opendss | EPRI distribution simulator + test models |

### Renewable and Load Data

| Source | URL | Content |
|--------|-----|---------|
| NREL Wind Toolkit | https://www.nrel.gov/grid/wind-toolkit.html | US wind profiles, 5-min resolution |
| NREL Solar (NSRDB/SIND) | https://nsrdb.nrel.gov/ | US solar irradiance and PV output |
| ENTSO-E Transparency Platform | https://transparency.entsoe.eu/ | European load, generation, cross-border |
| OpenEI | https://openei.org/ | US load profiles, utility data |
| Open Power System Data | https://open-power-system-data.org/ | European power system datasets |
| NREL PVWatts | https://pvwatts.nrel.gov/ | PV production estimation |

### Software

| Source | URL |
|--------|-----|
| Matpower | https://matpower.org/ |
| Pandapower | https://www.pandapower.org/ |
| PYPOWER | https://github.com/rwl/PYPOWER |
| OpenDSS | https://www.epri.com/pages/sa/opendss |
| GridCal | https://gridcal.org/ |

---

## Selection Decision Guide

### For TPWRS Papers

```
Is this a methodology paper (OPF, UC, planning, etc.)?
  YES → Primary: IEEE 118-bus. Secondary: Polish 2746-bus or IEEE 300-bus.
  NO → continue

Is this a scalability / computational efficiency paper?
  YES → Primary: Polish 2746-bus or 3012-bus. Secondary: IEEE 118-bus.
  NO → continue

Is this a theoretical proof-of-concept with limited computational contribution?
  YES → Primary: IEEE 57-bus or 118-bus. Secondary: IEEE 300-bus.
  NO → continue

Is this a real-world case study?
  YES → Use actual system data (anonymized if needed). Include IEEE benchmark for comparison.
```

### For TSG Papers

```
Does the paper address balanced radial distribution?
  YES → Primary: IEEE 33-bus or 69-bus. Secondary: IEEE 123-bus.
  NO → continue

Does the paper address unbalanced three-phase systems?
  YES → Primary: IEEE 123-bus. Secondary: IEEE 33-bus (balanced case).
  NO → continue

Does the paper address DER integration / hosting capacity?
  YES → Primary: IEEE 69-bus or 123-bus. Secondary: PG&E 69-bus.
  NO → continue

Does the paper address microgrids?
  YES → Use the Pecan Street microgrid dataset or similar + IEEE 33/69-bus.
```

### For TSTE Papers

```
Is the renewable integration at transmission level?
  YES → IEEE 118-bus or 300-bus + NREL wind/solar profiles.
  NO → continue

Is the renewable integration at distribution level?
  YES → IEEE 33/69/123-bus + NREL solar profiles.
  NO → continue

Is this a forecasting paper?
  YES → Use NREL/ENTSO-E historical data. Report forecast horizons, seasons, weather conditions.
  NO → continue

Is this a planning/investment paper?
  YES → Use multi-year renewable profiles (3-5 years minimum). Include capacity expansion models.
```

### Minimum Validation Standard by Journal

| Journal | Minimum Systems | Recommended Systems |
|---------|----------------|--------------------|
| **TPWRS** | 1 medium (118-bus) + 1 large (300-bus or Polish) | 3+ systems of increasing scale |
| **TSG** | 1 distribution (33/69-bus) + 1 larger (123-bus) | 2-3 distribution systems + realistic data |
| **TSTE** | 1 power system + renewable profiles + sustainability metrics | Multi-year renewable data + emission analysis |

---

*Last verified: 2026-06-07. Matpower case file names and bus counts are based on Matpower 8.x. Always verify against the latest Matpower release.*
