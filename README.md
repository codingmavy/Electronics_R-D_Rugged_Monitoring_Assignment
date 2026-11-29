# Substation 4-Channel Data Acquisition Board (2× PT100 + 2× 4–20 mA)

**Rugged Monitoring | GBPUAT Pantnagar Campus Hiring 2026–27 | Electronics R&D Take-Home Assignment**  
**Author:** Kshitiz Srivastava | **Supply:** 24 V DC Station Bus | **Operating Ambient:** −40 °C to +70 °C

---

## Repository Contents

| Deliverable | File | Description |
|---|---|---|
| **6-Page Design & Verification Report (PDF)** | [Substation_4Ch_Acquisition_Board_Report.pdf](./Substation_4Ch_Acquisition_Board_Report.pdf) | Complete 6-page report covering architecture, block diagram, detailed channel schematics, PT100 error budget, protection & power analysis, short BOM, AI note, and datasheet references |
| **KiCad Schematic & 4-Layer PCB** | [4-channel_Acquisition_Board_PCB/](./4-channel_Acquisition_Board_PCB/) | Production KiCad 10 project (`.kicad_sch`, `.kicad_pcb`, `.kicad_pro`), 94.0 × 63.3 mm 4-layer FR4 (`F.Cu / In1.Cu GND / In2.Cu +3V3 / B.Cu`) |
| **Two-Channel Short BOM (CSV)** | [BOM_Two_Channels.csv](./BOM_Two_Channels.csv) | Bill of Materials for 1× PT100 channel and 1× 4–20 mA channel with MPNs, packages, ratings, and datasheet links |
| **AI Usage & Verification Note** | [AI_Note.md](./AI_Note.md) | Summary of AI-assisted work, verification methodology against KiCad/datasheets, and 3 explicit engineering overrulings |
| **Visual Diagrams** | [docs/](./docs/) | System block diagram (`block_diagram.svg`), KiCad channel schematic crops, and 3D top PCB render |

---

## System Block Diagram & Completed 4-Layer PCB

<p align="center">
  <img src="./docs/block_diagram.svg" alt="System Block Diagram" width="98%"/>
</p>

<br/>

**Completed 4-Layer PCB — 3D Top View (94.0 × 63.3 mm · 4-Layer FR4 · KiCad 10)**

<p align="center">
  <img src="./docs/pcb_3d_top.png" alt="Completed 4-Layer PCB 3D Top View" width="88%"/>
</p>

<br/>

| PT100 Channel 1 (`U7 MAX31865xAP`) | 4–20 mA Channel 1 (`U6 TPS26610` + `U5 ADS1118`) |
|:---:|:---:|
| ![PT100 Ch1 Schematic](./docs/schematic_pt100_ch1.png) | ![4-20 mA Ch1 Schematic](./docs/schematic_4_20ma_ch1.png) |

---

## Key Engineering Results (Verified Against KiCad Netlist & Datasheets)

- **Architecture:** `STM32G431CBT6` (`U4`, 48 MHz HSE) polling dual `MAX31865xAP` (`U7, U8`) PT100 converters and a shared `ADS1118IDGST` (`U5`, 16-bit, ±2.048 V FSR) over SPI1 Mode 1 (`PA5/PA6/PA7` with `~CS_1..3`), powered by `LMR16030PDDAR` (`U1`, 24 V → 4.96 V @ 500 kHz) and `TPS7A2033PDBVR` (`U2`, 5 V → 3.3 V ultra-low-noise LDO).
- **PT100 Accuracy (−40 °C to +70 °C ambient, 0–150 °C IEC 60751 Class A, 4-wire Kelvin with `R10/R14` DNP):**
  - **Typical RSS Error:** **±0.91 °C** (board-only: **±0.79 °C**)
  - **Guaranteed Worst-Case Sum (Uncalibrated):** **±2.00 °C** (board-only: **±1.55 °C**; drops to **±1.14 °C** / **±0.68 °C RSS** after 1-point room-temperature calibration)
  - **Dominant Contributors:** `MAX31865` total accuracy (±0.52 °C), PT100 Class A sensor tolerance (±0.45 °C), and 400 Ω `R_REF` initial tolerance + drift (±0.41 °C + ±0.40 °C).
- **4–20 mA Scaling & Accuracy:** 100 Ω ±0.1% 15 ppm/°C burden shunt (`R7, R9`) develops `0.400 V – 2.000 V` into `ADS1118` (`62.5 µV/LSB = 0.625 µA/LSB`), achieving **±0.155% FS (±0.031 mA)** RSS accuracy, with `TPS26610DDFR` (`MODE = GND`) clamping continuous fault currents to `32 mA typ / 40 mA max`.
- **Total Board Power Dissipation (at 24.0 V DC):**
  - **24 V Station Rail Draw:** **210.1 mW (8.76 mA) typ** / **308.0 mW (12.83 mA) max**
  - **Total Including Loop-Powered Shunts:** **238.9 mW (0.24 W) typ** / **388.0 mW (0.39 W) max** (< +4 °C self-heating across the 4-layer PCB).
- **Design Review & Rev 1.1 Recommendations:** Documented in Section 5.1 of the report — (1) adding a 10 V Gate–Source Zener clamp (`|V_GS| ≤ 10 V` vs. `±12 V` abs max) on `Q1` (`AO3401A`), aligning Drain/Source orientation, and placing `C2` downstream of `Q1`; (2) relocating `D4/D6` (`ESD9B5.0ST5G`) from `IN1+/IN2+` to `I1+/I2+`; (3) tuning `C12/C18` to match crystal `C_L` and resizing the `D3` Schottky footprint.

---

## Verified Manufacturer Datasheets & References

1. Analog Devices, *MAX31865 RTD-to-Digital Converter Datasheet (Rev. 2)* — https://www.analog.com/media/en/technical-documentation/data-sheets/MAX31865.pdf
2. Texas Instruments, *LMR16030 SIMPLE SWITCHER 60-V, 3-A Step-Down Converter Datasheet (SNVSAH9B)* — https://www.ti.com/lit/ds/symlink/lmr16030.pdf
3. Texas Instruments, *ADS1118 16-Bit, 860-SPS, 4-Channel ΔΣ ADC Datasheet (SBAS457F)* — https://www.ti.com/lit/gpn/ADS1118
4. Texas Instruments, *TPS2661x 50-V, Universal 4–20 mA Current-Loop Protector Datasheet (SLVSFE3C)* — https://www.ti.com/lit/ds/symlink/tps2661.pdf
5. Alpha & Omega Semiconductor, *AO3401A 30-V P-Channel MOSFET Datasheet (Rev. 3.1)* — https://www.aosmd.com/pdfs/datasheet/AO3401A.pdf
6. Littelfuse, *SMAJ Series 400 W Surface Mount TVS Diode Datasheet (SMAJ24A)* — https://www.littelfuse.com/media?resourcetype=datasheets&itemid=75e32973-b177-4ee3-a0ff-cedaf1abdb93&filename=smaj-datasheet
7. onsemi, *ESD9B5.0ST5G Bidirectional ESD Protection Diode Datasheet (ESD9B-D)* — https://www.onsemi.com/pub/Collateral/ESD9B-D.PDF
8. Texas Instruments, *TPS7A20 300-mA, Ultra-Low-Noise, Low-IQ, High-PSRR LDO Datasheet (SBVS338H)* — https://www.ti.com/lit/ds/symlink/tps7a20.pdf
9. STMicroelectronics, *STM32G431x6/x8/xB Datasheet (DS12589 Rev. 6) & STM32G4 Reference Manual (RM0440)* — https://www.st.com/resource/en/datasheet/stm32g431c6.pdf
10. STMicroelectronics, *ESDALC6V1-1U2 ESD Protection Datasheet* — https://www.st.com/resource/en/datasheet/esdalc6v1-1u2.pdf
