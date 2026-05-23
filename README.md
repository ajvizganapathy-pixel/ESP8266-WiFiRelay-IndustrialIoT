# ESP8266-WiFiRelay-IndustrialIoT

ESP8266-based WiFi-controlled relay module for industrial IoT and home automation applications. Supports AWS IoT Core integration for cloud-connected control via MQTT.

## Features

- Single-channel relay controlled via WiFi (ESP8266 ESP-01S)
- AWS IoT Core ready — MQTT-based remote switching
- Compact 2-layer PCB with all components included
- Production-ready: full Gerber files + BOM + pick-and-place positions
- Custom KiCad footprint and 3D model libraries included
- Industrial-grade optocoupler isolation (PC817)
- 5V relay coil driven by NPN transistor

## Hardware Used

| Component | Description |
|-----------|-------------|
| ESP8266 ESP-01S | WiFi microcontroller module |
| SRD-05VDC-SL-C | 5V relay (10A/250VAC) |
| PC817 | Optocoupler for isolation |
| AMS1117-3.3 | 3.3V LDO regulator |
| 1N4007 | Flyback diode |
| BC547 / NPN transistor | Relay driver |

## Software Used

- KiCad 7/8 (PCB + Schematic design)
- AWS IoT Core (cloud MQTT broker)
- Arduino IDE / ESP-IDF (firmware)

## PCB Preview

See `images/` folder for reference schematics and layout photos.
See `Industrial Automation Gerber File/` for Altium-format reference gerbers.

## Folder Structure

```
esp8266/
├── wifi relay/              KiCad project (.pro, .sch, .pcb)
│   ├── gerber/              Gerber files for manufacturing (KiCad export)
│   └── production/          BOM, designators, pick-and-place positions
├── Industrial Automation    Altium-format gerbers (earlier revision)
│   Gerber File/
├── libraries/               Custom KiCad footprint libraries
├── 3d models/               STEP 3D models for components
├── docs/                    Datasheets (ESP-01S, relay module)
└── images/                  Reference schematics and photos
```

## Setup Instructions

1. Open `wifi relay/wifi relay.kicad_pro` in KiCad
2. Add `libraries/` to your KiCad footprint search path
3. Review schematic — configure relay trigger polarity if needed
4. Flash firmware to ESP-01S using UART programmer
5. Configure WiFi credentials and AWS IoT endpoint in firmware
6. Send gerbers from `wifi relay/gerber/` to your PCB manufacturer

## Manufacturing Files

| File | Location |
|------|----------|
| Gerbers (KiCad) | `wifi relay/gerber/` |
| Gerbers (Altium ref) | `Industrial Automation Gerber File/` |
| Bill of Materials | `wifi relay/production/bom.csv` |
| Pick & Place | `wifi relay/production/positions.csv` |
| Designators | `wifi relay/production/designators.csv` |

## Future Improvements

- [ ] Add 4-channel relay variant
- [ ] Add onboard USB-to-Serial for easier flashing
- [ ] Replace ESP-01S with ESP-01M for better antenna performance
- [ ] Add power monitoring (current sensor IC)
- [ ] Add OLED display for status indication

## License

MIT License — see LICENSE file for details.

## Author

**ANJAN GANAPATHY K**
Builder | AI + Software + Hardware

GitHub: [ajvizganapathy-pixel](https://github.com/ajvizganapathy-pixel)
