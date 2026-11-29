# Problem 5.93: Hand analysis & LTspice simulation

*Source: B. Razavi, Fundamentals of Microelectronics, 2nd ed., Problem 5.93 (paraphrased).*

A self-biased common-emitter stage: R_C = 1 kΩ from V_CC = 2.5 V to the collector, and a feedback resistor R_F = 10 kΩ from the collector back to the base (node P). The emitter is grounded, and the input arrives at P through the coupling capacitor C1. The problem asks to:

- **(a)** find the bias point of Q1;
- **(b)** choose C1 so that |V_P/V_in| ≈ 0.99 at 10 MHz;
- **(c)** compute the voltage gain at 10 MHz;
- **(d)** find the input impedance at 10 MHz;
- **(e)** find how far V_CC (an aging battery) can fall before the gain drops by 5%.

Model (Razavi's SPICE-problem parameters):

```
.model mynpn NPN(IS=5e-16 BF=100 VAF=5)
```

## Results

| Part | Hand analysis | Simulation |
|---|---|---|
| (a) Bias | I_C ≈ 1.6 mA, V_BE ≈ 0.742 V, active region | LTspice `.op`: I_C = 1.5869 mA, V_P = 0.7438 V, V_out = 0.8977 V |
| (b) C1 | Z_P ≈ 198 Ω, so **C1 ≈ 0.56 nF** | 0.56 nF gives \|V_P/V_in\| = 0.990 (0.5 nF gives 0.987) ¹ |
| (c) Gain at 10 MHz | 0.99 × (−43.3) ≈ **−42.9** | \|V_out/V_in\| = 42.86, phase −171.9° ¹ |
| (d) Z_in at 10 MHz | **198 − j28.4 Ω** | 199.0 − j28.4 Ω ¹ |
| (e) Supply | V_CC can fall by **≈ 0.11 V** (to ≈ 2.39 V) | 2.387 V, a 0.113 V (4.5%) drop ¹ |

¹ Evaluated with the same device equations as LTspice, linearized at the LTspice operating point. Reproduce them with the `.meas` lines in `p5_93.asc` (see [How to reproduce](#how-to-reproduce)).

## (a) Bias point

Self-bias keeps Q1 in the **active region**: V_CB = I_B·R_F, which is positive whenever I_B > 0.

R_C carries I_C + I_B, and R_F carries I_B, so KVL from V_CC to ground gives:

$$V_{CC} = (I_C + I_B)\,R_C + I_B R_F + V_{BE} \;\Rightarrow\; I_C \approx \frac{V_{CC} - V_{BE}}{R_C + R_F/\beta}$$

Starting from V_BE = 750 mV and iterating gives V_BE ≈ 742 mV and **I_C ≈ 1.6 mA**. The small-signal parameters are:

$$g_m = \frac{I_C}{V_T} \approx 62\ \text{mS}, \qquad r_\pi = \frac{\beta}{g_m} \approx 1.6\ \text{k}\Omega, \qquad r_o = \frac{V_A}{I_C} \approx 3.1\ \text{k}\Omega$$

**LTspice `.op`:**

![Operating point](images/op.png)

I_C = 1.5869 mA, I_B = 15.39 µA, V_P = 0.7438 V, V_out = 0.8977 V, so V_CB = +0.154 V. The ratio I_C/I_B = 103 is slightly above β = 100, because in SPICE's model the Early factor multiplies only I_C.

## (b) Coupling capacitor C1: the Miller effect

![Small-signal model and Miller derivation](images/hand_small_signal.png)

**① Gain from P to the output.** KCL at the output node:

$$\frac{V_{out} - V_P}{R_F} + g_m V_P + \frac{V_{out}}{r_o} + \frac{V_{out}}{R_C} = 0$$

$$A_v = \frac{V_{out}}{V_P} = -\left(g_m - \frac{1}{R_F}\right)(r_o \parallel R_F \parallel R_C) \approx -43.3$$

**② Impedance at P.** R_F connects the input to an output that swings 43 times larger with opposite sign. By the Miller effect it appears at the input as

$$\frac{R_F}{1 - A_v} = \frac{10\ \text{k}\Omega}{1 + 43.3} \approx 226\ \Omega$$

(At the output side it appears as R_F/(1 − 1/A_v) ≈ 9.8 kΩ, which is essentially R_F.) So:

$$Z_P = r_\pi \parallel 226\ \Omega \approx 198\ \Omega$$

**C1**, by the same quadrature method as Problem 5.91: $\omega Z_P C_1 = 7.02$, which gives **C1 ≈ 0.56 nF**.

Ignoring the Miller effect would give Z_P = r_π ∥ R_F ≈ 1.5 kΩ and C1 ≈ 77 pF, which is 7× too small. With 77 pF, |V_P/V_in| at 10 MHz would be only 0.69.

## (c) Voltage gain at 10 MHz

$$\frac{V_{out}}{V_{in}} = \frac{V_P}{V_{in}} \cdot A_v \approx 0.99 \times (-43.3) \approx -42.9$$

The phase is about −172° rather than −180°, because C1 shifts it by atan(1/7.02) ≈ 8°.

## (d) Input impedance at 10 MHz

$$\frac{1}{\omega C_1} = \frac{1}{2\pi \cdot 10\ \text{MHz} \cdot 0.56\ \text{nF}} \approx 28.4\ \Omega \;\Rightarrow\; Z_{in} = 198 - j28.4\ \Omega$$

Because of the Miller effect, the input impedance is set mostly by R_F, not by r_π.

## (e) Aging battery

The gain depends on the bias current through both g_m and r_o:

$$|A_v| \approx g_m (R_C \parallel R_F \parallel r_o), \qquad g_m = \frac{I_C}{V_T}, \qquad r_o = \frac{V_A}{I_C}$$

1. Find the I_C that lowers |A_v| by 5%. Because r_o grows as I_C falls, the current can drop by more than 5%: **1.59 → 1.49 mA** (−6.4%).
2. Put that current into the bias equation from (a): **V_CC ≈ 2.39 V**.

So V_CC can fall by only **≈ 0.11 V (4.5%)**.

**Conclusion:** the self-biased stage is insensitive to β, but **sensitive to the supply voltage**. Its collector current is nearly proportional to V_CC − V_BE.

See [discussion.md](discussion.md) for the Miller effect in more depth, why r_o makes the stage less sensitive in (e), and a comparison with the bias design of the Regency TR-1's output stage.

## How to reproduce

All the analyses are already in `p5_93.asc`. Keep **one** analysis active at a time (black text = SPICE directive, blue = comment).

| Part | Active analysis | `.step` line | Read in the SPICE Output Log |
|---|---|---|---|
| (a) | `.op` | none | Ic(Q1), V(p), V(out) |
| (b) | `.ac` | `.step param Cin ...` | `vp` for each C1 |
| (c), (d) | `.ac` | none | `gain`, `av`, `zin` |
| (e) | `.ac` | `.step param VCC ...` | `gain` against V_CC (right-click the log to plot the stepped `.meas` data); find 0.95 × 42.86 = 40.7 |

## Files

| File | Contents |
|---|---|
| `p5_93.asc` | Schematic with parameters `VCC` and `Cin`, and `.meas` lines for parts (b)–(e) |
| `discussion.md` | Miller effect, supply sensitivity of self-bias, comparison with the TR-1 |
| `images/` | LTspice `.op` result and the hand derivation of part (b) |
