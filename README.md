# OpenVTX TX5823 – 30.5×30.5

KiCad 10 rebuild of the open-source OpenVTX TX5823 analog 5.8 GHz VTX, laid out as a 30.5 × 30.5 mm (M3) stack board for 5" quads. Runs [OpenVTx](https://github.com/OpenVTx/OpenVTx) firmware. Still uses the infamous Richwave chip, but just in the cheapest easiest way. 
Next up, I have built [Triversity](https://github.com/twotoz/triversity) to mess with before demodulation mechanics and have a basic firmware foundation to steal the [Divimath Dual-Band Analog VTX](https://www.divimath.com/products/divimath-dual-band-analog-vtx) which is currently the only hobbyist dual band VTX readily available that utilizes the same mechanism. (Also yes am fully aware of legal risks but tbh dont care.) That fork is coming soon, I am waiting for shipment in order to start reverse engineering process but have a firmware basis right now also credits to @lord_jofferson for help. Will open source it

**Status:** designed and audited, **not built or tested yet.**

![Board render](docs/images/board.png)

| | |
|---|---|
| Input | 6.7–28 V. Use the FC's 9–12 V pad |
| RF module | TX5823, 11-pin, 200 mW, 3.5–5 V version |
| MCU | GD32F130G8U6 (OpenVTx `Generic_GD32F130`) |
| Control | MSP / SmartAudio / Tramp on one wire (JST GH 6-pin) |
| Antenna | MMCX |
| Extras | Button, 3 status LEDs, buzzer (firmware not written yet) |
| PCB | 4 layers, 1.6 mm |

## Folders
- `hardware/` – KiCad project (schematic, PCB, libraries)
- `fab/` – Gerbers, BOM, interactive BOM
- `firmware/` – how to flash and what's missing
- `docs/` – design log and audit

## How it differs from main
Main places the RTC6705 synthesizer, SKY85743 PA and STM32G4 OSD as bare parts. This board buys the RF section as one TX5823 module (RTC6705 + PA in a shielded can) and only adds the parts around it. No OSD, fixed ≈200 mW.

## License
CERN-OHL-S-2.0 (see LICENSE), same as the upstream OpenVTX repo. The original OSHWHub TX5823 board states no license.

## Credits
Based on "OpenVTX TX5823 5.8G image transmission" ([EEWorld / OSHWHub](https://en.eeworld.com.cn/Reference_Designs/detail/77731)) and the [OpenVTx](https://github.com/OpenVTx/OpenVTx) firmware project.
