[← Winter research overview](07-winter-methodology.md)

# 9. Conformational Mechanisms Proposed by Kaibo Xu

*Initial hypotheses proposed by Kaibo Xu for winter-break investigation.*

This study examines how local bending, conformational history, segment length, and environmental constraints influence poly(TA) ring–chain dynamics.

The hypotheses and schematic pathways remain to be validated in the present poly(TA) system. Numerical settings will follow the benchmarks established in Stage 8.

## Part I — Post-opening conformational relaxation

![Proposed conformational outcomes after TA ring opening](../figures/post-opening-hypothesis.png)

*Proposed by Kaibo Xu. The illustrated conformations and force regimes define hypotheses for controlled trajectory comparisons.*

### Hypothesis

An opened ring may temporarily retain its original bent geometry. Conformational relaxation can then compete with reclosure and subsequent exchange with another chain.

### Initial test matrix

| Variable | Initial comparison |
| --- | --- |
| Temperature | 300 K |
| Segment size | 1, 2, 4, and 8 TA units, subject to available starting structures |
| Environment | Isolated segment and bulk polymer |
| Starting configurations | Multiple independently sampled ring conformations |
| Pilot sampling | Five velocity seeds per selected starting configuration |
| Observation period | First 200 ps following opening |
| Extension | Up to 1 ns where conformational memory persists |
| Reaction treatment | Fixed-topology and reactive branches from matched post-opening configurations |

The observation clock will start immediately after the opening preparation. The coordinates at that point and any local relaxation introduced by the reaction algorithm will be recorded.

### Measurements

- Sulfur separation, rAB(t).
- Local bending, χ(t).
- Segment extension and radius of gyration.
- Return to the reaction-accessible region.
- Time to reclosure.
- Time to subsequent interchain exchange.
- Persistence of the resulting interchain association.

The fixed-topology branch will measure spontaneous conformational evolution. The reactive branch will measure competing reaction outcomes from the same initial geometry.

### History-dependent comparison

Configurations reached immediately after opening will be compared with configurations reached during refolding.

Samples will be matched by segment size and sulfur separation, with initial distance bins of 0.25 Å and χ bins of 0.1. Bin widths will be adjusted according to statistical support.

Differences in subsequent relaxation or reaction probability will assess whether these coordinates capture the relevant conformational memory.

## Part II — Local bending, tethering, and confinement

![Local geometry, cleavage preparations, and confinement](../figures/local-conformation-and-cleavage.png)

*Controlled preparations proposed by Kaibo Xu. Local geometry and displacement from the surrounding environment are measured separately.*

### Local bending coordinate

The normalized local coordinate is

```math
\chi=\frac{\theta-\theta_{\mathrm{folded}}}{\theta_{\mathrm{extended}}-\theta_{\mathrm{folded}}}
```

Reference angles will be determined from documented folded and extended configurations. Raw angles will be retained alongside χ for interpretation.

### Controlled connectivity comparison

For the same selected repeat unit or segment, the initial comparison will include:

1. Intact local backbone.
2. One flanking S–S link cleaved.
3. Both flanking S–S links cleaved.

Each preparation will use matched starting coordinates and multiple velocity seeds. Analysis will compare isolated and bulk environments.

These controlled preparations will be assessed against the structures produced by the actual exchange algorithm.

### Measurements

The analysis will track χ(t), sulfur separation, and center-of-mass displacement relative to the initial local environment.

Local crowding will initially be measured using neighboring beads within 5, 6, and 8 Å of the selected segment. Directly bonded neighbors will be excluded, and same-chain and other-chain contacts will be counted separately.

The cutoff comparison will test the sensitivity of any apparent crowding dependence.

### Local segment relaxation

From the fixed-topology trajectories, segments containing 1, 2, 4, 8, and 16 TA units will be analyzed where the parent-chain length permits.

Segment-vector and segment-distance correlations will establish the local timescales relevant to bending and reclosure. These measurements connect the whole-chain benchmark in Stage 8 to the spatial scale of each candidate reaction.

## Part III — Segment length and first ring closure

![Segment length and geometry for first ring closure](../figures/segment-length-and-first-closure.png)

*Proposed by Kaibo Xu. The reactive segment can contain one TA unit, an oligomer, or a longer chain segment.*

### Hypothesis

Ring formation depends on the competition between end encounter, local bending and torsion, reaction geometry, and the energetic cost of closure.

### Initial comparison

Segments containing 1, 2, 4, and 8 TA units will form the first screening set. A 16-unit segment will be added when the smaller systems provide adequate contact statistics.

For each length, fixed-topology trajectories will first characterize sulfur encounters. Reactive branches will then measure first closure under a common, documented reaction rule.

Distances of 3.0, 3.5, and 4.0 Å will initially be used as analysis thresholds for contact accessibility. The kinetic rule will separately specify the geometry required to form a new bond.

### Measurements

- First-contact time and contact duration.
- Terminal sulfur orientation at comparable separations.
- Local χ and overall segment extension.
- Number of eligible candidates, attempts, and accepted closures.
- First-closure time and subsequent ring lifetime.
- Bond, angle, dihedral, and nonbonded energy changes.

Trajectories with no closure during observation will retain their observation times in the analysis.

The first-contact and first-closure distributions will help identify the relative contributions of conformational search and reaction acceptance.

## Part IV — Bending recovery and attractive interactions

### Hypothesis

Conformational restoring forces, effective attraction, thermal fluctuations, and local constraints may produce folded, partially extended, or more extended configurations.

### Initial tests

The existing force field will first be used to measure joint distributions of sulfur separation and χ.

Where sampling is sufficient, the analysis will estimate

```math
F(r_{AB},\chi)=-k_{\mathrm B}T\ln P(r_{AB},\chi)+C
```

The coordinate definitions and histogram measure will be documented. Equilibrium free-energy estimates will use stationary, adequately sampled trajectories.

A controlled sensitivity study may subsequently scale selected bending terms by 0.5, 1.0, and 2.0 while retaining the remaining model settings. These modified models will quantify how bending stiffness influences contact accessibility, relaxation, and closure.

Any attraction sensitivity test will specify the existing interaction being varied and assess its effect on bulk structure and density.

### Validation targets

- Reproducible conformational populations and residence times.
- Dependence on segment length and local crowding.
- Prediction of reclosure and exchange outcomes in independent trajectories.
- Consistency across accepted numerical settings.

These results will determine whether a reduced conformational or intermediate-state model improves the description of ring–chain dynamics.

## Relation to previous work

Reversible-network theory describes repeated reassociation with an original partner before successful partner exchange [1]. Non-Markovian polymer-reaction theory connects reaction kinetics to chain conformational dynamics [2].

Semiflexible-chain studies demonstrate competition between bending costs and conformational search during loop formation [3]. Flexible-chain simulations also show that attractive interactions and solvent conditions influence closure times [4].

The present hypotheses apply these broader questions to the specific poly(TA) geometry, local χ coordinate, cleavage preparations, and bulk environment. Their quantitative predictions will be tested during the winter investigation.

## References

1. Stukalin, E. B., et al. “Self-Healing of Unentangled Polymer Networks with Reversible Bonds.” Macromolecules 46, 7525–7541 (2013). https://doi.org/10.1021/ma401111n

2. Guérin, T., Bénichou, O., and Voituriez, R. “Non-Markovian polymer reaction kinetics.” Nature Chemistry 4, 568–573 (2012). https://doi.org/10.1038/nchem.1378

3. Santo, K. P., and Sebastian, K. L. “Dynamics of loop formation in a semiflexible polymer.” Physical Review E 80, 061801 (2009). https://doi.org/10.1103/PhysRevE.80.061801

4. Toan, N. M., et al. “Kinetics of Loop Formation in Polymer Chains.” Journal of Physical Chemistry B 112, 6094–6106 (2008). https://doi.org/10.1021/jp076510y
