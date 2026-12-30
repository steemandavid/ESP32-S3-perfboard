# ESP32-S3 perfboard v6

Home automation node (ESPHome) with prototyping area. v5 layout with an ESP32-S3-WROOM-1-**N16R8** instead of the ESP-WROOM-32D.
Same outline, mounting holes, header and BOOT/EN pads as v4 and v5, so the existing pogo-pin programming jig still fits.

![Top](previews/3d-top.png)
![Bottom](previews/3d-bottom.png)

> **Status:** design finished, passes KiCad DRC without errors, **not yet built or tested on hardware**.

- `kicad/`: KiCad 10 project and schematic PDF
- `jlcpcb/esp32-s3-perfboard-v6_gerbers.zip`: order this one (the v5 zip is the old ESP32 version)
- `jlcpcb/*_BOM.csv` and `*_CPL.csv`: parts list and placement file for JLCPCB assembly of the top side
- `esphome/`: example configuration
- `previews/`: PNG previews (3D, layout, schematic)

## Pins

| v5 header label | v6 GPIO | Use |
|---|---|---|
| IO33 / IO25 / IO26 / IO27 / IO14 / IO12 | 5 / 6 / 7 / 8 / 9 / 10 | digital or analog (ADC1, works with WiFi) |
| IO13 / IO15 / IO2 / IO16 | 21 / 47 / 48 / 39 | digital only |
| SDA / SCL | 38 / 40 | I2C, 2k2 pull-ups enabled with J1 |
| Status LED (was IO32) | 4 | |
| RxD / TxD | 44 / 43 | flashing and logging |

Deliberately unused: 35-37 (octal PSRAM), 0/3/45/46 (strapping), 19/20 (USB), 11-18 (ADC2, conflicts with WiFi).

## Flashing

There is no USB connector. Flash once with a USB-to-serial adapter (3.3 V logic) on TxD, RxD and GND of the header, with the board powered. Hold the BOOT pad to GND while briefly pulling EN to GND. Later updates go over WiFi (OTA).

The S3 logs to its USB pins by default, so set `hardware_uart: UART0` in ESPHome to log over the header (see the example).
The example expects `wifi_ssid` and `wifi_password` in your own `secrets.yaml`.

## Notes

- The N16R8 module is rated up to 65 °C ambient and the linear regulator sits right behind it. In a closed case, 5 V input is better than 12 V.
- The board is cut away around the antenna on purpose, as Espressif advises.
- The white box on the top side is for writing down the node address.

## Assembly

All SMD parts on the top side can be placed by JLCPCB with **Economic PCBA, top side only** (upload the v6 zip, BOM and CPL). Turn on "Confirm Parts Placement" and check the polarity of D1-D3, LED0, C2, C4, C5 and C6.

Not in the BOM, solder these yourself:

- ESP32-S3-WROOM-1-N16R8 (bottom side)
- 1x17 header, 2.54 mm
- 8-way screw terminal, 3.5 mm (e.g. DB125-3.5-8P)
- Solder jumper J1: close it to enable the I2C pull-ups

Do not replace the AZ1117**CH2** with a generic 1117: the tab is GND on this variant, but the output on most others.

## License

[MIT](LICENSE)
