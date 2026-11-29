# AI Usage & Verification Note

## 1. Parts Produced with AI Assistance
- **Initial Component Trade-Off Screening:** Used AI to compare integrated RTD-to-digital converters (`MAX31865` vs. discrete PGA + external `ADS124S08`) and active 4–20 mA current-loop protectors (`TPS26610` vs. discrete PTC + TVS).
- **Calculations & Documentation Formatting:** Used AI-assisted Python scripts to verify IEC 60751 Callendar–Van Dusen sensitivity, RSS vs. worst-case error budgets across −40 °C to +70 °C, power-rail efficiency/dropout dissipation, and diagram/report formatting.

## 2. How Outputs Were Verified
- **Schematic & PCB Cross-Check:** Every reference designator, component value, net connection, footprint, and 4-layer stackup parameter was checked directly against `4-channel_Acquisition_Board_PCB/4-channel_Acquisition_Board_PCB.kicad_sch`, the exported BOM/netlist, and `kicad-cli` renders.
- **Primary Manufacturer Datasheet Verification:** Every electrical limit (`LMR16030` `V_FB = 0.750 V` and `R_T = 49.9 kΩ → 500 kHz`, `MAX31865` `±0.05% FS` accuracy and `±45 V` input protection, `TPS26610` `MODE = GND` 32/40 mA current limit, `AO3401A` `V_GS = ±12 V`, `SMAJ24A` `V_C = 38.9 V`, `TPS7A2033` `7 µV_RMS` / `95 dB PSRR`, `ADS1118` `±2.048 V FSR`, `STM32G431CBT6` Run-mode `I_DD`) was verified against official manufacturer datasheets.

## 3. Where AI Suggestions Were Overridden
1. **RTD Wiring Topology & Continuous Excitation:** AI initially assumed a 3-wire RTD cable model with continuous bias excitation. Checking the schematic (`FORCE2` tied to `GND`, 4-pin terminals `F+, S+, S-, F-`, and `0 Ω` option resistors `R10/R14`, `R11/R15`) showed the hardware supports 4-wire Kelvin (DNP) or 2-wire (`0 Ω` fitted). The AI model was overridden in favor of 4-wire Kelvin (`R10/R14/R11/R15` DNP) to eliminate lead-resistance error and 15% duty-cycle one-shot `V_BIAS` polling to cut RTD self-heating from `+1.01 °C` (continuous) to `+0.15 °C`.
2. **High-Side P-MOSFET Gate Rating on `Q1` (`AO3401A`):** AI initially assumed a standard `±20 V` `V_GS` rating for the 24 V reverse-polarity P-FET. Checking Alpha & Omega's `AO3401A` datasheet revealed `V_GS(abs max) = ±12 V`, requiring a 10 V Gate–Source Zener clamp (alongside Drain/Source orientation and downstream `C2` placement in Rev 1.1).
3. **ESD Diode Placement on the 4–20 mA Loop (`D4/D6`):** AI initially treated `ESD9B5.0ST5G` (5.0 V standoff) as protecting the `ADS1118` ADC inputs. Schematic verification showed `D4/D6` sit on field nodes `IN1+/IN2+` ahead of `TPS26610`, which limits the `±50 V` miswire rating above ~5.8 V; this was corrected and documented for Rev 1.1 relocation to `I1+/I2+`.

## 4. Reference Datasheets
1. Analog Devices, *MAX31865 RTD-to-Digital Converter* (Rev. 2): https://www.analog.com/media/en/technical-documentation/data-sheets/MAX31865.pdf
2. Texas Instruments, *LMR16030 60-V, 3-A Step-Down Converter* (SNVSAH9B): https://www.ti.com/lit/ds/symlink/lmr16030.pdf
3. Texas Instruments, *ADS1118 16-Bit, 860-SPS ΔΣ ADC* (SBAS457F): https://www.ti.com/lit/gpn/ADS1118
4. Texas Instruments, *TPS2661x 50-V 4–20 mA Loop Protector* (SLVSFE3C): https://www.ti.com/lit/ds/symlink/tps2661.pdf
5. Alpha & Omega Semiconductor, *AO3401A 30-V P-Channel MOSFET* (Rev. 3.1): https://www.aosmd.com/pdfs/datasheet/AO3401A.pdf
6. Littelfuse, *SMAJ Series 400 W TVS Diode (SMAJ24A)*: https://www.littelfuse.com/media?resourcetype=datasheets&itemid=75e32973-b177-4ee3-a0ff-cedaf1abdb93&filename=smaj-datasheet
7. onsemi, *ESD9B5.0ST5G Bidirectional ESD Protection* (ESD9B-D): https://www.onsemi.com/pub/Collateral/ESD9B-D.PDF
8. Texas Instruments, *TPS7A20 300-mA Ultra-Low-Noise LDO* (SBVS338H): https://www.ti.com/lit/ds/symlink/tps7a20.pdf
9. STMicroelectronics, *STM32G431x6/x8/xB Datasheet (DS12589 Rev. 6)*: https://www.st.com/resource/en/datasheet/stm32g431c6.pdf
10. STMicroelectronics, *ESDALC6V1-1U2 ESD Protection Datasheet*: https://www.st.com/resource/en/datasheet/esdalc6v1-1u2.pdf
