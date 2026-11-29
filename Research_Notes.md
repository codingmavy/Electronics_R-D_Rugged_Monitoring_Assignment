# Research Notes & Design Rationale

**Project:** Substation 4-Channel Data Acquisition Board (2× PT100 + 2× 4–20 mA)  
**Author:** Kshitiz Srivastava  
**Target Environment:** 24 V DC Substation Bus, −40 °C to +70 °C Ambient

---

## 1. What I Studied & Why I Designed It This Way

### A. 24 V DC Station Bus Front-End & Dual-Stage Power Tree
* **What I Studied:** Substation 24 V DC auxiliary rails experience float voltages (~28 V), inductive switching transients, and accidental reverse-polarity wiring during field commissioning. Directly feeding a 3.3 V LDO from 24 V wastes ~86% power as heat, whereas feeding precision analog ADCs directly from a switching buck introduces switching ripple.
* **Why I Designed It This Way:**
  * **Protection (`Q1`, `D2`, `C2`):** Used a high-side P-FET (`AO3401A`, `R_DS(on) < 50 mΩ`) for low-loss reverse-polarity protection and a unidirectional 400 W TVS (`SMAJ24A`, `V_C = 38.9 V @ 10.3 A`) ahead of the buck converter, leaving 21.1 V of headroom below `U1`'s 60 V operating limit. *(In Rev 1.1 review, identified `AO3401A`'s `±12 V` `V_GS(max)` limit and specified a 10 V Gate–Source Zener clamp, D/S orientation flip, and downstream `C2` placement.)*
  * **Buck + Ultra-Low-Noise LDO (`U1` → `U2`):** Stepped 24 V down to `4.96 V` using `LMR16030PDDAR` (`f_SW = 500 kHz` via `R4 = 49.9 kΩ`), followed by `TPS7A2033PDBVR` (`7 µV_RMS` noise, `95 dB PSRR @ 1 kHz`) to generate a clean `+3V3` rail for the MCU and analog front-ends. Total 24 V rail draw stays at **210.1 mW typ / 308.0 mW max** (< +4 °C PCB self-heating).

### B. 2× PT100 Temperature Channels (IEC 60751 Class A)
* **What I Studied:** IEC 60751 Callendar–Van Dusen curves (`100.000 Ω` at 0 °C to `157.325 Ω` at +150 °C, average slope `0.3822 Ω/°C`), lead-wire resistance errors in 2-wire vs. 3-wire vs. 4-wire Kelvin topologies, ratiometric reference stability, and RTD self-heating under continuous vs. duty-cycled bias excitation.
* **Why I Designed It This Way:**
  * **Integrated Ratiometric AFE (`U7, U8` `MAX31865xAP`):** Selected over a discrete PGA + external ADC to reduce BOM complexity while gaining built-in `±45 V` input fault protection, `82 dB` 50/60 Hz mains rejection, and ratiometric conversion against `R_REF` (`R12, R13 = 400 Ω`, `±0.1%`, `±15 ppm/°C`).
  * **4-Wire Kelvin + 1-Shot Polling:** Left `R10, R11, R14, R15` (`0 Ω`) as DNP for 4-wire Kelvin operation to eliminate multi-meter cable lead errors (`< 10 nA` sense bias), and used 15% duty-cycle 1-shot `V_BIAS` polling to cut RTD self-heating from `+1.01 °C` (continuous) to `+0.15 °C`. Achieved **±0.91 °C RSS** (**±2.00 °C** worst-case uncalibrated; **±1.14 °C** board-only after 1-point calibration).

### C. 2× 4–20 mA Current-Loop Channels
* **What I Studied:** Industrial 4–20 mA loop miswiring hazards (accidental connection to 24 V or 48 V bus, reverse polarity), burden resistor thermal drift, and ADC dynamic range matching.
* **Why I Designed It This Way:**
  * **Active Loop Protection (`U3, U6` `TPS26610DDFR`):** Chosen over a passive polyfuse + TVS because `TPS26610` (`MODE = GND`) withstands `±50 V` miswiring (`±55 V` abs max), blocks reverse polarity (`< 1 µA` leakage), and actively limits continuous fault current to `32 mA typ / 40 mA max`—preventing shunt burnout (`R7, R9` never exceed `4.00 V`). *(Rev 1.1 note: relocate `D4, D6` `ESD9B5.0ST5G` from `IN1+/IN2+` to `I1+/I2+` so `TPS26610` retains full `±50 V` field headroom.)*
  * **Precision Shunt + 16-Bit ΔΣ ADC (`R7, R9` → `U5` `ADS1118IDGST`):** A `100 Ω ±0.1% 15 ppm/°C` shunt maps `4–20 mA` to `0.400–2.000 V`, cleanly utilizing `ADS1118`'s `±2.048 V` internal reference (`62.5 µV/LSB = 0.625 µA/LSB`) for **±0.155% FS (±0.031 mA)** RSS accuracy.

### D. Microcontroller, Bus Architecture & 4-Layer PCB Stackup
* **What I Studied:** Mixed-signal return-path isolation, SPI bus sharing across 3 slaves, and substation EMI immunity.
* **Why I Designed It This Way:**
  * **Single-MCU Shared SPI1 (`U4` `STM32G431CBT6`, `X1` `48 MHz`):** Polls both `MAX31865` ICs (`~CS_1`, `~CS_2`, `~DRDY_1/2`) and `ADS1118` (`~CS_3`) on a single SPI1 Mode 1 bus, with `J5` (SWD) and `J6` (UART `PA9/PA10`) for debug and SCADA/Modbus telemetry.
  * **4-Layer FR4 Stackup (`94.0 × 63.3 mm`):** `L1 (F.Cu)` components/signals, `L2 (In1.Cu)` continuous solid GND plane, `L3 (In2.Cu)` `+3V3` power plane, and `L4 (B.Cu)` secondary signals/GND pour to keep return loops tight and shield analog nodes from the 500 kHz buck stage.

---

## 2. Complete References

### Manufacturer Datasheets
1. **Analog Devices** — *MAX31865 RTD-to-Digital Converter Datasheet (Rev. 2)* (`U7, U8`):  
   https://www.analog.com/media/en/technical-documentation/data-sheets/MAX31865.pdf
2. **Texas Instruments** — *LMR16030 SIMPLE SWITCHER 60-V, 3-A Step-Down Converter Datasheet (SNVSAH9B)* (`U1`):  
   https://www.ti.com/lit/ds/symlink/lmr16030.pdf
3. **Texas Instruments** — *ADS1118 16-Bit, 860-SPS, 4-Channel ΔΣ ADC Datasheet (SBAS457F)* (`U5`):  
   https://www.ti.com/lit/gpn/ADS1118
4. **Texas Instruments** — *TPS2661x 50-V, Universal 4–20 mA Current-Loop Protector Datasheet (SLVSFE3C)* (`U3, U6`):  
   https://www.ti.com/lit/ds/symlink/tps2661.pdf
5. **Alpha & Omega Semiconductor** — *AO3401A 30-V P-Channel MOSFET Datasheet (Rev. 3.1)* (`Q1`):  
   https://www.aosmd.com/pdfs/datasheet/AO3401A.pdf
6. **Littelfuse** — *SMAJ Series 400 W Surface Mount TVS Diode Datasheet (SMAJ24A)* (`D2`):  
   https://www.littelfuse.com/media?resourcetype=datasheets&itemid=75e32973-b177-4ee3-a0ff-cedaf1abdb93&filename=smaj-datasheet
7. **onsemi** — *ESD9B5.0ST5G Bidirectional ESD Protection Diode Datasheet (ESD9B-D)* (`D4, D6`):  
   https://www.onsemi.com/pub/Collateral/ESD9B-D.PDF
8. **Texas Instruments** — *TPS7A20 300-mA, Ultra-Low-Noise, Low-IQ, High-PSRR LDO Datasheet (SBVS338H)* (`U2`):  
   https://www.ti.com/lit/ds/symlink/tps7a20.pdf
9. **STMicroelectronics** — *STM32G431x6/x8/xB Datasheet (DS12589 Rev. 6) & STM32G4 Reference Manual (RM0440)* (`U4`):  
   https://www.st.com/resource/en/datasheet/stm32g431c6.pdf
10. **STMicroelectronics** — *ESDALC6V1-1U2 ESD Protection Datasheet* (`D5`):  
    https://www.st.com/resource/en/datasheet/esdalc6v1-1u2.pdf
11. **TE Connectivity** — *FSM4JSMA Tactile Switch Datasheet* (`SW1, SW2`):  
    https://s3.amazonaws.com/snapeda/datasheet/FSM-4J-SMA_TE_Connectivity.pdf

### Standards & Project Files
12. **IEC 60751:2022** — *Industrial platinum resistance thermometers and platinum temperature sensors* (Class A tolerance & Callendar–Van Dusen coefficients).
13. **IEC 61000-4-2** — *Electromagnetic compatibility (EMC) — Electrostatic discharge immunity test* (±18 kV Level 4 ESD rating on `ESD9B5.0ST5G`; ±8 kV contact on `ESDALC6V1-1U2`).
14. **Project Deliverables:**
    * [Substation_4Ch_Acquisition_Board_Report.pdf](./Substation_4Ch_Acquisition_Board_Report.pdf) — Full 6-page design & verification report.
    * [Total_BOM.csv](./Total_BOM.csv) — Complete 35-line-item / 64-component BOM.
    * [BOM_Two_Channels.csv](./BOM_Two_Channels.csv) — Short 2-channel BOM (1× PT100 + 1× 4–20 mA).
    * [AI_Note.md](./AI_Note.md) — AI tool usage, verification methodology, and engineering overrulings.
