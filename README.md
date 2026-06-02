# Energy Meter PCB — OhmSprint 2026

A single-phase energy meter designed and built for the **OhmSprint competition** (Belgrade, April–May 2026). The board handles AC current sensing, energy measurement, microcontroller processing, and Bluetooth data output — all on a compact 2-layer PCB within a sub-€50 BOM.

---

## Block Diagram

```
AC Mains
   │
   ├──► [SCT013 Current Transformer] ──► Analog front-end ──► ATM90E26
   │                                                               │
   └──► [Voltage divider / transformer input]  ───────────────────┘
                                                                   │ SPI
                                                          STM32F373C8Tx
                                                                   │ UART
                                                         BH70BLE5LFC2 (BT)
```

---

## Hardware Overview

### Key ICs

| Component | Role |
|-----------|------|
| **STM32F373C8Tx** | Main MCU — SPI master, UART, peripheral control |
| **ATM90E26** | Single-phase energy metering IC — active/reactive power, RMS voltage/current, frequency |
| **BH70BLE5LFC2-DB03AA** | Bluetooth LE module — serial data output |
| **AP7380 / MIC5219** | LDOs — 3.3V digital and 3.3V analog rails |
| **1N4007** | Input rectifier diode for voltage rail reduction |

### Sensing

- **Current:** SCT013 non-invasive current transformer connected via a 2-pin JST connector (J2) with a burden resistor network (R2, R3) and biasing to mid-supply
- **Voltage:** Resistive divider on the AC line input (J1) feeding the ATM90E26 voltage channel

### Power Supply

- Input from AC mains through a barrel/screw connector
- Series diode (D1, 1N4007) for voltage reduction
- Dual LDO output: **3.3V digital (DVDD)** and **3.3V analog (AVDD)** with isolated ground planes to reduce ADC noise
- Bulk and decoupling capacitors on both rails

### PCB

- **2-layer**, 80 × 60 mm
- Designed in **KiCad 10**
- Isolated analog and digital ground planes under the ATM90E26
- SPI lines kept short between STM32 and ATM90E26
- 4 mounting holes (H1–H4)

---

## Schematic Sections

The schematic is organized into four functional blocks:

- **NAPAJANJE** — Power supply (AC input, rectifier, LDOs, decoupling)
- **ULAZ STRUJNOG TRANSFORMATORA** — SCT013 current transformer input and analog conditioning
- **ATM CHIP** — ATM90E26 metering IC with SPI interface and reference components
- **MCU** — STM32F373C8Tx with supporting passives, boot config, and UART/SPI routing
- **BT MODULE** — BH70BLE5LFC2 Bluetooth LE module connected via UART2

---

## Repository Structure

```
├── OhmSprint_V1.kicad_sch     # Schematic
├── OhmSprint_V1.kicad_pcb     # PCB layout
├── OhmSprint_V1.kicad_pro     # KiCad project file
├── OhmSprint_V1.kicad_prl     # Local project settings
├── Gerber files/              # Manufacturing outputs
├── Drill files/               # Drill/excellon files
├── Footprints/                # Custom footprints
├── Symbols/                   # Custom schematic symbols
└── 3D_models/                 # 3D component models
```

---

## Tools

- **KiCad 10** — schematic capture and PCB layout
- **OhmSprint Competition** — Apr 2026 – May 2026, Belgrade

---

## Status

PCB design complete. Firmware development in progress (STM32 HAL, SPI communication with ATM90E26).
