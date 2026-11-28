# Discussion: phasors, degeneration and r_o in Problem 5.91

The hand analysis in the [README](README.md) gives C1 ≈ 0.52 nF, C2 ≈ 3.6 nF and Z_in ≈ 2.16 kΩ − j0.43 kΩ at 10 MHz. The SPICE model of the same circuit gives 0.54 nF, 3.28 nF and 2.16 kΩ − j0.35 kΩ. Each gap traces back to one of three things:

1. **Phasor magnitudes.** Reactances of the same sign add directly; only orthogonal parts add in quadrature.
2. **r_o in a degenerated stage.** It weakens the emitter degeneration, which the textbook formula ignores.
3. **Coupling between the parts.** Each capacitor was chosen assuming the other one was ideal.

**Method.** Numbers marked LTspice come from the runs in the README. All other numbers come from the SPICE device equations (Gummel–Poon with only I_S, β_F and V_AF set), linearized at the LTspice operating point and solved as a nodal AC analysis of the full circuit. This calculation reproduces every logged point of the two LTspice R_s sweeps to within 0.00002 dB.

Small-signal parameters at the bias point (I_C = 1.1716 mA):

| g_m | r_π | r_o | β (AC) |
|---|---|---|---|
| 45.06 mS ¹ | 2.208 kΩ | 4.268 kΩ | 99.5 |

## 1. Phasors: quadrature, and when it fails

**C1 (part b).** With the emitter grounded, the base sees a real R_in = R_B ∥ r_π = 2.16 kΩ, and C1 contributes a purely imaginary impedance. Their magnitudes add in quadrature:

| Assumption | Condition | C1 |
|---|---|---|
| Like resistors: R/(R + X) = 0.99 | ωR_inC1 = 99 | 7.29 nF |
| Phasors: R/√(R² + X²) = 0.99 | ωR_inC1 = 7.02 | 0.52 nF |
| Full circuit, C2 = 1 µF | — | **0.54 nF** |

The last row differs because even C2 = 1 µF is not a perfect ground at 1 MHz. Its impedance, −j0.16 Ω, is reflected into the base multiplied by about 82 (see section 2), which gives **−j13 Ω**. That has the same sign as C1's own reactance (−j318 Ω for 0.5 nF), so the two add **directly**, not in quadrature. C1 must therefore be about 4% larger. With 0.5 nF, |V_P/V_in| = 0.989.

## 2. Gain of a degenerated CE stage with r_o

Write KCL at the collector and the emitter, with r_o between collector and emitter and Z_E from emitter to ground. Eliminating v_e gives, with $Z_E' = Z_E \parallel r_\pi$:

$$\frac{V_{out}}{V_b} = -\frac{R_C\left[g_m r_o - (1 + g_m r_o)\,\dfrac{Z_E}{Z_E + r_\pi}\right]}{R_C + \underbrace{r_o\,(1 + g_m Z_E') + Z_E'}_{R_{out}}}$$

The denominator is R_C plus Razavi's output resistance of a degenerated transistor.
- **Z_E → 0** gives −g_m(R_C ∥ r_o).
- **r_o → ∞** gives −g_m R_C / [1 + (1 + 1/β) g_m Z_E], which is the README result.

The derivation uses only KCL, KVL and V = Z·I, and these hold for phasors in any linear time-invariant circuit in sinusoidal steady state. Nowhere does it require Z_E to be real, so R_E can be replaced by $Z_E = R_E \parallel 1/(j\omega C_2)$. Evaluated at 0.1, 1, 10 and 100 MHz, the formula matches the full nodal model to five significant digits.

**Physical picture.** The current source g_m·v_π and r_o form a local loop from collector to emitter. Signal current that circulates in this loop never reaches Z_E. Only the part that leaves through R_C returns to ground through Z_E, and that fraction is about $r_o/(r_o + R_C) = 0.81$. For |Z_E| ≪ r_π and β ≫ 1:

$$A_v \approx \frac{-g_m (R_C \parallel r_o)}{1 + g_m Z_E \cdot \dfrac{r_o}{r_o + R_C}}, \qquad Z_b \approx r_\pi + Z_E\left[1 + \beta\,\frac{r_o}{r_o + R_C}\right]$$

So r_o weakens both the degeneration of the gain and the impedance reflected into the base, by about 19% here. At 10 MHz with C2 = 3.6 nF, the second formula gives Z_in = 2164 − j345 Ω, against 2164.5 − j345.3 Ω from the full model. The textbook factor (β + 1) would give −j425 Ω.

## 3. Choosing C2: which approximation matters

The C2 that puts the 10 MHz gain exactly 2% below its maximum, under progressively fuller models:

| Model used for the 2% condition | C2 |
|---|---|
| Hand: −g_m R_C / [1 + (1 + 1/β) g_m Z_E], with Z_E = 1/(jωC2) | 3.59 nF |
| + R_E in parallel with C2 | 3.74 nF |
| + r_o (Z_E a pure capacitor) | 2.91 nF |
| + both R_E and r_o | 3.06 nF |
| + C1 and R_B at the input (full circuit, V_out/V_in) | **3.28 nF** |

- **R_E:** $Z_E = R_E \parallel 1/(j\omega C_2)$ has a real part of only about 0.04 Ω. That part is in phase with the "1" in the denominator, so it adds directly, and at a 2% tolerance that matters.
- **r_o:** the largest correction, −19%, from the local loop in section 2.
- **C1:** V_out/V_in includes the C1–Z_in divider. Z_in becomes more capacitive as C2 shrinks, so the divider loses a little more and C2 must be slightly larger.

**The hand estimate mixed approximations.** Its reference, the maximum gain g_m(R_C ∥ r_o) = 36.5, includes r_o, but its degeneration term does not. Each approximation is reasonable on its own; combining them inconsistently gives a C2 about 10% too large. With 3.6 nF the drop is 1.7%, which still meets the specification.

¹ **The size of the effects.** In SPICE's model the Early effect enters through V_BC, as base-width modulation by the collector–base junction:

$$i_c = \frac{I_C}{V_T}\,v_{be} + \frac{v_{cb}}{r_o} = \left(\frac{I_C}{V_T} - \frac{1}{r_o}\right) v_{be} + \frac{v_{ce}}{r_o}$$

So the hybrid-π g_m, with r_o placed between collector and emitter, is 45.06 mS rather than I_C/V_T = 45.30 mS. The maximum gain is then 36.51 rather than 36.70. Against 36.51, the LTspice gain for 3.6 nF (35.87) is **1.7%** below the maximum and passes. Against 36.70, it would be **2.3%** below and fail. With a 2% specification, a 0.5% modeling choice changes the conclusion.

## 4. Input impedance and the half-voltage method

At 10 MHz with C2 = 3.6 nF: **Z_in = 2164.5 − j345.3 Ω**, so |Z_in| = 2.19 kΩ at −9.1°. r_π sets most of it, R_B lowers it by about 2%, and the capacitive part is C2 reflected through the transistor (reduced by r_o, as in section 2).

The series-resistor method finds R_s where the gain halves. With $Z' = Z_{C_1} + Z_{in} = a + jb$:

$$\frac{|Z'|}{|R_s + Z'|} = \frac{1}{2} \;\Rightarrow\; R_s = -a + \sqrt{a^2 + 3|Z'|^2}$$

For a purely real Z′ this gives R_s = Z′, as expected. Here Z′ = 2164.5 − j377.1 Ω, so R_s = 2213.5 Ω, about 1% above |Z_in|. The LTspice sweeps used R_s = 1 Ω as the reference rather than 0 Ω. With the same reference, the model gives **2215.5 Ω**, which matches the interpolated LTspice result. The method measures |Z_in| to about 1%, but it cannot see the phase.

**Direct measurement.** In LTspice, plot `-V(b)/I(C1)`. The minus sign is needed because in `p5_91_d.asc` pin 1 of C1 is on the base side, and LTspice counts I(C1) as flowing from pin 1 to pin 2. The expected value at 10 MHz is 2.19 kΩ at −9.1°.

## 5. The parts depend on each other: the low end of the band

Part (b) assumed C2 = 1 µF. With the final C2 = 3.6 nF, the input at 1 MHz becomes strongly capacitive, Z_in = 2.61 kΩ − j3.39 kΩ, and both specifications slip there:

- |V_P/V_in| = **0.944**, below the 0.99 target of part (b);
- the gain is **17.3**, against 36.1 with C2 = 1 µF: about half, −6.4 dB.

|V_out/V_in| for C1 = 0.5 nF:

| C2 | 1 MHz | 3 MHz | 10 MHz | 30 MHz | 100 MHz |
|---|---|---|---|---|---|
| 1 µF | 36.09 | 36.46 | 36.50 | 36.51 | 36.51 |
| 3.6 nF | 17.30 | 31.01 | 35.89 | 36.44 | 36.50 |
| 3.28 nF | 16.15 | 30.21 | 35.77 | 36.43 | 36.50 |
| 1 nF | 5.94 | 15.65 | 30.81 | 35.72 | 36.44 |
| 1 pF | 1.86 | 1.86 | 1.86 | 1.87 | 1.95 |

The part (c) criterion is defined at 10 MHz, so it leaves the gain flat only from about 10 MHz upward. Keeping the gain within 2% all the way down to 1 MHz needs C2 ≈ 55 nF. Even then, |V_P/V_in| at 1 MHz is only 0.975: the reflected C2 (about −j236 Ω) still adds directly to C1's reactance, so meeting part (b) as well would also need a larger C1. The 1 pF row is the fully degenerated stage. Its gain of 1.86 matches −R_C·[…]/(R_C + R_out) with Z_E = R_E.

## 6. What the model leaves out

The model sets only I_S, β_F and V_AF, so it has no junction capacitances (CJE, CJC), no transit time (TF) and no base resistance (RB). Nothing in the transistor limits the bandwidth, and the gain stays at 36.5 up to 100 MHz. A real transistor's gain would fall off well before that, because of f_T and the Miller effect on C_μ (Razavi, Chapter 11). The upper end of the "1–100 MHz" specification cannot be judged with this model.

## 7. Takeaways

1. **Think in phasors.** Magnitudes add in quadrature only when the quantities are 90° apart. Reactances of the same sign, such as C1 and the reflected C2, add directly.
2. **r_o matters in a degenerated stage.** It reduces the effective degeneration by about r_o/(r_o + R_C), for both the gain and the reflected input impedance.
3. **Be consistent with approximations.** Mixing them shifted C2 by 10%, and a 0.5% choice of g_m can flip a 2% decision. SPICE applies one model consistently, so it serves as the reference, but it is only as good as its model (section 6) and its measurement setup (section 4; Problem 5.92). Hand analysis shows which effect matters and in which direction.
4. **Coupled parts must be rechecked.** Each capacitor was chosen with the other assumed ideal. After the final choice, the low end of the band no longer meets either specification.

## References

- B. Razavi, *Fundamentals of Microelectronics*, 2nd ed., Wiley, Problem 5.91.
- H. K. Gummel and H. C. Poon, "An Integral Charge Control Model of Bipolar Transistors," *Bell Syst. Tech. J.*, vol. 49, no. 5, pp. 827–852, May–June 1970.
