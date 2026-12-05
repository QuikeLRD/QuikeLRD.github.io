---
slug: analizador-transistores
title: BJT and MOSFET Transistor Analyzer
summary: A LabVIEW virtual instrument for measuring and characterizing BJT and MOSFET transistors.
keywords:
  - LabVIEW
  - DAQ
  - BJT
  - MOSFET
  - electrical measurements
---

## What I Did

In collaboration with <a href="https://www.linkedin.com/in/miguel-rendon-marc/" target="_blank" rel="noopener noreferrer">Miguel Rendon</a>, I co-developed a **LabVIEW** virtual instrument for measuring electrical parameters and generating characteristic curves for BJT and MOSFET transistors. The system combines data acquisition (DAQ) hardware with a graphical user interface to automate transistor characterization and display results.

## How It Was Built

We designed a modular **LabVIEW** architecture around an event-driven state machine. This structure enables automated signal sweeps, electrical-parameter calculations, and characteristic-curve visualization. The instrument controls the DAQ hardware, supports simultaneous measurements, and exports results in TDMS format for analysis and data traceability.

## Results

The instrument automatically measures and displays key BJT parameters: `IC`, `IB`, `IE`, `VBE`, `VCE`, `ICSAT`, and `HFE`. It also generates I-V characteristic curves for `IC/VCE`, `IC/VBE`, and `HFE/IC`.

For MOSFETs, it measures `ID`, `ID_ON`, `VDS_ON`, `VGS`, `VRD`, `ICSAT`, and `VRDS_ON`. These measurements and curves support transistor characterization for circuit design.

---
