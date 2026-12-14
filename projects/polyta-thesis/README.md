[← Portfolio home](../../README.md)

# Conformationally Mediated Ring–Chain Dynamics in Poly(TA)

*Master’s thesis in progress · Northwestern University · Shull Group*

I use coarse-grained molecular dynamics and kinetic Monte Carlo to study how reversible disulfide exchange, conformational relaxation, and interchain associations affect poly(thioctic acid), or poly(TA).

I developed the seven-bead force field, validated bonded geometry and bulk nonbonded interactions, and constructed multichain systems. A Python MD–KMC prototype now supports interchain exchange, ring closure, and ring opening. Preliminary studies examine reaction statistics, stress relaxation, numerical sensitivity, and Fe(III)-mediated bridging.

## Research workflow

| Stage | Main content | Status |
| --- | --- | --- |
| [0. Material system](workflow/00-material-system.md) | TA chemistry, supramolecular interactions, and research questions | Background |
| [1. Closed-ring monomer](workflow/01-closed-ring-monomer.md) | Seven-bead mapping, bonded potentials, and atomistic–CG comparisons | Baseline established |
| [2. Open repeat unit and oligomer junction](workflow/02-open-repeat-and-junction.md) | Open-repeat fitting, equilibrium junction reference, and oligomer transferability | Baseline established |
| [3. Bulk nonbonded force field](workflow/03-nonbonded-force-field.md) | WCA- and LJ-based IBI, RDF agreement, and NPT density | Working force field selected |
| [4. Linear chains and bulk relaxation](workflow/04-linear-chains-and-bulk.md) | Chain construction, packing, density, and conformational relaxation | Initial bulk characterization completed |
| [5. Transient contacts and mechanical baseline](workflow/05-contacts-and-mechanical-baseline.md) | Site contacts, chain-pair associations, and fixed-topology stress relaxation | Baseline established |
| [6. Preliminary MD–KMC simulations](workflow/06-reactive-network-roadmap.md) | Ring–chain reactions, rate sensitivity, mechanical comparisons, Fe bridging, and timestep screening | Preliminary studies completed |
| [7. Winter research overview](workflow/07-winter-methodology.md) | Overall winter plan, methodological priorities, and proposed conformational mechanisms | Winter research overview |
| [8. Numerical and dynamical validation](workflow/08-methodological-validation.md) | Timestep and bead-mass tests, whole-chain relaxation, and reaction-timescale validation following Ahmet Burak Yildirim’s guidance | Planned methodology and benchmarks |
| [9. Conformational mechanisms](workflow/09-conformational-mechanisms.md) | Hypotheses proposed by Kaibo Xu concerning post-opening relaxation, local confinement, segment-length-dependent closure, and bending–attraction competition | Initial hypotheses awaiting winter validation |

## Current model and findings

The working force field combines the bonded oligomer parameters with WCA + IBI03 and an attractive tail. Its nonbonded calibration system reached a mean NPT density of 1.208 g/cm³ at 300 K and 1 atm, compared with an atomistic reference of 1.201 g/cm³.

The linear-chain bulk contains 16 chains of 16 TA units. Chain-pair associations persist longer than individual carboxyl contacts, while chain conformations relax more slowly than bulk density.

Reactive simulations demonstrate ring opening, closure, and interchain exchange. Reaction counts depend on the assigned rates and reaction-check interval. Ring size and lifetime also affect the time-averaged cyclic population.

Preliminary mechanical comparisons show substantial replica variability. Exploratory Fe-containing simulations produce interchain bridges, motivating further validation of coordination energetics and lifetimes.

## Winter research direction

Following methodological guidance from Ahmet Burak Yildirim, I will first validate the MD timestep, characterize fixed-topology relaxation, and establish the relevant reaction timescales.

Building on these benchmarks, I will test whether conformational memory, segment length, bending, and local crowding help explain ring closure and reopening. The resulting analysis will guide further development of the MD–KMC framework and the Fe(III)-containing comparison.

*Progress summarized through December 2026. Proposed mechanisms and winter tasks are identified on their respective pages.*
