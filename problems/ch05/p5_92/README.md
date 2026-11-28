# Hand analysis & LTspice simulation

# Problem 5.92: Measuring output impedance

> Predicting an output impedance of about 1 kΩ for the stage shown in Fig. 5.166, a student constructs the circuit depicted in Fig. 5.167, where V_X represents an ac source with zero dc value. Unfortunately, V_N/V_X is far from 0.5. Explain why.
>
> — B. Razavi, *Fundamentals of Microelectronics*, 2nd ed.

Model (Razavi's SPICE-problem parameters):

```
.model mynpn NPN(IS=5e-16 BF=100 VAF=5)
```

## Answer

Two effects push V_N/V_X below 0.5:

1. **The prediction ignores r_o (Early effect).** With V_A = 5 V, r_o ≈ 4.3 kΩ, so the true output impedance is 1 kΩ ∥ 4.3 kΩ ≈ 810 Ω. Even a perfect measurement would give V_N/V_X ≈ 0.45.
2. **The test setup shifts the bias point.** V_X has zero DC value, so at DC the 1 kΩ test resistor goes from N to ground. It pulls DC current out of the collector node and drives Q1 into saturation. The circuit being measured is no longer the circuit that was analyzed.

| | Z_out | V_N/V_X |
|---|---|---|
| Student's prediction (r_o ignored) | 1 kΩ | 0.500 |
| Correct measurement (AC current source) | 810 Ω | 0.448 |
| Student's setup (Q1 saturated) | 783 Ω | **0.439** |

## 1. DC bias of the original stage

To measure Z_out without disturbing the bias, a 1 A AC current source with **0 A DC** is connected at node N. A zero-valued current source is an open circuit at DC.

![Z_out testbench](images/zout_testbench.png)

![Operating point, original stage](images/op_original.png)

- I_C = 1.172 mA, I_B = 11.72 µA, so I_C/I_B = β = 100
- V(b) = V(n) = 1.328 V, so **V_BC = 0**

Q1 is in the active region, exactly at the edge of saturation, so the hybrid-π model applies.

## 2. Small-signal hand analysis

C1 and C2 put the base and emitter at AC ground, so v_π = 0 and g_m·v_π = 0. Looking into node N:

![Small-signal model](images/small_signal_hand.png)

$$r_o = \frac{V_A}{I_C} = \frac{5}{1.172\ \text{mA}} \approx 4.27\ \text{k}\Omega$$

$$Z_{out} = r_o \parallel R_C = 4.27\ \text{k}\Omega \parallel 1\ \text{k}\Omega \approx 810\ \Omega$$

With the student's 1 kΩ divider, this would give

$$\frac{V_N}{V_X} = \frac{Z_{out}}{Z_{out} + 1\ \text{k}\Omega} = \frac{810}{1810} \approx 0.448$$

## 3. Simulated Z_out (`.ac dec 20 10 10meg`)

Because the injected current is 1 A, V(n) in volts equals Z_out in ohms.

![Z_out vs frequency](images/zout_ac_810ohm.png)

**Z_out = 810.17 Ω** on the flat part (100 kHz). This matches the hand analysis.

Below about 1 kHz the 10 µF capacitors no longer short the base and emitter, and Z_out rises toward R_C. Only the high-frequency plateau corresponds to the small-signal model above.

## 4. The student's setup

![Student testbench](images/student_testbench.png)

The test resistor R3 and V_X (DC 0, AC 1) replace the current source. At DC, V_X is a short, so R3 is a 1 kΩ load from N to ground. The collector sees a Thevenin source of 1.25 V behind 500 Ω:

- Assuming active mode: V_N = 1.25 − 0.5 kΩ × 1.17 mA ≈ 0.67 V, which is below V_B ≈ 1.33 V. The assumption fails.
- Solving with V_CE,sat ≈ 0.2 V: I_C ≈ 1.04 mA, V_N ≈ 0.73 V, V_B ≈ 1.27 V, so **V_BC ≈ +0.54 V. Q1 is saturated.**

The AC sweep with V_X = 1 V gives V_N/V_X directly:

![Student setup AC result](images/student_ac_0439.png)

**V_N/V_X = 0.439**, which corresponds to Z_out = 0.439/0.561 × 1 kΩ ≈ 783 Ω.

## Why the hand analysis and the simulation differ

Most of the gap between 0.5 and 0.439 comes from r_o. The smaller step from 0.448 to 0.439 comes from saturation, which the hybrid-π model cannot describe.

[zout_ebers_moll.md](zout_ebers_moll.md) derives the general output impedance from the Ebers–Moll model, Z_out = R_C ∥ r_o ∥ r_bc, and shows that R_C ∥ V_A/I_C is its active-region limit.

## Files

| File | Contents |
|---|---|
| `p5_92_zout.asc` | Original stage with a 1 A AC current source at N (`.op` and `.ac`) |
| `p5_92_student.asc` | Student's testbench: 1 kΩ + V_X (DC 0, AC 1) |
| `zout_ebers_moll.md` | Ebers–Moll derivation of Z_out in the active and saturation regions |
