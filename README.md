# mux-based-4bit-flash_adc
MUX-Based 4-Bit Flash ADC using StrongARM Dynamic Comparators in 180nm CMOS, featuring hierarchical reference selection and reduced comparator architecture.


 1. Project Overview

## Abstract

A conventional N-bit Flash Analog-to-Digital Converter (ADC) requires \(2^N-1\) comparators, resulting in increased hardware complexity and area as resolution increases. This project presents a 4-bit MUX-based Flash ADC architecture that significantly reduces the comparator count from 15 to just 4.

The proposed architecture uses a resistor ladder consisting of 16 equal resistors to generate 15 reference voltage levels. Instead of connecting each reference level to a dedicated comparator, the architecture employs hierarchical reference selection using multiplexers. The first StrongARM dynamic comparator compares the input voltage Vin with half of the reference voltage V_{ref}/2. Its output controls a 2:1 multiplexer, while subsequent comparator decisions control 4:1 and 8:1 multiplexers. This approach progressively narrows the input voltage range at each comparison stage.

The multiplexers are implemented using CMOS transmission gates, while each comparator consists of a StrongARM dynamic latch followed by an RS latch. The proposed architecture generates the digital output directly from comparator decisions, eliminating the need for a separate thermometer-to-binary encoder.

The design was simulated using Cadence Virtuoso with a 5 V reference voltage, a 1 MHz clock, and a 10 kHz full-scale sinusoidal input. Simulation results demonstrate a Differential Non-Linearity (DNL) ranging from -0.75 to +1.03 LSB and an Integral Non-Linearity (INL) ranging from -0.61 to +0.64 LSB, with no missing codes.

The proposed architecture reduces the comparator count by approximately 73% compared with a conventional 4-bit Flash ADC, demonstrating the potential for reduced circuit area and hardware complexity.

 2. Objectives

- Design a 4-bit Flash ADC architecture using multiplexers.
- Implement StrongARM dynamic comparators.
- Reduce the number of comparators.
- Simulate and evaluate ADC performance.

 3. Architecture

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

5. Specifications:
   <img width="348" height="299" alt="image" src="https://github.com/user-attachments/assets/4f7d93b8-c190-445e-8c48-081293e922c3" />



7. Project Files
 Circuit schematics:
a) TG Schematic and Symbol:
<img width="1280" height="749" alt="image" src="https://github.com/user-attachments/assets/9b1d0800-46d1-4bbb-99a7-45641d3434b1" />

<img width="1280" height="829" alt="image" src="https://github.com/user-attachments/assets/79ddb0d3-5245-4abb-a454-ae000fa8807f" />

b) 2:1 Mux, 4:1 Mux and 8:1 Mux with schematic and symbol:

<img width="1280" height="600" alt="image" src="https://github.com/user-attachments/assets/a83c8de8-e542-4e4e-bad9-8120786a340f" />
<img width="1280" height="608" alt="image" src="https://github.com/user-attachments/assets/ae67d335-012f-43cc-8c95-91dfb25eb5d6" />

<img width="1280" height="600" alt="image" src="https://github.com/user-attachments/assets/44644829-01ee-400b-932f-c7bb86c9966a" />
<img width="1280" height="608" alt="image" src="https://github.com/user-attachments/assets/1e9475aa-5f6c-45fa-b81a-f44266c9cd07" />

<img width="1280" height="600" alt="image" src="https://github.com/user-attachments/assets/481fbe8f-83a8-4794-9d12-8b6d07c6e0d5" />
<img width="1280" height="608" alt="image" src="https://github.com/user-attachments/assets/e62e96e3-7d82-4a78-850a-7208a3f964d9" />

c) StrongARM Dynamic Comparator and RS Latch:
<img width="1280" height="600" alt="image" src="https://github.com/user-attachments/assets/1523038f-b4fb-47ae-9fc5-f8a14626aa5b" />
<img width="1280" height="600" alt="image" src="https://github.com/user-attachments/assets/359fa5c0-d7ad-48b3-b5cd-3d2a3288de91" />

<img width="1280" height="600" alt="image" src="https://github.com/user-attachments/assets/6c18942b-6cb3-424a-b2ff-a5c4a38a496f" />
<img width="1280" height="608" alt="image" src="https://github.com/user-attachments/assets/afdd5c57-0935-4184-a37f-bb00d272c5ee" />
<img width="1280" height="600" alt="image" src="https://github.com/user-attachments/assets/bb1ede5c-dfc6-4b68-8ca4-0aec6421ec89" />
<img width="1280" height="608" alt="image" src="https://github.com/user-attachments/assets/8cf8f80b-8856-496b-92e8-4415a23853d8" />
<img width="1280" height="600" alt="image" src="https://github.com/user-attachments/assets/063bf738-cc71-4a3b-9ac1-0647b2da5bbc" />
main block diagram:
<img width="1280" height="600" alt="image" src="https://github.com/user-attachments/assets/69ed2acc-78c1-4df5-b78f-91230d2de62a" />
test inputs:
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/366f6499-6704-4e74-be9d-7945099996dd" />


d) ADC output using transient analysis:
<img width="1280" height="495" alt="image" src="https://github.com/user-attachments/assets/f4d99f5b-acbf-4b3f-acda-5d8a76c7c57d" />
<img width="1280" height="495" alt="image" src="https://github.com/user-attachments/assets/9039663b-7b38-4707-9ac3-64e4d2a3ca7f" />

offset error checking:
<img width="1280" height="495" alt="image" src="https://github.com/user-attachments/assets/d55f74f4-385b-46c3-a16f-fc0cd2fbbbc1" />


ADC performance results:
ADC Transfer Curve:
<img width="1280" height="858" alt="image" src="https://github.com/user-attachments/assets/d574dcf7-216d-48b1-bf69-723e56d0902e" />

DNL & INL Plot:

<img width="1280" height="858" alt="image" src="https://github.com/user-attachments/assets/c4755441-19a0-4636-b77e-429890c7a888" />
<img width="1280" height="858" alt="image" src="https://github.com/user-attachments/assets/7e8fbf76-6256-47ec-a9eb-303d4e752324" />


 7. Key Features

- Reduced comparator count.
- Hierarchical reference selection using multiplexers.
- Dynamic comparator operation.
- Reduced hardware complexity.

