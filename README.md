
# SKY130 One-Hot Standard-Cell Design & Physical Verification

**Technology:** SKY130 130 nm CMOS  
**Tools:** Cadence Virtuoso | Spectre | Pegasus | Quantus | ADE Explorer  
**Focus:** Custom CMOS Standard-Cell Design, Physical Verification, Parasitic Extraction, and Post-Layout PPA Characterization

## Project Overview

This project presents the transistor-level design, physical layout, verification, and post-layout characterization of a 3-input One-Hot CMOS logic cell using SKY130 130 nm technology.

The One-Hot Gate produces a HIGH output when exactly one of its three inputs is HIGH. The circuit was implemented using 24 transistors and designed to meet the physical constraints of a SKY130 9-track standard-cell architecture.

The project covers the following stages:

- CMOS transistor-level schematic design and transistor sizing
- Custom standard-cell layout implementation
- Design Rule Checking (DRC) and Layout Versus Schematic (LVS)
- Parasitic extraction using Cadence Quantus
- Post-layout propagation-delay characterization
- Switching-power and static leakage-power measurements
- Exhaustive functional verification using a Spectre vector-file testbench

---

## 1. Circuit Design

### Logic Function

The 3-input One-Hot Gate produces an output of 1 only when exactly one input is 1.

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
| Technology | SKY130 (130 nm CMOS) |
| Logic Function | 3-input One-Hot |
| Transistor Count | 24 (12 PMOS + 12 NMOS) |
| Supply Voltage | 1.8 V |
| Logic Implementation | Complementary CMOS |
| Cell Architecture | SKY130 9-track standard-cell-compatible layout |
| Layout Width | 8.74 µm |
| Layout Height | 4.14 µm |
| Cell Boundary Area | 36.1836 µm² |

The circuit uses complementary input signals and an output inverter to implement the required logic function.

### Transistor-Level Schematic

![One-Hot Gate Schematic](images/schematic.png)

The transistor-level schematic was implemented using SKY130 NMOS and PMOS devices in Cadence Virtuoso.

Transistor-sizing experiments were performed to investigate rising and falling propagation delays while maintaining compatibility with the physical layout constraints.

---

## 2. Custom Standard-Cell Layout

The transistor-level circuit was implemented as a custom physical layout using Cadence Virtuoso.

The layout was designed to satisfy the physical requirements of the SKY130 9-track standard-cell architecture.

### Layout Constraints

- Fixed standard-cell height of 4.14 µm
- Power and ground rail placement compatible with the standard-cell architecture
- Pin positions aligned with the required placement grid
- Routing using permitted poly, LI1, and Metal1 layers
- Transistor placement and interconnections consistent with the schematic
- Cell boundary and pin-access considerations for standard-cell integration

### Completed Layout

![One-Hot Gate Layout](images/layout.png)

### Cell Dimensions

| Parameter | Value |
|---|---|
| Width | 8.74 µm |
| Height | 4.14 µm |
| Cell Boundary Area | 36.1836 µm² |

The cell boundary area was calculated as:

**Area = Width × Height**

**Area = 8.74 µm × 4.14 µm = 36.1836 µm²**

### Abstract View

![One-Hot Gate Abstract View](images/abstract.png)

An abstract view was generated to represent the cell boundary and physical pin-access information for standard-cell integration.

---

## 3. Physical Verification — DRC and LVS

Physical verification was performed using Cadence Pegasus to check the custom layout against the process design rules and the intended transistor-level schematic.

### Design Rule Check (DRC)

The completed layout passed DRC with zero reported violations.

![DRC Verification Results](images/drc.png)

**Result: DRC Clean — 0 violations**

### Layout Versus Schematic (LVS)

LVS was performed to verify that the extracted layout connectivity matched the transistor-level schematic.

![LVS Verification Results](images/lvs.png)

**Result: LVS Clean — Schematic and Layout Match**

These checks were completed before post-layout characterization.

---

## 4. Parasitic Extraction

After physical verification, parasitic extraction was performed using Cadence Quantus.

The extracted circuit accounts for layout-dependent parasitic effects associated with the physical interconnections and device structures.

### Extracted View

![Extracted Layout View](images/extracted_view.png)

The extracted representation was used for post-layout Spectre simulations to evaluate circuit behavior including layout parasitics.

---

## 5. Post-Layout Timing Characterization

Propagation-delay characterization was performed using Cadence Spectre and ADE Explorer.

A total of **18 input-transition cases** were evaluated to characterize the One-Hot Gate's timing behavior.

Propagation delay was measured using the 50% supply-voltage crossing points of the relevant input and output waveforms.


At a supply voltage of 1.8 V, the 50% threshold is:

**V(50%) = VDD / 2 = 1.8 V / 2 = 0.9 V**


### Propagation Delay Results

| Delay Metric | Minimum | Maximum |
|---|---:|---:|
| Low-to-High (tPLH) | 115.3 ps | 292.6 ps |
| High-to-Low (tPHL) | 188.1 ps | 368.6 ps |

**Worst-case measured propagation delay: 368.6 ps**

The maximum high-to-low propagation delay was observed for:

```text
010 → 011
```

The timing results were obtained from the parasitic-extracted circuit and reflect the simulated post-layout behavior.

---

## 6. Post-Layout Power Characterization

Power characterization was performed using Cadence Spectre by measuring the supply current under different input-transition conditions.

### 6.1 Switching-Power Estimates

Switching-power estimates were obtained for the 18 input-transition cases used in timing characterization.

| Output Transition | Minimum | Maximum |
|---|---:|---:|
| Low-to-High | 286.1 nW | 664.6 nW |
| High-to-Low | 331.4 nW | 609.2 nW |

**Maximum switching-power estimate: 664.6 nW**

The maximum was observed for:

```text
011 → 001
```

The estimates were obtained using defined switching measurement windows and normalized to a 50 ns period.

The measured values were not independently leakage-subtracted. Therefore, they are reported as switching-window average supply-power estimates rather than isolated dynamic-power measurements.

### Delay and Power Characterization Results

![Post-Layout Delay and Power Results](images/delay_power_results.png)

### 6.2 Static Power

Static power was characterized by holding the circuit inputs at constant logic levels and measuring the settled supply current.

All eight input combinations were evaluated.


The static power was calculated using:

**P(static) = VDD × I(leakage)**


### Static Power Results

| Metric | Value |
|---|---:|
| Minimum Static Power | 0.6396 nW |
| Maximum Static Power | 2.393 nW |

The maximum static power occurred for:

```text
ABC = 100
```

### Static Power Characterization

![Static Power Results](images/static_power_results.png)

---

## 7. Exhaustive Functional Verification

A Spectre vector-file test bench was adapted from a reference template and configured to exhaustively verify all eight input combinations of the One-Hot Gate against the expected truth table.

The testbench applies all eight possible input combinations and compares the simulated output against the expected One-Hot truth table.

### Vector Testbench Configuration

The vector file includes:

- Input and expected output vector definitions
- Input rise and fall timing parameters
- Logic HIGH and LOW voltage levels
- Output voltage thresholds
- Output comparison timing windows

### Spectre Vector File

The vector file used for exhaustive testing is available in this repository:

**[View one_hot.vec](simulation/one_hot.vec)**

The file defines the inputs `A`, `B`, `C`, the expected output `Y`, and all eight One-Hot truth-table combinations.

### Functional Verification Results

| Verification Metric | Result |
|---|---|
| Input Combinations | 8 |
| Expected Function | One-Hot Truth Table |
| Comparison Errors | 0 |
| Spectre Simulation Errors | 0 |
| Spectre Simulation Warnings | 0 |

### Exhaustive Test Results

![Spectre Exhaustive Functional Verification](images/exhaustive_test.png)

**Result: All 8 input combinations verified with 0 comparison errors.**

---

## 8. Summary of Measured Results

| Metric | Result |
|---|---|
| Technology | SKY130 130 nm CMOS |
| Supply Voltage | 1.8 V |
| Logic Function | 3-input One-Hot |
| Transistor Count | 24 |
| Standard-Cell Height | 4.14 µm |
| Cell Boundary Area | 36.1836 µm² |
| Minimum Low-to-High Delay | 115.3 ps |
| Maximum Low-to-High Delay | 292.6 ps |
| Minimum High-to-Low Delay | 188.1 ps |
| Maximum High-to-Low Delay | 368.6 ps |
| Maximum Switching-Power Estimate | 664.6 nW |
| Minimum Static Power | 0.6396 nW |
| Maximum Static Power | 2.393 nW |
| DRC | Clean — 0 violations |
| LVS | Clean — Schematic and Layout Match |
| Parasitic Extraction | Completed using Cadence Quantus |
| Exhaustive Functional Verification | 8/8 combinations passed |
| Spectre Comparison Errors | 0 |

The reported timing and power measurements correspond to the tested post-layout simulation conditions. These results should not be interpreted as full multi-process-corner characterization or full-chip physical-design signoff.

---

## 9. Repository Structure

```text
SKY130-One-Hot-Standard-Cell-Design/
├── README.md
├── docs/
│   └── One_Hot_Gate_Project_Report.pdf
├── images/
│   ├── schematic.png
│   ├── layout.png
│   ├── abstract.png
│   ├── drc.png
│   ├── lvs.png
│   ├── extracted_view.png
│   ├── delay_power_results.png
│   ├── static_power_results.png
│   └── exhaustive_test.png
└── simulation/
    └── one_hot.vec
```

---

## 10. Project Documentation

The detailed project report contains:

- CMOS schematic and testbench
- Custom physical layout and cell dimensions
- DRC and LVS verification
- Abstract and parasitic-extracted views
- Propagation-delay characterization
- Switching and static-power measurements
- Exhaustive functional testing and Spectre simulation logs
- Extracted netlist documentation

**[View Full One-Hot Gate Project Report (PDF)](docs/One_Hot_Gate_Project_Report.pdf)**

This repository documents the completed design through its report, verification screenshots, simulation measurements, and Spectre vector testbench.

Native Cadence schematic and layout database files are not included.

---

## 11. Tools and Technologies

| Tool | Application |
|---|---|
| Cadence Virtuoso | Transistor-level schematic design and custom standard-cell layout |
| Cadence Spectre | Transient simulation, functional verification, timing and power characterization |
| Cadence ADE Explorer / Maestro | Testbench configuration, simulation setup, and measurement analysis |
| Cadence Pegasus | Design Rule Checking and Layout Versus Schematic |
| Cadence Quantus | Parasitic extraction |
| SKY130 PDK | CMOS devices, layout design rules, and process technology |

---

## 12. Key Technical Outcomes

This project demonstrates transistor-level physical implementation and verification of a custom CMOS standard cell.

Key outcomes include:

- Designed and implemented a functional 24-transistor One-Hot CMOS gate.
- Created a 36.1836 µm² custom layout compatible with SKY130 9-track standard-cell constraints.
- Achieved DRC-clean and LVS-clean physical verification.
- Performed parasitic extraction and post-layout circuit simulation.
- Characterized rising and falling propagation delays across 18 input-transition cases.
- Measured switching-power estimates and static leakage across input conditions.
- Verified all eight logic combinations using a Spectre vector-based testbench with zero comparison errors.

The completed design demonstrates a custom standard-cell implementation workflow, from CMOS schematic capture and physical layout through verification, parasitic extraction, and post-layout power, performance, and area characterization.
