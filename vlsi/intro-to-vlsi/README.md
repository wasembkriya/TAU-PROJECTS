# Intro to VLSI (0512470301), Tel Aviv University, 2026-27: CMOS circuit design assignments

Home assignments from the Intro to VLSI course: transistor-level CMOS design, simulation and physical verification.

## Assignments

- **HW1 – NMOS as a switch:** transient simulation of an NMOS pull-down with a resistive load; measured the ON-state equivalent resistance R<sub>eq</sub> and how it changes with transistor width W (200–500 nm), load resistance R (1–100 kΩ) and supply voltage V<sub>DD</sub> (0.4–1.5 V). Report: [`HW1/HW1_report.pdf`](HW1/HW1_report.pdf)
- **HW2 – Static CMOS complex gates:** pull-up/pull-down network design, duality and Euler-path transistor ordering with stick diagrams; then a 6-input gate Y = NOT(ABC + F + DE) taken through schematic, symbol, layout, DRC, LVS and Quantus parasitic extraction, with a testbench comparing rise/fall times before and after extraction (layout area ≈ 11.1 µm²). Report: [`HW2/HW2_report.pdf`](HW2/HW2_report.pdf)
- **HW3 – Power and delay of an inverter and a NOR gate:** inverter and 2-input NOR driving 10 fF loads at V<sub>DD</sub> = 1.2 V; measured t<sub>pLH</sub>/t<sub>pHL</sub> per input, static, total and dynamic power, and compared PMOS widths W<sub>p</sub> = 240 nm vs. 480 nm (doubling W<sub>p</sub> brings the NOR pull-up delay from ≈128 ps down to ≈70 ps, matching the inverter). Also ran the NOR with both inputs tied as an inverter (parallel pull-down halves t<sub>pHL</sub> to ≈45 ps). Report: [`HW3/HW3_report.pdf`](HW3/HW3_report.pdf)

## Disclaimer

This repository does not contain the full course workspace. Files that include sensitive information, such as personal details, university server paths and account data, or the licensed PDK and its references, were deliberately left out. Screenshots in the reports were edited to hide server details. Layouts, simulation results, logs and tool state files are also not included.

## Coming next

A larger four-person VLSI design project from this course will be added here in the future.

## Tools

- Cadence Virtuoso (schematic and layout editors)
- Spectre simulator
- ADE Maestro (simulation setup and results)
- 45 nm generic PDK. **The PDK itself is not included in this repository.**

## Repository layout

```
HW1/, HW2/, HW3/    final report PDFs (original Virtuoso prints appended at the end)
cadence_lib/HW/     Cadence library: cell schematics, symbols and Maestro setups
```

## Note on the design files

The `.oa` files in `cadence_lib/` are Cadence OpenAccess databases. They open only in Cadence Virtuoso with the matching 45 nm generic PDK installed. Layout views and simulation results are not included.
