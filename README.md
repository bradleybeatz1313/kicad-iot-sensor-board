# 🌡️ IoT Environmental Sensor Board — KiCAD 8

A 4-layer PCB design for an ESP32-S3-based environmental monitoring node. Captures temperature, humidity, barometric pressure, and air quality data over Wi-Fi/BLE.

![Board Status](https://img.shields.io/badge/status-rev_2.1-green)
![KiCAD](https://img.shields.io/badge/KiCAD-8.0-blue)
![License](https://img.shields.io/badge/license-CERN--OHL--S--2.0-orange)

---

![PCB 3D Render](images/pcb-3d-render.png)

## 🖼️ Design Overview

### Schematic
![Schematic Overview](images/schematic-overview.png)

### Power Supply Architecture
![Power Supply Block Diagram](images/power-supply-block-diagram.png)

---

## 📋 Specifications

| Parameter | Value |
|-----------|-------|
| MCU | ESP32-S3-WROOM-1 (N8R2) |
| Sensors | BMP280 (pressure/temp), SHT40 (humidity), CCS811 (eCO2/TVOC) |
| Power | USB-C (5V) → AP2112K-3.3 LDO → 3.3V rail |
| Connectivity | Wi-Fi 802.11 b/g/n, BLE 5.0 |
| PCB | 4-layer, 1.6mm FR4, ENIG finish |
| Dimensions | 45mm × 32mm |
| I2C Bus | 400kHz, 4.7kΩ pull-ups on SDA/SCL |

## 🏗️ Repository Structure

```
├── hardware/
│   ├── schematic/
│   │   ├── iot-sensor-board.kicad_sch       # Top-level schematic
│   │   ├── power-supply.kicad_sch           # Power regulation subcircuit
│   │   └── sensor-interface.kicad_sch       # I2C sensor connections
│   ├── pcb/
│   │   ├── iot-sensor-board.kicad_pcb       # PCB layout
│   │   └── constraints.kicad_dru            # Design rules
│   └── gerbers/                              # Manufacturing output
│       ├── iot-sensor-board-F_Cu.gbr
│       ├── iot-sensor-board-B_Cu.gbr
│       ├── iot-sensor-board-In1_Cu.gbr
│       ├── iot-sensor-board-In2_Cu.gbr
│       ├── iot-sensor-board-F_Mask.gbr
│       ├── iot-sensor-board-B_Mask.gbr
│       ├── iot-sensor-board-F_Silkscreen.gbr
│       ├── iot-sensor-board-Edge_Cuts.gbr
│       └── iot-sensor-board.drl
├── docs/
│   ├── BOM.csv                               # Bill of materials
│   ├── design-notes.md                       # Design decisions and tradeoffs
│   └── assembly-guide.md                     # Assembly instructions
└── images/
    └── (board renders, schematic screenshots)
```

## ⚡ Design Highlights

### Power Supply
- **Input:** USB-C with ESD protection (USBLC6-2SC6)
- **Regulation:** AP2112K-3.3 LDO (600mA, 250mV dropout)
- **Decoupling:** 100nF MLCC at each IC VDD, 10µF bulk on 3.3V rail
- **Current budget:** ~85mA active (Wi-Fi TX), ~15µA deep sleep

### Signal Integrity
- I2C lines routed as differential pair with matched length (±0.5mm)
- Ground plane unbroken under sensor traces
- 4.7kΩ pull-ups calculated for 400kHz with ~25pF bus capacitance
- CCS811 analog section isolated with via stitching

### Stackup
| Layer | Purpose |
|-------|---------|
| F.Cu | Signal + components |
| In1.Cu | GND plane (continuous) |
| In2.Cu | 3.3V power plane |
| B.Cu | Signal + I2C routing |

## 🧪 Validation

- [x] ERC: 0 errors, 0 warnings
- [x] DRC: 0 violations (6/6 mil trace/space, 0.3mm min drill)
- [x] BOM cross-referenced against LCSC/DigiKey availability
- [x] Thermal simulation: LDO junction temp 62°C @ 85mA (within spec)
- [x] I2C signal integrity verified in Ngspice (see `../ngspice-analog-simulations/`)

## 📦 Manufacturing

Gerbers exported for JLCPCB specifications:
- 4-layer, 1.6mm, ENIG, green soldermask
- Minimum trace/space: 6/6 mil
- Minimum drill: 0.3mm
- Castellated edges: No

## 📝 Design Notes

Full design rationale, component selection justification, and thermal analysis available in [`docs/design-notes.md`](docs/design-notes.md).

## 📄 License

Hardware: [CERN-OHL-S-2.0](https://ohwr.org/cern_ohl_s_v2.txt)  
Documentation: [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
