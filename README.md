# Analog IC Design Portfolio

A portfolio of transistor-level analog CMOS design work documented using Cadence Virtuoso, device characterization, analytical sizing and simulation.

## Project overview

### 1. CMOS Two-Stage Operational Amplifier — 180 nm

A CMOS two-stage operational amplifier implemented in a 180 nm technology node.

- **Technology:** 180 nm CMOS
- **EDA:** Cadence Virtuoso
- **Existing project:** [Design and Verification of a CMOS Two-Stage Operational Amplifier in 180 nm Technology](https://github.com/thakur-rohit-8651/-Design-and-Verification-of-a-CMOS-Two-Stage-Operational-Amplifier-in-180nm-Technology)

The existing project is linked as the original reference. Its source files are not copied into this repository because the previous GitHub account is currently inaccessible.

### 2. Fully Differential Folded-Cascode Amplifier — gpdk045

A fully differential folded-cascode amplifier designed for the EE 610 Analog IC Design assignment. The documentation covers device characterization, hand calculations, initial transistor sizing, current-mirror bias generation, CMFB implementation, temperature-corner analysis and a single-ended configuration.

#### Design specifications

| Parameter | Specification |
|---|---:|
| Process design kit | gpdk045 |
| Supply voltage | 1 V |
| Load capacitance | 1 pF at each output |
| DC gain | > 40 dB |
| Gain-bandwidth product | > 50 MHz |
| Input common-mode range | 0.6 V to 1.0 V |
| Power consumption | As low as possible |

#### Results stated in the assignment report

| Metric | Reported value | Qualification |
|---|---:|---|
| Differential low-frequency gain | ~41.76 dB | Value in the captions/discussion for the differential AC response (Figures 8 and 10). |
| Input-pair transconductance | 647 µS | Taken from the DC operating-point results stated in the report. |
| Gain-bandwidth product | ~103 MHz | First-order estimate from (g_{m1}/(2\pi C_L)); not claimed as the measured unity-gain frequency. |
| Single-ended low-frequency gain | ~42.57 dB | Reported for the single-ended configuration (Figure 13). |

> **Reporting note:** The report states 42.56 dB in the paragraph before Figure 7, whereas the Figure 8 caption and later discussion state approximately 41.76 dB. This README uses the figure-caption value and records the discrepancy rather than treating the numbers as identical. The ~103 MHz GBW is an analytical estimate; the report says the actual 0 dB crossing should be confirmed from the simulated frequency response. The report also notes that output common-mode accuracy, transistor operating regions and CMFB-loop stability should be checked separately.

## Folded-cascode documentation

| Folder | Report content |
|---|---|
| [Design-Calculations](Design-Calculations/README.md) | Folded-cascode topology and handwritten design derivations (report pages 2–11) |
| [Bias-Generation](Bias-Generation/README.md) | Device-characterization plots, sizing calculations and bias schematics (pages 12–15) |
| [CMFB](CMFB/README.md) | Resistor-based and resistorless common-mode feedback (pages 16–19) |
| [Temperature-Analysis](Temperature-Analysis/README.md) | Differential gain response at -40 °C, 27 °C and 125 °C (pages 20–21) |
| [Single-Ended-Configuration](Single-Ended-Configuration/README.md) | Single-ended schematic and AC response (pages 22–23) |

## Tools and design topics

- Cadence Virtuoso
- gpdk045 PDK
- MOS device characterization using (g_m/I_D), intrinsic gain and (I_D/W)
- Fully differential folded-cascode amplifier design
- Current-mirror bias generation
- Common-mode feedback (CMFB)
- AC and temperature-corner analysis

## Author

**Rohit Kumar**  
EE 610 — Analog IC Design

---

This repository contains academic design documentation. Foundry PDKs, transistor model files and other proprietary technology files are not included.
