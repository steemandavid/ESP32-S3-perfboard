# ESP32-S3 perfboard v6

Home automation node (ESPHome) with prototyping area. v5 layout with an ESP32-S3-WROOM-1-**N16R8** instead of the ESP-WROOM-32D.
Same outline, mounting holes, header and BOOT/EN pads as v4 and v5, so the existing pogo-pin programming jig still fits.

![Top](previews/3d-top.png)
![Bottom](previews/3d-bottom.png)

> **Status:** design finished, passes KiCad DRC without errors, **not yet built or tested on hardware**.

- `kicad/`: KiCad 10 project and schematic PDF
- `jlcpcb/esp32-s3-perfboard-v6_gerbers.zip`: order this one (the v5 zip is the old ESP32 version, with copper too close to the board edge: do not order it as is)
- `jlcpcb/*_BOM.csv` and `*_CPL.csv`: parts list and placement file for JLCPCB assembly of the top side
- `farnell/`: order list for the parts you solder yourself (quantities for 10 boards)
- `esphome/`: example configuration
- `previews/`: PNG previews (3D, layout, schematic)
- `changelog.md`: what changed and why

## Pins

| v5 header label | v6 GPIO | Use |
|---|---|---|
| IO33 / IO25 / IO26 / IO27 / IO14 / IO12 | 5 / 6 / 7 / 8 / 9 / 10 | digital or analog (ADC1, works with WiFi) |
| IO13 / IO15 / IO2 / IO16 | 21 / 47 / 48 / 39 | digital only |
| SDA / SCL | 38 / 40 | I2C, 2k2 pull-ups enabled with J1 |
| Status LED (was IO32) | 4 | |
| RxD / TxD | 44 / 43 | flashing and logging |

Deliberately unused: 35-37 (octal PSRAM), 0/3/45/46 (strapping), 19/20 (USB), 11-18 (ADC2, conflicts with WiFi).

## Power

Connect the supply to +VIN and GND of the 8-way connector. **6 V is recommended.**

- 5 V works, but leaves hardly any margin for the 3.3 V regulator during WiFi peaks (about 355 mA).
- 12 V works on paper, but the regulator then burns about 0.8 W at 100 mA (0.2 W at 6 V), right behind a module that is rated up to 65 °C ambient.
- Never go above 15 V.

`+VIN` on the 8-way connector is the raw input. `VIN+` on the 17-pin header (and the IN rail) comes after the fuse and the diode, so it is about 0.4 V lower.

## Flashing

There is no USB connector. Flash once with a USB-to-serial adapter (3.3 V logic) on TxD, RxD and GND of the header, with the board powered. Hold the BOOT pad to GND, briefly pull EN to GND, and keep holding BOOT for about 1 second after releasing EN: C6 makes EN rise slowly, and the chip only reads BOOT once EN is high. Later updates go over WiFi (OTA).

The S3 logs to its USB pins by default, so set `hardware_uart: UART0` in ESPHome to log over the header (see the example).
The example expects `wifi_ssid` and `wifi_password` in your own `secrets.yaml`.

## Notes

- The board is cut away around the antenna on purpose, as Espressif advises.
- The white box on the top side is for writing down the node address.

## Assembly

All SMD parts on the top side can be placed by JLCPCB with **Economic PCBA, top side only** (upload the v6 zip, BOM and CPL). Turn on "Confirm Parts Placement" and check the polarity of D1-D3, LED0, C2, C4, C5 and C6, and the orientation of IC5. The correct orientations are listed in `changelog.md` (2026-12-31); the current CPL needed no corrections.

Not in the BOM, solder these yourself:

- ESP32-S3-WROOM-1-N16R8 (bottom side)
- 1x17 pin header (male), 2.54 mm: Farnell 1022262 (20 way, cut to 17)
- 8-way pin strip, 3.5 mm, Phoenix PST 1.0/8-3.5: Farnell 1793583, with a matching plug such as Phoenix PT 1,5/ 8-PH-3,5
- Solder jumper J1: close it to enable the I2C pull-ups

Do not replace the AZ1117**CH2** with a generic 1117: the tab is GND on this variant, but the output on most others.

## License

[MIT](LICENSE)
