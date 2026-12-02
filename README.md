
# SKY130 CMOS Standard-Cell Design: One-Hot Gate

**Technology:** SkyWater 130nm (SKY130)  
**Tools:** Cadence Virtuoso | Spectre | Quantus | Pegasus  
**Focus:** Transistor-Level CMOS Design, Standard-Cell Layout, Physical Verification, Parasitic Extraction, and Post-Layout Characterization

## Project Overview

This project presents the transistor-level design, physical implementation, and post-layout characterization of a 3-input CMOS One-Hot Gate using the SKY130 process.

The gate produces a HIGH output when exactly one of its three inputs is HIGH. The circuit was implemented using 24 transistors and designed to satisfy the physical constraints of a 9-track standard-cell library.

The project covers the complete custom-cell design workflow:

- CMOS schematic design and transistor sizing
- Standard-cell-compatible physical layout
- Design Rule Checking (DRC) and Layout Versus Schematic (LVS)
- Parasitic extraction using Cadence Quantus
- Post-layout delay and power characterization using Spectre
- Functional verification using an exhaustive Spectre vector-file testbench

The One-Hot Gate was developed as part of a two-member academic VLSI project.

---

## 1. Circuit Design

### Logic Function

The One-Hot Gate produces an output of 1 only when exactly one of its inputs is 1.

**Boolean expression:**

```text
Y = AB'C' + A'BC' + A'B'C
```

### Truth Table

| A | B | C | Y |
|---|---|---|---|
| 0 | 0 | 0 | 0 |
| 0 | 0 | 1 | 1 |
| 0 | 1 | 0 | 1 |
| 0 | 1 | 1 | 0 |
| 1 | 0 | 0 | 1 |
| 1 | 0 | 1 | 0 |
| 1 | 1 | 0 | 0 |
| 1 | 1 | 1 | 0 |

### Circuit Specifications

| Parameter | Value |
|---|---|
| Technology | SKY130 |
| Logic Function | 3-input One-Hot |
| Transistor Count | 24 (12 PMOS + 12 NMOS) |
| Supply Voltage | 1.8 V |
| Design Method | Complementary CMOS |
| Cell Architecture | 9-track standard-cell-compatible layout |
| Layout Width | 8.74 µm |
| Layout Height | 4.14 µm |
| Cell Boundary Area | 36.1836 µm² |

The circuit includes input inverters to generate complemented signals and an output inverter to produce the required logic output.

### Transistor-Level Schematic

![One-Hot Gate Schematic](images/schematic.png)

The schematic was implemented in Cadence Virtuoso using SKY130 NMOS and PMOS transistors.

---

## 2. Physical Layout Implementation

The transistor-level schematic was converted into a compact standard-cell layout using Cadence Virtuoso Layout Suite.

The layout was developed to satisfy the physical constraints of the SKY130 9-track standard-cell environment, including:

- Fixed cell height of 4.14 µm
- Standard-cell power and ground rails
- Pin placement aligned to the required grid
- Routing using permitted local interconnect and metal layers
- Transistor placement and interconnect optimization

### Completed Physical Layout

![One-Hot Gate Layout](images/layout.png)

### Cell Dimensions

| Parameter | Value |
|---|---|
| Width | 8.74 µm |
| Height | 4.14 µm |
| Cell Boundary Area | 36.1836 µm² |

The layout was designed to fit the specified standard-cell height while maintaining the required transistor connections and accessible input/output pins.

### Abstract View

![One-Hot Gate Abstract](images/abstract.png)

The abstract view represents the physical cell geometry and pin-access information for use in a standard-cell design environment.

---

## 3. Physical Verification: DRC and LVS

Physical verification was performed using Cadence Pegasus.

### Design Rule Check (DRC)

The completed layout passed DRC with zero reported violations.

![DRC Results](images/drc.png)

**Result: DRC Clean — 0 violations**

### Layout Versus Schematic (LVS)

LVS was performed to verify connectivity consistency between the transistor-level schematic and extracted layout.

![LVS Results](images/lvs.png)

**Result: LVS Clean — Schematic and Layout Match**

---

## 4. Parasitic Extraction

After completing DRC and LVS verification, parasitic extraction was performed using Cadence Quantus.

The extracted design includes layout-dependent parasitic effects for post-layout circuit simulation.

### Extracted Layout View

![Parasitic Extracted View](images/extracted_view.png)

The extracted representation was used in Spectre to characterize the circuit's timing and power behavior after physical implementation.

---

## 5. Post-Layout Timing Characterization

Propagation delay was measured using Cadence Spectre and ADE Explorer.

A total of 18 input transitions were evaluated, covering the single-input transitions that change the One-Hot Gate's output.

Delay was calculated using the 50% supply-voltage crossing points of the input and output waveforms.

For VDD = 1.8 V, the crossing threshold was 0.9 V.

### Propagation Delay Results

| Delay Metric | Minimum | Maximum |
|---|---:|---:|
| Low-to-High (tPLH) | 115.3 ps | 292.6 ps |
| High-to-Low (tPHL) | 188.1 ps | 368.6 ps |

**Worst-case measured propagation delay: 368.6 ps**

The worst-case high-to-low delay occurred for the input transition `010 → 011`.

---

## 6. Post-Layout Power Characterization

Power characterization was performed using Cadence Spectre by analyzing the supply-current waveform.

### Switching-Power Estimates

Switching-power estimates were calculated for the same 18 input transitions used in timing characterization.

| Output Transition | Minimum | Maximum |
|---|---:|---:|
| Low-to-High | 286.1 nW | 664.6 nW |
| High-to-Low | 331.4 nW | 609.2 nW |

**Maximum switching-power estimate: 664.6 nW**

This maximum occurred for the input transition `011 → 001`.

The values were estimated over defined switching windows and normalized to the 50 ns simulation period. They were not independently leakage-subtracted.

### Delay and Switching-Power Results

![Delay and Power Characterization](images/delay_power_results.png)

### Static Power

Static power was measured by holding the three inputs constant and calculating the settled supply power.

All eight possible input combinations were tested.

| Metric | Value |
|---|---:|
| Minimum Static Power | 0.6396 nW |
| Maximum Static Power | 2.393 nW |

The maximum static power occurred for the input combination `ABC = 100`.

### Static-Power Results

![Static Power Characterization](images/static_power_results.png)

---

## 7. Exhaustive Functional Verification

A separate Spectre vector-file testbench was created to validate the One-Hot Gate's logic functionality.

The testbench applied all eight possible input combinations and compared the simulated output against the expected truth table.

### Verification Summary

| Verification Metric | Result |
|---|---|
| Input Combinations | 8 |
| Expected Output | One-Hot truth table |
| Comparison Errors | 0 |
| Spectre Simulation Errors | 0 |
| Spectre Simulation Warnings | 0 |

### Exhaustive Test Results

![Exhaustive Verification Log](images/exhaustive_test.png)

**Result: All 8 input combinations verified with 0 comparison errors.**

---

## 8. Summary of Measured Results

| Metric | Result |
|---|---:|
| Technology | SKY130 |
| Transistors | 24 |
| Cell Boundary Area | 36.1836 µm² |
| Maximum Low-to-High Delay | 292.6 ps |
| Maximum High-to-Low Delay | 368.6 ps |
| Maximum Switching-Power Estimate | 664.6 nW |
| Maximum Static Power | 2.393 nW |
| DRC | Clean |
| LVS | Clean |
| Functional Verification | 8/8 combinations passed |

All timing and power results are based on post-layout Spectre simulations under the tested conditions.

---

## 9. Repository Structure

```text
SKY130-One-Hot-Standard-Cell-Design/
├── README.md
├── docs/
│   └── One_Hot_Gate_Project_Report.pdf
└── images/
    ├── schematic.png
    ├── layout.png
    ├── abstract.png
    ├── drc.png
    ├── lvs.png
    ├── extracted_view.png
    ├── delay_power_results.png
    ├── static_power_results.png
    └── exhaustive_test.png
```

---

## 10. Project Report

The complete academic project report includes the circuit design, physical layout, verification screenshots, parasitic extraction, and timing/power characterization.

**[View Full Project Report (PDF)](docs/One_Hot_Gate_Project_Report.pdf)**

The full team report also includes the separate Majority Gate implementation.

---

## 11. Tools and Technologies

| Tool | Purpose |
|---|---|
| Cadence Virtuoso | Transistor-level schematic and custom layout |
| Cadence Spectre | Circuit simulation and post-layout characterization |
| Cadence ADE Explorer / Maestro | Simulation setup and measurement sweeps |
| Cadence Pegasus | DRC and LVS physical verification |
| Cadence Quantus | Parasitic extraction |
| SKY130 PDK | CMOS process technology and design rules |

---

## 12. Project Attribution

This project was completed as part of VLSI Circuit Design Project 5 at Virginia Tech by Shiva Pandeti and Rohan Muthyala.

The academic project included two circuits: a One-Hot Gate and a Majority Gate.

**My contribution:** One-Hot Gate transistor-level design, physical layout, DRC/LVS verification, parasitic extraction, post-layout delay/power characterization, and functional verification.

The accompanying team report includes results for both circuits.
