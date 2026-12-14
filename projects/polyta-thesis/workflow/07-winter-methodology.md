[← Poly(TA) project](../README.md)

# 7. Winter Methodology and Validation

*Winter research plan · Methodological guidance from Ahmet Burak Yildirim*

The winter work establishes numerical and dynamical benchmarks for interpreting reactive poly(TA) simulations. The three primary tasks are timestep validation, fixed-topology chain relaxation, and reaction-timescale calibration.

## Part I — Equal-mass timestep validation

I will compare the original bead masses with an approximately uniform mass of 29.5 g/mol per bead. Fixed-topology simulations will test candidate timesteps from 1 to 4 fs against the smaller-timestep reference.

NVE screening will quantify energy drift, fluctuations, and temperature stability. Subsequent validation will compare bond, angle, and torsion distributions, RDFs, and chain dimensions over equal physical simulation times.

The selected mass and timestep must also support consistent dynamical measurements. Changing the masses therefore requires renewed characterization of chain relaxation.

**Planned output:** a validated production timestep and an assessment of its computational benefit and dynamical effects.

## Part II — Chain and segment relaxation

I will measure fixed-topology relaxation across several chain lengths and examine system-size effects separately.

The main observables are:

- End-to-end vector autocorrelation.
- End-to-end distance fluctuations.
- Radius of gyration and chain-size distributions.
- Local segment autocorrelation.
- Mean-squared displacement.

Comparing vector and distance correlations will distinguish changes in chain orientation from changes in extension. Segment-level measurements will provide the local relaxation times relevant to ring closure.

Relaxation times will be extracted from sufficiently decayed correlations, with sampling limits reported when a trajectory retains substantial memory.

**Planned output:** chain- and segment-relaxation times as functions of molecular size.

## Part III — Reaction timescales and MD–KMC coupling

I will compare the timescales of S–S exchange, ring closure and opening, carboxyl association, Fe–carboxylate coordination, and chain relaxation.

Rate sweeps will be combined with reaction-check interval tests. Analysis will distinguish candidate availability, trial events, accepted events, and the resulting ring and chain populations.

For ring opening and closure, I will examine paired forward and reverse changes under consistent local geometry and sampling conventions. Conformation-dependent outcomes will be analyzed alongside the underlying trial and acceptance rules.

**Planned output:** a justified range of kinetic parameters and a documented relationship between reaction and conformational timescales.

## Subsequent implementation

Ahmet’s proposed LAMMPS kinetic implementation will be tested in small systems before larger reactive simulations. The planned developments include energy-dependent acceptance, formation of new bonds near their equilibrium lengths, and event handling that updates eligibility after topology changes.

Reversible carboxyl association and Fe–carboxylate coordination will be assessed through both individual contact lifetimes and interchain bridge persistence.

## Connection to the mechanism study

## Part IV — Conformational Mechanisms Proposed by Kaibo Xu

*Initial hypotheses developed by Kaibo Xu for validation during winter break.*

I developed the following hypotheses while considering how local conformation, backbone connectivity, and surrounding chains influence ring–chain conversion in poly(TA). They extend the winter methodology in Parts I–III into a study of the conformational processes preceding and following S–S reactions.

Related concepts have been investigated in other polymer models, including repeated rebinding, conformational memory, and stiffness-dependent cyclization. The specific pathways illustrated below remain to be validated in the present poly(TA) system.

### 4.1 — Conformational outcomes after ring opening

![Proposed conformational outcomes after TA ring opening](../figures/post-opening-hypothesis.png)

*Figure IV.1. Initial hypothesis proposed by Kaibo Xu. Following ring opening, a segment may retain a bent geometry, reclose, or evolve toward partially or further extended conformations. The illustrated force parameter and thresholds represent proposed regimes whose definitions and values require validation.*

I propose that a newly opened segment can retain conformational memory of its closed state. Its subsequent relaxation may compete with reclosure and exchange with an external partner.

During winter break, I will track sulfur separation, segment extension, and the time elapsed since opening. Fixed-topology trajectories will characterize relaxation, while reactive branches will measure competing reaction outcomes. Comparing recently opened and refolding configurations at similar sulfur separation will test whether reaction history contributes information beyond the instantaneous distance.

Reversible-network theory already describes repeated returns to an original bonding partner before partner exchange [1]. Non-Markovian polymer-reaction theory also shows that reaction kinetics depend on chain conformational dynamics [2]. My proposed study examines these connections for poly(TA) ring opening, subsequent conformational evolution, and competing S–S reaction pathways.

### 4.2 — Local relaxation, covalent tethering, and confinement

![Local conformation, cleavage controls, and confinement in poly(TA)](../figures/local-conformation-and-cleavage.png)

*Figure IV.2. Proposed controlled comparisons of local geometry and backbone connectivity. One-sided and two-sided cleavage preparations test the effects of covalent tethering. The dashed region represents hypothesized confinement by surrounding chains.*

I propose that local conformational relaxation and departure from the surrounding molecular environment can occur on different timescales.

The local bending coordinate χ describes the angle between the two sulfur-containing arms relative to folded and extended reference geometries. I will measure χ(t) together with sulfur separation and center-of-mass displacement. Comparisons will include isolated and bulk environments, different initial conformations, and controlled one-sided and two-sided cleavage preparations.

These preparations will help identify how remaining covalent connections and local crowding affect motion. Their relevance to the reactive model will be evaluated against configurations generated by actual S–S exchange events.

The polymer models in references [1] and [2] provide precedents for spatially correlated motion and conformational effects on reaction kinetics. The proposed χ coordinate, cleavage comparisons, and confinement measurements define the specific tests for this poly(TA) study.

### 4.3 — Segment length and first ring closure

![Segment length and geometry for first ring closure in poly(TA)](../figures/segment-length-and-first-closure.png)

*Figure IV.3. Proposed extension from one TA unit to an oligomer or longer chain segment. End-to-end sulfur separation and terminal orientation are measured alongside local bending at selected repeat units.*

I will investigate how the length of a reactive segment affects its first contact, first ring closure, and subsequent ring lifetime.

For each segment length, fixed-topology MD will characterize contact accessibility and contact duration. Reactive simulations will then measure closure attempts, acceptance, and first-closure times. Comparing these quantities will help identify contributions from conformational search, local strain, and reaction kinetics.

Previous semiflexible-chain theory predicts competition between the bending cost of short loops and the conformational search required by longer chains [3]. Simulations of flexible chains also show that intrachain attractions and solvent conditions can strongly influence closure times [4].

My proposed extension examines these effects using the poly(TA) force field, explicit sulfur-site geometry, local χ measurements, and the surrounding polymer environment. The dependence of closure on segment length will be determined from the simulations.

### 4.4 — Bending recovery and attractive interactions

The three schematics motivate a further hypothesis that conformational restoring forces, effective attraction, thermal fluctuations, and environmental constraints jointly influence extension and reclosure.

I will first quantify these contributions using the existing force field. Conditional distributions and trajectory statistics will be used to assess whether folded or partially extended configurations have reproducible populations and residence times.

The planned comparisons will test whether a reduced description based on sulfur separation, χ, segment length, and local packing can predict subsequent relaxation or reaction outcomes. Any additional interaction or kinetic term will require independent validation and an assessment of contributions already represented by the force field.

### Expected winter outcomes

- Quantify conformational memory following ring opening.
- Compare local bending relaxation with spatial departure from the surrounding chains.
- Determine how segment length affects first contact and first closure.
- Test the predictive value of conformation and history at comparable sulfur separations.
- Assess whether intermediate conformations require an explicit kinetic description.

These results will determine which elements of the proposed mechanisms are supported and how the MD–KMC model should be refined.

### Related literature

1. Stukalin, E. B., Cai, L.-H., Kumar, N. A., Leibler, L., and Rubinstein, M. “Self-Healing of Unentangled Polymer Networks with Reversible Bonds.” *Macromolecules* **46**, 7525–7541 (2013). https://doi.org/10.1021/ma401111n

2. Guérin, T., Bénichou, O., and Voituriez, R. “Non-Markovian polymer reaction kinetics.” *Nature Chemistry* **4**, 568–573 (2012). https://doi.org/10.1038/nchem.1378

3. Santo, K. P., and Sebastian, K. L. “Dynamics of loop formation in a semiflexible polymer.” *Physical Review E* **80**, 061801 (2009). https://doi.org/10.1103/PhysRevE.80.061801

4. Toan, N. M., Morrison, G., Hyeon, C., and Thirumalai, D. “Kinetics of Loop Formation in Polymer Chains.” *The Journal of Physical Chemistry B* **112**, 6094–6106 (2008). https://doi.org/10.1021/jp076510y

## Detailed research plans

- [Stage 8 — Numerical and dynamical validation](08-methodological-validation.md), based on Ahmet Burak Yildirim’s methodological guidance.
- [Stage 9 — Conformational mechanisms](09-conformational-mechanisms.md), hypotheses and controlled tests proposed by Kaibo Xu.
