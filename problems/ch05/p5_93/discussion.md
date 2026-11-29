# Discussion: the Miller effect and the supply sensitivity of self-bias

Problem 5.93 shows the two sides of collector-to-base feedback. For AC, R_F makes the input impedance far smaller than r_π (the Miller effect). For DC, it makes the bias robust to β but leaves it sensitive to the supply. Numbers marked LTspice come from the `.op` run in the [README](README.md). The others come from the same device equations, linearized at the LTspice operating point, as in Problem 5.91.

## 1. What R_F does at DC

- **Always active.** V_CB = I_B·R_F = 0.154 V, which stays positive whenever I_B > 0. The margin is thin, though, and it shrinks as β grows: V_CB = 0.28 V at β = 50, 0.08 V at β = 200.
- **Robust to β.** In I_C ≈ (V_CC − V_BE)/(R_C + R_F/β), the term R_F/β = 100 Ω is small next to R_C = 1 kΩ. Changing β from 50 to 200 (4×) moves I_C only from 1.46 to 1.67 mA (−8% / +5%).
- **Sensitive to the supply.** The same expression shows that I_C follows V_CC − V_BE:

$$\frac{d \ln I_C}{d \ln V_{CC}} \approx \frac{V_{CC}}{V_{CC} - V_{BE}} = \frac{2.5}{1.76} \approx 1.4$$

  A 1% drop in supply costs about 1.4% of the collector current, more than proportional, because V_BE (0.74 V) is a large fraction of a 2.5 V supply.

## 2. The Miller effect, on both sides

R_F connects the input to an output that swings A_v = −43.3 times as far. The current through R_F is (V_P − V_out)/R_F = V_P(1 − A_v)/R_F, so seen from each side:

| Side | R_F appears as | Value |
|---|---|---|
| Input (P) | R_F/(1 − A_v) | **226 Ω** |
| Output | R_F/(1 − 1/A_v) | 9.77 kΩ |

At the input, the R_F path carries **88%** of the signal current, and Z_P = r_π ∥ 226 Ω = **199 Ω**, against r_π = 1.68 kΩ. At the output, R_F looks almost like itself, which is why it simply appears in R_C ∥ R_F ∥ r_o.

Here the Miller relation is exact, not an approximation, because A_v is the actual loaded gain: the KCL that produced it already includes R_F at the output.

**The trap.** Without the Miller effect, Z_P would be estimated as r_π ∥ R_F ≈ 1.5 kΩ, and C1 as 77 pF. With 77 pF the input divider at 10 MHz gives only |V_P/V_in| = 0.69, and the gain falls from 42.9 to 30.0.

## 3. Part (e): how far the supply can fall

The gain depends on I_C through both g_m = I_C/V_T and r_o = V_A/I_C. With G = 1/R_C + 1/R_F:

$$|A_v| \approx \frac{I_C/V_T}{G + I_C/V_A}, \qquad \frac{d \ln |A_v|}{d \ln I_C} = 1 - \frac{I_C/V_A}{G + I_C/V_A} \approx 0.78$$

As I_C falls, r_o rises and partly compensates for the loss of g_m. So a 5% gain loss allows a 6.4% current loss:

| Gain model | Required I_C | V_CC | Allowed drop |
|---|---|---|---|
| A_v ∝ I_C (r_o ignored) | 1.508 mA (−5%) | 2.411 V | 0.089 V |
| A_v = g_m(R_C ∥ R_F ∥ r_o) | 1.486 mA (−6.4%) | 2.387 V | 0.113 V |
| Full circuit at 10 MHz (C1 included) | 1.486 mA | 2.387 V | **0.113 V (4.5%)** |

Ignoring r_o understates the allowed drop by about 20%.

**When the allowed change is this small, compute the change, not the absolute value.** Using one consistent model for both the starting point and the target:

$$\Delta V_{CC} \approx \Delta I_C \left[R_C\left(1 + \tfrac{1}{\beta}\right) + \tfrac{R_F}{\beta}\right] + V_T \ln\frac{I_C'}{I_C}$$

Note that R_C carries I_C + I_B, which gives the factor (1 + 1/β). Taking the target current from one model and plugging it into a bias formula calibrated on another can shift a 0.1 V answer by 10–20%.

## 4. Comparison with the Regency TR-1's output stage

The TR-1's audio stage (X4, germanium) uses a different bias: a base divider from the battery plus an emitter resistor. The TR-1 numbers below come from an in-progress germanium model fitted to the 1955 service data (V_BE ≈ 0.15 V; I_S = 5 µA, β = 30).

| | 5.93: self-bias (Si) | TR-1 X4: divider + R_E (Ge) |
|---|---|---|
| d ln I_C / d ln V_CC | ≈ 1.4 | ≈ 1.07 |
| Why | V_BE is 30% of the supply | V_BE is 6% of the base voltage |
| Headroom | V_CB = 0.15 V | V_CE ≈ 18.7 V, and V_CE/V_CC stays ≈ 0.84 |
| β sensitivity, 4× change in β | −8% / +5% | ±6% |

Both bias schemes follow the supply. Neither holds the current constant. The TR-1's design makes the operating point **scale proportionally**, so the stage stays centered on its load line as the battery runs down. The TR-1 also could not use collector feedback at all: its collectors drive transformer windings with very little DC resistance, so the collector voltage barely moves with current, and a collector-to-base resistor would provide almost no feedback.

## 5. What the model leaves out

The model sets only I_S, β_F and V_AF, so it has no C_π or C_μ. In a real transistor, C_μ sits in parallel with R_F and is multiplied by the same Miller factor. A C_μ of only 1 pF would appear at the input as about 44 pF. At 10 MHz that would lower Z_P from 199 Ω to about 174 Ω at −29°, changing both the C1 choice and the gain. This is the starting point of Razavi's Chapter 11 (frequency response).

## 6. Takeaways

1. **A resistor between input and output is multiplied by (1 − A_v) at the input.** Here it sets the input impedance, not r_π.
2. **Self-bias guarantees active mode and is robust to β, but not to the supply.** About 1.4% of collector current is lost per 1% of supply.
3. **Include r_o consistently.** It changes the allowed supply drop from 0.09 V to 0.11 V.
4. **For small allowed changes, compute the change with one model.** Mixing models can move the answer by more than the effect being estimated.

## References

- B. Razavi, *Fundamentals of Microelectronics*, 2nd ed., Wiley, Problem 5.93.
- Regency Division, I.D.E.A. Inc., *Regency TR-1: Technical Data and Service Notes*, 1955, p. 3 (output-stage bias).
