[← Winter research overview](07-winter-methodology.md)

# 8. Numerical and Dynamical Validation

*Winter research plan based on methodological guidance from Ahmet Burak Yildirim.*

This stage establishes the numerical integration, whole-chain relaxation, and reaction-timescale benchmarks required for subsequent reactive simulations.

The parameter ranges below define the initial test plan. Production settings will be selected from the resulting stability and convergence measurements.

## Part I — Bead masses and MD timestep

### Initial test matrix

| Setting | Initial plan |
| --- | --- |
| Force field | Existing bonded parameters and WCA–IBI03 with attractive tail |
| Initial system | Equilibrated 16-chain × 16-TA bulk |
| Temperature before NVE | 300 K |
| Mass models | Original mapped masses and equal polymer-bead masses |
| Equal bead mass | Total TA repeat-unit mass divided by seven, approximately 29.5 g/mol |
| Reference timestep | 0.5 fs |
| Candidate timesteps | 1.0, 2.0, 3.0, and 4.0 fs |
| Independent replicas | Three per setting |
| Initial NVE screening | 50 ps |
| Extended validation | 500 ps to 1 ns for promising settings |

For each mass model, timestep comparisons will branch from matched initial coordinates and velocities. Every setting will cover the same physical duration.

The equal-mass model will first undergo thermal preparation at 300 K. Its relaxation dynamics will subsequently be characterized alongside the original-mass reference.

### Measurements

- Total-energy drift per bead per unit time.
- Maximum energy deviation and energy fluctuations.
- Temperature evolution.
- Bond, angle, and dihedral distributions.
- RDFs, radius of gyration, and end-to-end distance.
- Computational time per nanosecond.

If the stable range falls between tested values, intermediate timesteps will be added. For example, 1.5 fs will be tested when 1.0 and 2.0 fs give substantially different behavior.

### Selection criterion

The production timestep will be selected using energy conservation and agreement with the smaller-timestep structural reference. Replica variability will be used to assess the significance of observed differences.

The selected mass and timestep will then be carried into the relaxation measurements.

## Part II — Whole-chain relaxation and system size

### Chain-length comparison

The first comparison will keep the total number of TA units at 256.

| TA units per chain | Number of chains | Total polymer beads |
| ---: | ---: | ---: |
| 4 | 64 | 1,792 |
| 8 | 32 | 1,792 |
| 16 | 16 | 1,792 |
| 32 | 8 | 1,792 |

Simulations will use the same force field and temperature. Bulk preparation at 300 K and 1 atm will be followed by sampling under a documented, consistent ensemble protocol.

Each chain length will use three independently prepared replicas. An initial 2 ns sampling period will be extended toward 5–10 ns where substantial conformational memory remains.

### System-size comparison

At a fixed chain length of 16 TA units, systems containing 8, 16, and 32 chains will be compared.

This comparison will assess whether box size and the number of independently sampled chains affect the measured relaxation.

### Measurements

The main whole-chain observable is the end-to-end vector autocorrelation:

```math
C_R(t)=\frac{\left\langle \mathbf{R}_{ee}(t_0+t)\cdot\mathbf{R}_{ee}(t_0)\right\rangle}{\left\langle R_{ee}^{2}(t_0)\right\rangle}
```

Averages will include multiple chains, time origins, and independent replicas. Chain coordinates will be reconstructed consistently across periodic boundaries.

Additional measurements will include end-to-end distance fluctuations, radius of gyration, and mean-squared displacement.

Relaxation times will be estimated from adequately sampled correlation decays. When a correlation retains substantial memory throughout the trajectory, the accessible time range and remaining correlation will be reported.

### Planned output

A whole-chain relaxation benchmark as a function of chain length, system size, mass model, and selected timestep.

## Part III — Reaction timescales and kinetic implementation

### Initial rate comparison

The following trial rates provide a logarithmic screening range.

| Per-candidate trial rate (ps⁻¹) | Mean waiting time for a continuously eligible candidate |
| ---: | ---: |
| 0.20 | 5 ps |
| 0.02 | 50 ps |
| 0.01 | 100 ps |
| 0.001 | 1 ns |
| 0.0001 | 10 ns |

Actual reaction waiting times will also depend on candidate availability, energetic acceptance, and competition with other events.

The rate range will be refined using the measured chain-relaxation times and available chemical-kinetics evidence.

### Reaction-check interval

The initial comparison will use physical check intervals of 0.025, 0.010, 0.005, and 0.0025 ps where compatible with the selected MD timestep.

Each interval will correspond to an integer number of MD steps. The actual interval will be recorded for every simulation.

Measurements will include candidate exposure, attempted and accepted events, ring-size distributions, cyclic occupancy, and chain-size distributions.

### Small-system validation

Following Ahmet’s proposed kinetic implementation, individual reaction rules will first be tested in small systems.

The validation will examine:

- Forward and reverse topology changes under consistent coordinate conventions.
- Energy changes and reaction acceptance.
- New-bond geometry near the equilibrium bond length.
- Event handling as the candidate set changes.
- Dependence on the MD timestep and reaction-check interval.
- Reversible carboxyl association and Fe–carboxylate coordination.

Coordination analysis will distinguish individual contact lifetimes from the persistence of bridges between chains.

### Planned output

A documented numerical and kinetic reference for the conformational mechanism study, followed by a physically informed parameter range for longer reactive simulations.

[Next: Conformational mechanisms proposed by Kaibo Xu →](09-conformational-mechanisms.md)
