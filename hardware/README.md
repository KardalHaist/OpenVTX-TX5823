# Hardware

Open `Open_VTX.kicad_pro` in KiCad 10. All custom symbols, footprints and 3D models are in this folder.

## Changes from the original
- 30.5 × 30.5 mm stack layout
- TPS54202 synchronous buck (replaces MP2359 + diode)
- Mic/audio input removed, buzzer added
- JST GH 6-pin only (no solder pads)
- 50 Ω antenna trace (needs the stackup below)

## J1 (JST GH 6-pin)
| Pin | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|
| Signal | SmartAudio | VIN | GND | Video | GND | NC |

Re-pin the cable to match your FC.

## Fab
4 layers, 1.6 mm, **JLC04161H-7628** stackup, ENIG. Files are in `../fab/`.

## Assembly
- Stencil + reflow both sides: top first, then bottom (TX1, RF1).
- Before fitting TX1, check the 5 V rail reads ≈ 4.95 V and the 3.3 V rail ≈ 3.3 V.
- Never power it without an antenna attached.
