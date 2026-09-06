# 3-Stage Ring Oscillator — VLSI Design (Microwind)

Design, layout, and simulation of a 3-stage CMOS ring oscillator using **Microwind** on a 90nm/120nm technology node. This project was completed as a special assignment for the VLSI Design course (2EC601CC24) at Nirma University.

## Authors
- Hari Vyas (23BEC063)
- Happy Patel (23BEC062)

**Guided by:** Prof. Purvi Patel, Prof. Vijay Savani
Department of Electronics and Communication Engineering, Institute of Technology, Nirma University

## Overview

A ring oscillator is built from an odd number of inverters connected in a closed feedback loop. With no stable operating state, the circuit self-oscillates. This project covers the complete VLSI design flow for a 3-stage version:

1. Gate-level design (3 NOT gates in a feedback loop)
2. Transistor-level CMOS schematic
3. Stick diagram
4. Physical layout in Microwind
5. Transient simulation and performance extraction
6. Theoretical frequency calculation and comparison with simulation

## Key Results

| Parameter | Value |
|---|---|
| Technology Node | 90nm (layout) / 120nm (delay model) |
| Supply Voltage (V_DD) | 1.2 V |
| NMOS sizing | W = 0.6 µm, L = 0.12 µm |
| PMOS sizing | W = 1.5–1.8 µm, L = 0.12 µm (W_p/W_n ≈ 2.5–3) |
| Oscillation Period (T) | 33 ps |
| Simulated Frequency | 30.3 GHz |
| Theoretical Frequency | 25.2 GHz |
| Avg. Propagation Delay | 5 ps |
| Power Consumption | 0.637 mW |

## Repository Structure

```
.
├── README.md
├── report/
│   └── VLSI_Ring_Oscillator_Report.pdf   # Full assignment report
├── layout/
│   └── ring_oscillator.msk               # Microwind layout file
├── schematic/
│   └── ring_oscillator_schematic.sch     # (if exported separately)
├── images/
│   ├── gate_level_diagram.png
│   ├── transistor_schematic.png
│   ├── stick_diagram.png
│   ├── layout.png
│   └── transient_waveform.png
└── docs/
    └── calculations.md                   # Theoretical frequency derivation
```

Adjust folder names to match what you actually have — see "What to Upload" below.

## Tools Used
- **Microwind** (VLSI layout, schematic capture, and SPICE-level simulation)
- 90nm CMOS technology rule file

## Theory Summary

For N inverter stages, the oscillation period is:

```
T = 2 · N · t_p
f = 1 / T
```

where `t_p` is the average propagation delay of one inverter stage `(t_pHL + t_pLH)/2`. For N = 3 and the measured period of 33 ps, this gives an average per-stage delay of 5 ps and a frequency of ~30.3 GHz.

## References
1. Kang, S. M., & Leblebici, Y. (2002). *CMOS Digital Integrated Circuits: Analysis and Design*, 3rd Edition. McGraw-Hill.
