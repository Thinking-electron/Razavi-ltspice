# Output impedance beyond the active region: an Ebers–Moll view of Razavi 5.92

## The problem

Razavi's Problem 5.92 shows a common-emitter stage (V_CC = 2.5 V, R_B = 100 kΩ, R_C = 1 kΩ, R_E = 500 Ω bypassed by C2, base bypassed by C1). A student predicts an output impedance of about 1 kΩ. To check it, they connect a 1 kΩ resistor from the collector node N to an AC source V_X with **zero DC value**, expecting V_N/V_X = 0.5. The measurement comes out lower.

The textbook formula $Z_{out} = R_C \parallel r_o$ with $r_o = V_A/I_C$ assumes the transistor is in the forward-active region. The test resistor breaks that assumption. At DC, V_X is a short, so the resistor drains current from N and pulls the collector below the base. To see how $Z_{out}$ changes, we need a model that covers both the active and the saturation regions. That model is Ebers–Moll, which is also the low-injection core of the Gummel–Poon model that SPICE uses.

Model parameters (Razavi's SPICE problems): $I_S = 5\times10^{-16}$ A, $\beta_F = 100$, $V_A = 5$ V. The reverse gain is left at the SPICE default, $\beta_R = 1$.

## The model

Use the transport form of Ebers–Moll with the Early effect included through SPICE's base-charge factor $q_b^{-1} = 1 - V_{BC}/V_A$. The $-1$ terms are dropped; they do not affect the derivatives below.

$$I_{CC} = I_S\left(e^{V_{BE}/V_T} - e^{V_{BC}/V_T}\right)$$

$$I_C = I_{CC}\left(1 - \frac{V_{BC}}{V_A}\right) - \frac{I_S}{\beta_R}e^{V_{BC}/V_T}$$

The first term is the carriers transported across the base. Gummel's charge-control relation shows that this difference of two ideal exponentials is general. The second term is the base current that a forward-biased base–collector junction injects into the base.

## Deriving the output conductance

C1 and C2 hold the base and emitter at AC ground. The transistor's output conductance is therefore $g_{out} = \partial I_C/\partial V_C$ at fixed $V_B$ and $V_E$. Since $V_{BC} = V_B - V_C$, a change in $V_C$ is a change of $-V_{BC}$. Define $I_{BC} \equiv I_S e^{V_{BC}/V_T}$:

$$g_{out} = \underbrace{\frac{I_{CC}}{V_A}}_{\text{Early effect}} \;+\; \underbrace{\frac{I_{BC}}{V_T}\left(1 - \frac{V_{BC}}{V_A} + \frac{1}{\beta_R}\right)}_{\text{forward-biased B–C junction}}$$

The output impedance is three resistances in parallel:

$$\boxed{Z_{out} = R_C \parallel r_o \parallel r_{bc}}, \qquad r_o = \frac{V_A}{I_{CC}} \approx \frac{V_A - V_{BC}}{I_C}, \qquad r_{bc} = \frac{V_T}{I_{BC}\left(1 - V_{BC}/V_A + 1/\beta_R\right)}$$

## The two limits

- **Forward-active ($V_{BC} \le 0$).** $I_{BC}$ is negligible, so $r_{bc} \to \infty$ and $r_o = (V_A + V_{CB})/I_C$. When $V_A \gg V_{CB}$, this is Razavi's $V_A/I_C$, and the textbook result $Z_{out} = R_C \parallel r_o$ is recovered.
- **Saturation ($V_{BC} > 0$).** The base–collector junction conducts like a diode from the collector to the AC-grounded base. Its resistance $r_{bc}$ falls exponentially, as $e^{-V_{BC}/V_T}$. Each additional ~60 mV of forward bias lowers it by 10×. This is why heavy saturation makes the output impedance collapse.

So $V_A/I_C$ is not a general formula for the output resistance. It is the active-region limit of a more general expression.

## Numbers for Problem 5.92

The operating points come from solving the DC circuit with the SPICE equations above.

| Case | $V_{BC}$ | $I_C$ | $r_o$ | $r_{bc}$ | $Z_{out}$ | $V_N/V_X$ |
|---|---|---|---|---|---|---|
| Original bias (no DC load at N) | 0 V | 1.17 mA | 4.27 kΩ | ~10¹³ Ω | **810 Ω** | 0.45 |
| 1 kΩ test resistor attached | +0.54 V | 1.05 mA | 4.26 kΩ | 23.4 kΩ | **783 Ω** | 0.44 |
| Same bias, $\beta_R = 0.1$ (illustration) | +0.54 V | 1.05 mA | 4.26 kΩ | 4.1 kΩ | 675 Ω | 0.40 |

Both rows match LTspice. The first row was measured with a 1 A AC current source at node N: **810.17 Ω** at 100 kHz. The second row was measured with the student's testbench: V_N/V_X = **0.439**, which corresponds to 783 Ω.

## What this shows

1. **The Early effect, not saturation, is the main reason the ratio is not 0.5.** With $V_A = 5$ V, $r_o \approx 4.3$ kΩ is not much larger than $R_C$. Even a perfect measurement gives 810 Ω, not 1 kΩ.
2. **The test resistor does saturate Q1**, with the base–collector junction forward-biased by 0.54 V. With these model parameters, however, $r_{bc} \gg r_o$, so the extra drop is small (810 → 783 Ω). The collapse only appears in heavy saturation ($V_{BC} \gtrsim 0.65$ V), or in devices with a small $\beta_R$, as the third row shows.
3. **A small-signal result is valid only at the bias point it was computed for.** The student's $R_C \parallel r_o$ was correct for the original circuit and wrong for the circuit actually measured. The correct procedure is to do the DC analysis of the full circuit including the test elements, then build the small-signal model at that bias. Better still, use a test source that carries no DC current: an AC current source, a DC-blocking capacitor, or a $V_X$ whose DC value equals $V_N$.

## References

- J. J. Ebers and J. L. Moll, "Large-Signal Behavior of Junction Transistors," *Proc. IRE*, vol. 42, no. 12, pp. 1761–1772, Dec. 1954.
- H. K. Gummel, "A Charge Control Relation for Bipolar Transistors," *Bell Syst. Tech. J.*, vol. 49, no. 1, pp. 115–120, Jan. 1970.
- H. K. Gummel and H. C. Poon, "An Integral Charge Control Model of Bipolar Transistors," *Bell Syst. Tech. J.*, vol. 49, no. 5, pp. 827–852, May–June 1970.
- B. Razavi, *Fundamentals of Microelectronics*, 2nd ed., Wiley, Problem 5.92.
