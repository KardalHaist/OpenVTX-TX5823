# Firmware

Uses [OpenVTx](https://github.com/OpenVTx/OpenVTx), target `Generic_GD32F130`. The pin map matches this board.

## Flashing
1. First flash over SWD with an ST-Link (bottom pads: GND, RST, CLK, DIO, 3V3).
2. After that, update through the FC with the [OpenVTx configurator](https://openvtx.org/).

## Not in stock firmware
- **Buzzer** on PA5 (passive, 4 kHz): needs a PWM driver.
- **Power levels:** output is fixed at about 200 mW. Betaflight power changes do nothing.
