# Three-Stage NMOS Amplifier (PSpice)

**Course:** Analog Electronic Circuits (05123513), Tel Aviv University
**Partner:** [Juan Shehady](https://www.linkedin.com/in/juan-shehady-01687425a/)

Final project for the course: the design, hand analysis and simulation of a three-stage NMOS amplifier with a single-ended input and a differential output, built and verified in OrCAD PSpice.

## Requirements

The design targets were derived from the sum of the authors' ID numbers.

| Parameter | Requirement |
| --- | --- |
| I/O configuration | Single-ended input, differential output |
| Midband gain $A_M$ | 42 dB |
| Cutoff frequencies $f_1$ / $f_2$ | 10 kHz / 1 MHz |
| Slopes $M_1$ / $M_2$ | +40 dB/dec / −20 dB/dec |
| Output resistance $R_{out}$ | 22 kΩ |
| Power dissipation | $P_{total} < 0.1$ W |
| Tested frequency range | 100 Hz – 100 MHz |

## Circuit architecture

A gain of about 125 (linear) with a differential output called for three stages:

1. **Common source with partial degeneration.** Takes the single-ended input. The source resistor is split and partly bypassed, so the AC gain can be tuned without moving the DC bias point.
2. **Common source, fully bypassed.** Supplies the rest of the gain; the source resistor is fully bypassed to maximise AC gain.
3. **Differential pair with a current mirror.** Converts the signal to a differential output. The current-mirror tail source stabilises the bias current, improves symmetry and CMRR, and steadies the DC output voltages.

## Results (from the report)

- **DC:** all transistors operate in saturation.
- **Frequency response:** band-pass, with a midband gain of ≈ 41.9 dB (within the 5 % tolerance of 42 dB).
- **Cutoffs:** −3 dB at 10 kHz and 1 MHz, with slopes of 40 dB/dec and −20 dB/dec as designed.
- **Output resistance:** 22 kΩ differential across the band.
- **Power:** ≈ 1.829 mW in total, well under the 0.1 W limit.

## Files

| File | Contents |
| --- | --- |
| `report.pdf` | Full report: requirements, hand analysis, simulations |
| `pspice-project.zip` | OrCAD Capture / PSpice project (schematic, simulation profile, plots) |

## Tools

- OrCAD Capture and PSpice Designer
- NMOS model with custom parameters: $V_{TH} = 0.5$ V, $K_P = 2$ mA/V², $\lambda = 0$

## How to open

1. Unzip `pspice-project.zip`.
2. Open `analog_proj_was_juan/ANALOG_PROJ_WAS_JUAN.opj` in OrCAD Capture.
3. Select the `WJ sim` simulation profile and run it in PSpice.
