# Problem 5.91: Hand analysis & LTspice simulation

*Source: B. Razavi, Fundamentals of Microelectronics, 2nd ed., Problem 5.91 (paraphrased).*

The common-emitter stage of Fig. 5.166 (the same circuit as [Problem 5.92](../p5_92/)) must amplify signals from 1 MHz to 100 MHz. The input arrives through the coupling capacitor C1, and C2 bypasses the 500 Ω emitter resistor. The problem asks to:

- **(a)** find the bias point with `.op` and confirm that Q1 is in the active region;
- **(b)** choose C1 so that |V_P/V_in| ≈ 0.99 at 1 MHz, so that C1 acts as a short over the whole band;
- **(c)** plot |V_out/V_in| versus frequency for several values of C2, and find the C2 for which the gain at 10 MHz is 2% below its maximum (the C2 = 1 µF case);
- **(d)** with that C2, find the input impedance at 10 MHz, for example by adding a series resistor at the input until the gain halves.

Model (Razavi's SPICE-problem parameters):

```
.model mynpn NPN(IS=5e-16 BF=100 VAF=5)
```

## Results

| Part | Hand analysis | Simulation |
|---|---|---|
| (a) Bias | I_C ≈ 1.17 mA, V_BC = 0: active, at the edge of saturation | I_C = 1.1716 mA, V_B = V_C = 1.328 V |
| (b) C1 | 0.52 nF, so **0.5 nF** is used | 0.5 nF gives 0.989; exactly 0.99 needs 0.54 nF ([discussion](discussion.md)) |
| (c) C2 | 3.6 nF | 3.6 nF gives 31.10 dB at 10 MHz, 1.7% below the maximum. The exact 2% point is 3.28 nF ([discussion](discussion.md)) |
| (d) Z_in at 10 MHz | ≈ 2.2 kΩ (mostly r_π) | Series resistance at half gain: **R_s = 2.22 kΩ** |

## Before solving

1. **The circuit and its bias are the same as in 5.92.** The capacitors are open at DC, and V_in has zero DC value.
2. **Every AC quantity is a phasor.** When two impedances are 90° apart, their magnitudes combine as √(a² + b²), not a + b.

## (a) Bias point

The DC circuit is identical to Problem 5.92, so the operating point is the same ([5.92 `.op` result](../p5_92/images/op_original.png)):

- I_C = 1.1716 mA, I_B = 11.716 µA (I_C/I_B = 100 = β)
- V_B = V_C = 1.328 V, V_E = 0.592 V, so **V_BC = 0**

Q1 is in the active region, exactly at the edge of saturation. The small-signal parameters are:

$$g_m = \frac{I_C}{V_T} \approx 45.3\ \text{mS}, \qquad r_\pi = \frac{\beta}{g_m} \approx 2.21\ \text{k}\Omega, \qquad r_o = \frac{V_A}{I_C} \approx 4.27\ \text{k}\Omega$$

## (b) Coupling capacitor C1

With C2 = 1 µF, the emitter is at AC ground, and the base sees $R_{in} = R_B \parallel r_\pi \approx 2.16\ \text{k}\Omega$. C1 and R_in form a high-pass divider:

$$\left|\frac{V_P}{V_{in}}\right| = \frac{\omega R_{in} C_1}{\sqrt{1 + (\omega R_{in} C_1)^2}} = 0.99 \;\Rightarrow\; \omega R_{in} C_1 \approx 7.0$$

$$C_1 \approx \frac{7.0}{2\pi \cdot 1\ \text{MHz} \cdot 2.16\ \text{k}\Omega} \approx 0.52\ \text{nF}$$

**C1 = 0.5 nF** is used in the simulations.

Treating the divider like two resistors, R/(R + X) = 0.99, would give ωRC = 99 and C1 ≈ 7.3 nF, which is 14× too large. R_in is real and C1's impedance is imaginary, so they add in quadrature.

## (c) Bypass capacitor C2

Small-signal model with $Z_E = R_E \parallel \frac{1}{j\omega C_2}$, and V_in applied at the base:

$$V_{out} = -g_m v_\pi R_C \qquad (1)$$

$$V_{in} = v_\pi + \left(\frac{v_\pi}{r_\pi} + g_m v_\pi\right) Z_E = v_\pi\left[1 + \left(1 + \tfrac{1}{\beta}\right) g_m Z_E\right] \qquad (2)$$

Taking v_π as the phase reference, the emitter current is in phase with it, because r_π and g_m are real. Only V_in and Z_E are complex. Dividing (1) by (2):

$$\frac{V_{out}}{V_{in}} = \frac{-g_m R_C}{1 + \left(1 + \frac{1}{\beta}\right) g_m Z_E}$$

The maximum gain is the Z_E → 0 limit. For the gain at 10 MHz to be 2% below it, the condition is $\left|1 + (1 + 1/\beta)\, g_m Z_E\right| = 1.02$. At 10 MHz, C2 nearly shorts R_E, so $Z_E \approx 1/(j\omega C_2)$:

$$\sqrt{1 + x^2} = 1.02,\quad x = \frac{(1 + 1/\beta)\, g_m}{\omega C_2} \approx 0.20 \;\Rightarrow\; C_2 \approx 3.6\ \text{nF}$$

The magnitude must be the vector magnitude. Writing 1 + x = 1.02 would give x = 0.02 and a C2 10× too large.

**LTspice check:** with C1 = 0.5 nF, C2 = 3.6 nF and R_s = 1 Ω, the gain at 10 MHz is **31.10 dB** (step 1 of the first sweep in part (d)). The C2 = 1 µF maximum is 31.24 dB (evaluated in the [discussion](discussion.md)), so 3.6 nF is 1.7% below the maximum, within the 2% specification. The [discussion](discussion.md) shows that the exact 2% point is 3.28 nF. The hand estimate is high mainly because it ignores r_o in the degeneration term.

## (d) Input impedance at 10 MHz

**Hand analysis:** $Z_{in} = R_B \parallel \left[r_\pi + (\beta + 1) Z_E\right]$. With C2 = 3.6 nF at 10 MHz, Z_E ≈ −j4.4 Ω, and (β + 1)Z_E ≈ −j0.45 kΩ. So r_π ≈ 2.2 kΩ dominates, and |Z_in| ≈ 2.2 kΩ.

**Testbench (`p5_91_d.asc`):** V1 (DC 0, AC 1) → R_s = `{Rs}` → C1 = 0.5 nF → base. C2 = 3.6 nF.

```
.ac dec 20 1meg 100meg
.step param Rs ...
.meas AC g10 FIND mag(V(out)) AT 10meg
```

**First sweep**, R_s = 1, 1k, 2k, 2.2k, 2.4k, 2.6k, 3k Ω. Step 1 gives the reference gain, **31.095 dB**.

![Coarse R_s sweep](images/zin_sweep_coarse.png)

**Fine sweep**, R_s = 2150 to 2300 Ω in 10 Ω steps:

![Fine R_s sweep](images/zin_sweep_fine.png)

Half the gain is 31.095 − 6.021 = **25.075 dB**. That lies between step 7 (2210 Ω, 25.086 dB) and step 8 (2220 Ω, 25.066 dB). Interpolating gives **R_s ≈ 2.22 kΩ**.

**Result:** |Z_in| ≈ 2.2 kΩ at 10 MHz. It is set almost entirely by r_π; the 100 kΩ bias resistor barely matters. Z_in also has a capacitive part, because C2 is reflected into the base. That is why the half-gain R_s matches |Z_in| only to about 1%. See the [discussion](discussion.md).

## Notes

- **Open question:** what is the voltage gain of a degenerated CE stage with the Early effect included? The [discussion](discussion.md) derives it and checks it against the full model.
- **Approximations depend on the derivation.** Each formula in the book is exact under its own assumptions: for example, r_o is neglected in the degenerated-gain formula but kept in the output-resistance formula. Combining formulas from different sections mixes those assumptions. A SPICE measurement uses one device model consistently, so it makes a good reference, provided the test setup does not disturb the bias (Problem 5.92) and the model includes the effects that matter. The discussion shows a concrete case: the hand estimate for C2 mixes approximations and ends up about 10% off.
  
## Files

| File | Contents |
|---|---|
| `p5_91_d.asc` | Testbench for (d): series R_s sweep with `.meas` at 10 MHz |
| `discussion.md` | Phasors, emitter degeneration with r_o, and why the hand estimates drift from SPICE |
| `images/` | LTspice output logs of the two R_s sweeps |
