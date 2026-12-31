# Changelog

## 2026-12-31: v6 order prepared at JLCPCB

- Order placed in the JLCPCB cart: **10 boards**, Economic PCBA, top side. Payment not confirmed at the time of writing.
- BOM page checked: 13 of 13 lines matched with the right LCSC numbers, IC5 is the AZ1117**CH2**-3.3.
- Placement preview checked against the PCB: all 18 parts are correct with the current CPL, no rotation needed.
- Not checked: the PCB options and the final price in the cart.
- `farnell/esp32-s3-perfboard-v6_Farnell_BOM.csv`: quantities raised from 5 to 10 boards.

Correct orientation, top view with the prototyping area on the left (for the JLCPCB production preview):

| Part | Orientation |
|---|---|
| D1, D3 | cathode left |
| D2 | cathode right |
| C2 | plus left |
| C4, C5, C6 | plus up |
| LED0 | anode up, cathode down |
| IC5 | pin 1 top left, tab right |

Open: approve the placement if JLCPCB asks for it, order the hand-soldered parts, first test on hardware.

## 2026-12-30: v6, redesign for ESP32-S3-WROOM-1-N16R8

Goal: reorder the ESP32 perfboard node at JLCPCB, redrawn in KiCad 10 and adapted to the ESP32-S3.

### 1. Design

- Source: the KiCad v5 project (converted from Fusion/Eagle). The ESP-WROOM-32D was replaced by an ESP32-S3-WROOM-1-N16R8 on the bottom side. No USB-C: flashing goes once through the header and the BOOT/EN pads, then OTA.
- Header, BOOT/EN pads and mounting holes are identical to the v4 production drill file, so the pogo-pin jig still fits. **Do not move them.**
- Only ADC1 pins (GPIO5-10) are offered as analog pins. Pin table: see `README.md`.
- The antenna cutout stays, as Espressif advises. Extra GND vias were added.
- Silkscreen: filled white address box, I2C/LED pin text below the PCB order number box, header supply pin renamed to `VIN+`, thicker reference texts.

### 2. Full review and fixes

| Finding | Before | After |
|---|---|---|
| GND pour to board edge (both sides) | 0.04 mm (rule was 0.038 mm) | 0.3 mm (rule 0.29 mm) |
| GND thermal spokes | 0.126 mm | 0.4 mm |
| Minimum width of the GND pour | 0.038 mm | 0.15 mm |
| Reference text line width | 0.075-0.114 mm | 0.13-0.15 mm |

- The edge problem comes from the v5 source, so **`jlcpcb/esp32-perfboard-v5_gerbers.zip` still has it**. The v4 production files kept 0.65 mm at the top and bottom edge.
- Checked and fine: schematic and PCB nets match, module pinout and footprint, regulator pinout against its datasheet (H2 package: 1 = IN, 2 = GND, 3 = OUT), labels, header nets against jig v3, ESPHome example (`esphome config`).
- DRC after the fixes: 0 errors, 0 unconnected, 202 silkscreen warnings.
- Kept on purpose: R3 = 1k (LED0 is bright enough).

### 3. Ordering

- JLCPCB: Economic PCBA, top side only. Files in `jlcpcb/`; the Gerber zip was regenerated after the fixes, BOM and CPL did not change.
- Hand-soldered parts come from Farnell: `farnell/esp32-s3-perfboard-v6_Farnell_BOM.csv` (quantities for 5 boards at that time, 10 since 2026-12-31). Male pin header and Phoenix PST pin strip with plug, as on v4.
- Supply: 6 V.

### 4. Notes for next time

- `pcbnew` `Save` from Python overwrites the rules in `.kicad_pro`: restore that file after every save.
- A DRC without errors only means something when the board rules match the manufacturer: check `min_copper_edge_clearance` first.
- C6 (22 uF) makes EN rise slowly: keep holding BOOT for about 1 second after releasing EN.

### 5. Open items

- Not built or tested on hardware yet.
- In the JLCPCB placement preview, check the polarity of D1-D3, LED0, C2, C4, C5 and C6, and the orientation of IC5.
- No Farnell code found for the bare ESP32-S3 module and the 8-way plug; stock, prices and minimum quantities at Farnell were not checked.
