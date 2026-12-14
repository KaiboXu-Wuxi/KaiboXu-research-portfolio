[← Poly(TA) project](../README.md)

# 6. Preliminary MD–KMC Simulations

I developed an external Python MD–KMC prototype to couple molecular motion with stochastic changes in disulfide connectivity. The simulations establish a preliminary reference for subsequent validation of reaction energetics and timescales.

## Reaction sampling

After each MD segment, the program identifies eligible candidates from sulfur identities, distances, and current connectivity. Each candidate has an assigned trial rate. Their sum determines the probability of selecting an event during the reaction-check interval, and individual candidates are sampled in proportion to their rates.

The prototype permits at most one event per check. After a topology update, local minimization prepares the structure for the next MD segment.

Three observed outcomes are interchain exchange, intrachain ring closure, and ring opening.

## Reaction-rate sensitivity

An initial study pooled three 20 ps replicas per condition. The baseline assigned each eligible candidate a trial rate of 0.20 ps⁻¹.

| Condition | Interchain exchanges | Ring closures | Ring openings | Mean cyclic TA fraction |
| --- | ---: | ---: | ---: | ---: |
| Equal-rate baseline | 98 | 51 | 20 | 5.37% |
| Closure rate halved | 103 | 34 | 8 | 5.79% |
| Opening rate doubled | 88 | 67 | 36 | 5.07% |

The sampled event counts respond to the assigned rates. Cyclic occupancy also depends on ring size and persistence. For example, a 15-unit ring that formed at 0.30 ps and survived through the remainder of one 20 ps trajectory contributed approximately 5.77 percentage points to that trajectory’s average cyclic TA fraction.

These trial rates serve as exploratory model parameters. Physical calibration is part of the winter research plan.

## Preliminary mechanical comparison

I compared interchain-exchange-only simulations with simulations that additionally allowed ring closure and opening, using paired positive and negative 1% volume-preserving strains.

Allowing ring–chain conversion increased the pooled reaction count from 1,024 to 1,587. The corresponding stress differences changed direction across the three replicas, limiting the mechanical interpretation.

This motivates independent measurements of chain relaxation and tests of longer chains and longer-lived interchain constraints.

## Exploratory Fe(III) coordination

I introduced three Fe(III) ions and nine carboxylate sites into a 256-TA system. An interchain bridge was identified when one Fe ion simultaneously contacted carboxylates on at least two chains within 3.5 Å.

The preliminary fixed-topology runs produced strongly replica-dependent bridging. Simulations with attractive Fe–carboxylate interactions also showed higher cyclic occupancy than their repulsive controls. The variability in bridging and the provisional interaction potential motivate further tests of coordination energy, contact lifetime, and bridge lifetime.

## Numerical sensitivity

Initial fixed-topology NVE tests covered 0.5–2.0 fs using the original bead masses. All runs completed, while energy deviations increased with timestep.

A reactive comparison at a fixed 0.025 ps reaction-check interval pooled two batches of three replicas over 10–50 ps.

| Reaction outcome | 0.5 fs | 1.0 fs |
| --- | ---: | ---: |
| Interchain exchange | 352 | 368 |
| Ring closure | 216 | 185 |
| Ring opening | 107 | 98 |
| Single-unit ring closure | 148 | 119 |

Most of the closure difference came from single-unit rings. Quantitative comparisons currently use the 0.5 fs baseline while timestep, candidate sampling, and reaction-check dependence undergo further validation.

[Next: Winter methodology and validation →](07-winter-methodology.md)
