# ENM071 – Improving a flyback converter (hands-on lab project)

Lab project from **ENM071 Applied Power Electronics: Devices and Implementations**, Chalmers University of Technology, spring 2026. Report grade 19. Authors: Olle Pettersson Ihse, Oscar Nyström and Tristan Röwekamp.

Full report: [`report/Improving_a_switching_converter_report.pdf`](report/Improving_a_switching_converter_report.pdf)

## Summary
We were given a 22 V → 15 V flyback converter lab board with a UCC3801 current-mode PWM controller, an IRF640 MOSFET and an ETD29/3F3 transformer. The task was to measure it, find its weaknesses and improve it on the bench. Each change was calculated first, approved by the lab assistant, built on the board and then checked with oscilloscope measurements.

| Problem | Our modification | Result |
|---|---|---|
| High MOSFET turn-off losses | Reduced the gate resistance from 100 Ω (R5 on the schematic) to 15 Ω, close to the 12 Ω minimum set by the 1 A peak current of the UCC3801 output | Turn-off time 530 → 195 ns, turn-off energy 3.86 µJ → 0.56 µJ, **total MOSFET loss down 35 %** |
| Ringing and overshoot with a long (2 m) DC-link cable | Designed and fitted an RCD turn-off snubber (4.7 nF, 220 Ω) within a 0.5 W loss budget | Peak V_DS **140 V → 55 V**, ringing damped. Snubber resistor dissipates 0.05 W. |
| Output voltage drifting about 1 V between load settings (15.5–16.4 V) | Added a 10 nF integrator capacitor across the error amplifier, with the pole one decade below f_sw | **14.81 V at all three load settings** |

**Skills demonstrated:** switched-mode power supply measurements · MOSFET switching and conduction loss analysis from oscilloscope data (MATLAB) · gate-drive design · thermal estimation · magnetics loss calculation (copper and core, Steinmetz) · parasitic inductance and layout effects · snubber design · feedback compensation · hold-up time calculation · lab safety.

<p align="center">
  <img src="figures/schematic.png" width="760" alt="Flyback converter lab board schematic">
</p>
<p align="center"><em>Lab board schematic (course material)</em></p>

---

## Measurement method
- **Signals:** V_GS and V_DS measured directly across the MOSFET. Drain current measured as the voltage across a 0.5 Ω shunt resistor.
- **Processing:** oscilloscope data exported to MATLAB. Instantaneous power p(t) = v_DS·i_D was smoothed with a Savitzky–Golay filter and integrated with the trapezoidal rule to get switching energy.
- **Check against the textbook method:** we compared the integrated energy with the triangular approximation. The triangle method overestimated turn-off loss by more than 2× (0.140 W vs 0.059 W), because the real power waveform only peaks briefly near the voltage overshoot.

## Task 1 – Baseline characterization
- **Switching frequency:** 15.2 kHz measured, against 15 kHz calculated from R_T·C_T. The controller regulates the output with duty cycle only.
- **Turn-on:** almost lossless. The converter runs in discontinuous conduction mode, so the MOSFET turns on at close to zero current.
- **Losses at a 50 Ω load:** conduction loss 0.093 W (I_D,rms = 0.79 A, R_DS(on) = 0.15 Ω) and turn-off loss 0.059 W, giving **0.152 W total**.

<p align="center">
  <img src="figures/turnoff_original.png" width="420" alt="Original turn-off waveform">
  <img src="figures/onstate.png" width="420" alt="On-state voltage and current">
</p>

## Task 2–3 – Reducing switching losses and thermal check
- **Options considered:** a snubber (moves the loss rather than removing it), a lower switching frequency (not allowed), soft switching (needs a topology change) and a **lower gate resistance**. We chose the gate resistance.
- **Turn-off after the change:** 195 ns and 0.56 µJ, a turn-off loss of 8.5 mW. The trade-off is a **higher V_DS overshoot, 68 → 98 V**, which is still well below the 200 V rating.
- **Total MOSFET loss:** 0.152 → 0.098 W.
- **Junction temperature:** with Rθ = 63.5 °C/W, the estimate drops from 34.6 °C to 31.2 °C at 25 °C ambient.
- **Maximum switching frequency:** solving P_on + E_sw·f_sw ≤ (60 °C − T_a)/Rθ gives about **830 kHz** before the junction reaches 60 °C. This is only an estimate from a simplified model.

<p align="center">
  <img src="figures/turnoff_rg15.png" width="520" alt="Turn-off waveform with 15 ohm gate resistance">
</p>

## Task 4 – Transformer losses
- **Turns:** about 39, found from the measured di/dt and the inductance factor A_L of the ETD29 core.
- **Copper loss: 92 mW.** Winding resistance was calculated from the measured wire diameter and the mean turn length.
- **Peak flux density:** B_max ≈ 0.18 T.
- **Core loss: 137 mW.** The datasheet has no 15 kHz curve, so we fitted a Steinmetz exponent (α ≈ 1.39) to the 25 kHz and 200 kHz loss curves and extrapolated down to 15 kHz.

## Task 5–6 – DC-link layout and snubber design
- **Long DC-link:** replacing the tight DC-link connection with 2 m cables adds parasitic loop inductance. With di/dt ≈ 6.7 A/µs at turn-off, the overshoot rose to **140 V** with strong ringing.
- **Snubber capacitor:** C_s = I_D,peak·t_fi/V_DS ≈ 5.6 nF. We used the nearest available value, 4.7 nF.
- **Snubber resistor:** R_s was chosen so the capacitor discharges to 10 % within the 25.5 µs on-time, giving at most 2 kΩ. We used 220 Ω and checked that the extra peak discharge current through the MOSFET stays low (1.47 A against an 18 A rating).
- **Result:** peak V_DS **55 V**, with resistor loss 0.049 W, well within the 0.5 W limit.
- **Trade-off:** the slower turn-off (498 ns) increases MOSFET turn-off loss. The snubber is a stress and EMI fix, not an efficiency fix.

<p align="center">
  <img src="figures/turnoff_long_dclink.png" width="420" alt="Turn-off with 2 m DC-link cable">
  <img src="figures/turnoff_snubber.png" width="420" alt="Turn-off with snubber">
</p>
<p align="center"><em>Left: 2 m DC-link cable, peak about 140 V. Right: with the RCD snubber, peak about 55 V.</em></p>

## Task 7 – Output voltage control
The error amplifier inside the UCC3801 had no integral action, so there was a steady-state error under load. We added C5 = 10 nF (calculated 10.5 nF) between FB and COMP, which places the integrator pole about a decade below the switching frequency. The output then held **14.81 V at all three load settings**, where it had drifted by about 1 V before.

## Task 8 – Hold-up time
- **Measured:** after the input is disconnected, the output stays in regulation for **16.3 ms**.
- **Calculated:** the energy stored in the 330 µF input capacitor at 22 V (79.8 mJ) delivered at 4.5 W output gives 17.7 ms.
- **Difference:** under 10 %. The calculation leaves out converter losses and the controller's minimum operating voltage.

<p align="center">
  <img src="figures/holdup.png" width="520" alt="Hold-up time measurement">
</p>

---

## Credits
Olle Pettersson Ihse, Oscar Nyström, Tristan Röwekamp. Lab board, schematic and task description by the ENM071 course team, Department of Electrical Engineering, Chalmers. Reference: Mohan, Undeland and Robbins, *Power Electronics: Converters, Applications and Design*.
