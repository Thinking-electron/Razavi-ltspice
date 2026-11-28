# Razavi Microelectronics — LTspice Solutions

LTspice simulations of the end-of-chapter SPICE problems in
**B. Razavi, *Fundamentals of Microelectronics*, 2nd ed.**

Each problem compares hand analysis with simulation and discusses where and why they differ.

## Repository structure

```
lib/razavi.lib      Device models and op-amp subcircuit used across chapters
chXX-topic/         One folder per chapter
  pX.YY-name/       One folder per problem (.asc, plots, README)
```

Include the library from any schematic with:

```spice
.include ../../lib/razavi.lib
```

## Device models by chapter

| Chapter | Topic | Models / setup |
|---|---|---|
| 2, 3 | Diodes | `RZFOMdiode` |
| 4, 5 | Bipolar amplifiers | `RZFOMnpn`, `RZFOMpnp` |
| 6, 7, 10 | MOS amplifiers | MOSFET parameters are given per problem |
| 8 | Op amp as a black box | Ideal op amp modeled as a voltage-controlled voltage source (VCVS) |
| 11 | Frequency response | BJT models with base charge storage (`TF = 20p`) |
| 12, 14 | Feedback, output stages | Same BJT models; MOSFET parameters vary by problem |
| 13 | Oscillators | Transistor-level circuits with initial conditions for startup |
| 15 | Analog filters | Op-amp nonidealities as a subcircuit; component tolerances via `.param` |

### Diode (Ch. 2–3)
```spice
.model RZFOMdiode D(IS=5e-16)
```

### BJT (Ch. 4–5)
```spice
.model RZFOMnpn NPN(IS=5e-16 BF=100 VAF=5)
.model RZFOMpnp PNP(IS=8e-16 BF=50  VAF=3.5)
```

### BJT with base charge storage (Ch. 11)
From Chapter 11, frequency effects are included. The parameter
τ<sub>F</sub> = C<sub>b</sub>/g<sub>m</sub> models the charge stored in the base,
which appears as a diffusion capacitance C<sub>b</sub> = τ<sub>F</sub>g<sub>m</sub> between base and emitter.
```spice
.model RZFOMnpn_tf NPN(IS=5e-16 BF=100 VAF=5   TF=20p)
.model RZFOMpnp_tf PNP(IS=8e-16 BF=50  VAF=3.5 TF=20p)
```

## Simulation notes

**Chapter 8 — Op amp.** The op amp is modeled as a VCVS with finite gain A.
Output resistance, when required, is added as a series resistor.

**Chapter 13 — Oscillators.** A symmetric oscillator can stay at its unstable
equilibrium in simulation, so the symmetry is broken by initializing one node
near 0 or V<sub>DD</sub> with `.ic`. The design variable is swept with `.step`,
the transient simulation runs until steady state, and frequency, amplitude,
and phase are extracted with `.meas`.

**Chapter 15 — Filters.** Op-amp nonidealities (gain, output resistance,
single pole) are modeled with a parameterized subcircuit. Component
tolerances are modeled with a `.param` scale factor swept by `.step`.

## Reference
B. Razavi, *Fundamentals of Microelectronics*, 2nd ed., Wiley, 2014.
Problem statements and figures are not reproduced here; see the textbook.