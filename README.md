# mux-based-4bit-flash_adc
MUX-Based 4-Bit Flash ADC using StrongARM Dynamic Comparators in 180nm CMOS, featuring hierarchical reference selection and reduced comparator architecture.


 1. Project Overview

This project focuses on the design and performance improvement of a 4-bit Flash Analog-to-Digital Converter (ADC) using StrongARM dynamic comparators and multiplexers in 180nm CMOS technology.

The proposed architecture reduces the number of comparators from 15 (in a conventional 4-bit Flash ADC) to 4, helping reduce circuit area and hardware complexity.

## 2. Objectives

- Design a 4-bit Flash ADC architecture using multiplexers.
- Implement StrongARM dynamic comparators.
- Reduce the number of comparators.
- Simulate and evaluate ADC performance.

## 3. Architecture

- 4 StrongARM dynamic comparators.
- Resistor ladder network generating reference voltages.
- Hierarchical 2:1, 4:1 and 8:1 multiplexer stages.
- CMOS transmission-gate-based multiplexers.
- RS latches for storing comparator decisions.
<img width="876" height="1600" alt="image" src="https://github.com/user-attachments/assets/3d168ad8-bcc2-4c54-8021-4c245e9a2530" />



4. Tools and Technology

- EDA Tool: Cadence Virtuoso
- Technology: 180nm CMOS
- Design Type:Transistor-level circuit design

5. Specifications


6. Project Files

- `schematic/` – Circuit schematics
- `simulation/` – Simulation waveforms
- `results/` – ADC performance results
- `images/` – Block diagrams and project figures

 7. Key Features

- Reduced comparator count.
- Hierarchical reference selection using multiplexers.
- Dynamic comparator operation.
- Reduced hardware complexity.

