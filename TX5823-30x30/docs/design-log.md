# OpenVTX TX5823 Rebuild: Design Sheet

One working file for the project: decisions, spec, what to confirm on the original Gerbers, candidate parts with sources, pin map and open questions.
**Status: DRAFT.** A part is locked only once it's in the Decision log (section 1).

Legend: **[BOM]** = from their BOM/silkscreen · **[FW]** = from the OpenVTx source · **[INF]** = my inference, confirm on the Gerbers · **[NEW]** = my addition, yours to accept or reject.
Stock and prices are what search results showed on 2026-12-18. Re-check on LCSC before locking anything.

---

## 1. Decisions

### Settled by you
- **Pit mode / power control: not required.** PB5 (BIAS), PA1 (VPD) and PA0 (VREF) have nothing to connect to on a stock TX5823 (its PA is sealed, fixed power). Keep them as **test pads** labeled with the firmware names. Consequence: Betaflight power levels and pit mode **won't change output power**; band/channel changes (SPI) do work.
- **Input power: the FC's regulated VTX pad (usually 9–12 V), not raw battery.** Buck kept (Option A).
- **Module: ~200 mW TX5823** (600 mW versions are rare and reportedly can't reach 600 mW). Ham license covers anything above 25 mW.
- **Same 30.5 × 30.5 mounting, 5" quad.** Mic amp removed, passive buzzer added. Antenna: MMCX (use an MMCX→SMA pigtail to the frame; match SMA vs RP-SMA).

### Findings log (from tracing the Gerbers)
| Date | Check | Finding | How confirmed |
|---|---|---|---|
| 2026-12-18 | G6 | LED1 → 1k → MCU pin 10 = **PA4**. LED2 → **PA3**, LED3 → **PA2**. LED GND side is in the pour. LED nets route top → via → Inner1 → via → top | Hand-traced, matches firmware |
| 2026-12-18 | G6 | Button SW1: one side GND, other side → via → Inner1 → via → MCU pin 12 = **PA6** | Hand-traced, matches firmware |
| 2026-12-18 | G7 | **PA5, PA7, PB0 not connected.** PA5 is free for the buzzer | Hand-traced, confirmed by netlist script |
| 2026-12-18 | G5 | UART: MCU pin 19 = **PA9** → via → Inner1 → via → **CN1 RX pin** and the **RX solder pad**. Half-duplex single wire (PA9 is USART0 TX, used for both directions) | Hand-traced, confirmed by netlist script |
| 2026-12-18 | G1 | Module footprint (bottom): **11 pads, 5 on one edge + 6 on the other, 2.54 mm pitch**. Pin 1 = pad next to the red dot. Matches the **11-pin spec sheet** (`datasheets/TX5823_Spec_V1_11pin_3V3_MATCHES-BOARD.pdf`), **not** the 12-pin one. Viewed from the top, numbering runs clockwise (part is on the bottom) | Hand-traced (pin 1 → VID pad confirms it) |
| 2026-12-18 | G1 | Pin 1 VIDEO_IN → VID pad (via Inner1). Pin 2 AUDIO → AUD pad + MAX9812 output. Pins 3, 5 (and 9, 11) → GND pour | Hand-traced |
| 2026-12-18 | G2 | **Pin 4 VCC → 5 V rail** (via Inner2) = buck output, same net as the 5V pad, CN1 5V, the L1 output side and the LDO input. **Not** the MCU's 3.3 V. ⚠ The 11-pin sheet says 3.3 V, so the original builder's module must have tolerated 5 V (600 mW variants are sold as "3.3–5 V"). **The module you buy must be rated for 5 V**, or you must change the power design | Hand-traced, confirmed by netlist script |
| 2026-12-18 | Sourcing | Current AliExpress TX5823 listings are **~200 mW**; 600 mW "TX-5823S" is rare/old, and a buyer review says it uses the same RTC6659 PA as the 200 mW version. Several listings say **DC 3.3 V** → conflicts with this board's 5 V module rail (G2). **Confirm the listing's supply voltage before buying.** If 3.3 V only, revise the power tree in group 3 (e.g., buck to an intermediate voltage + LDOs, as BetaFPV VTXs do). "8CH" in titles = pin mode; stock SPI reportedly still works | AliExpress search + Banggood review |
| 2026-12-18 | G3 | SPI (3-wire, bit-banged): module pin 6 CH1/**DATA** → via → Inner1 → via → MCU pin 25 **PB4** (`SPI_MOSI`). Pin 7 CH2/**LE** → Inner2 → pin 24 **PB3** (`SPI_SS`). Pin 8 CH3/**CLK** → Inner2 → pin 23 **PA15** (`SPI_CLOCK`). Matches firmware | Hand-traced, confirmed by netlist script |
| 2026-12-18 | Sourcing | **Candidate module: ~$15 AliExpress TX5823, 200 mW, 11 pins (5 + 6), VCC 3.5–5 V**, pin 6/7/8 = DATA/LE/CLK. Fits this footprint and the 5 V rail. Listing images in `datasheets/` | Listing pin chart |
| 2026-12-18 | Buck | U3 MP2359 (SOT-23-6, rotated 180° vs datasheet, pin 1 dot bottom-right). Pin 1 BST → **C7 22 nF → SW** (G12 ✔). Pin 2 GND → pour. Pin 3 FB → divider: **5 V → R3 49.9k → FB → R2 9.76k → GND** (stacked vertically). Pin 4 EN → **R7 100k → VIN** (G10 ✔). Pin 5 IN → VIN island. Pin 6 SW → SW island (L1 + D1 cathode + C7) | Hand-traced + colored netlist render + soldering map labels |
| 2026-12-18 | G8 | **C9 10 µF (1206) = buck input cap** (VIN ↔ GND, above L1) → rate **≥ 25 V**. **C8 47 µF (1206) = 5 V output cap** (below L1) → rate ≥ 10 V (16 V better; ceramics lose capacitance under DC bias) | Soldering map labels + netlist |
| 2026-12-18 | G14 | L1 pads **3.0 × 5.5 mm each, 4.65 mm center-to-center → ~7.65 × 5.5 mm footprint** (7 mm-class shielded power inductor). Pick one whose datasheet land pattern matches, I_sat ≥ 1.5 A | Gerber aperture data |
| 2026-12-18 | LDO | U2 RT9193-33 (SOT-23-5, pin 1 dot bottom-left). Bottom row L→R: pin 1 **VIN = 5 V**, pin 2 **GND**, pin 3 **EN = 5 V** (tied to VIN, always on). Top row: pin 4 **BP → bypass cap** (right), pin 5 **VOUT = 3.3 V → MCU VDD/VDDA** (left). Load = MCU + LEDs only (module is on 5 V), so 300 mA is plenty | Netlist script (pinout per RT9193 datasheet: confirm) |
| 2026-12-18 | G11 | **R1 10k = BOOT0 pull-down** (MCU pin 1 → R1 → GND). Holds BOOT0 low so the chip boots the flash firmware; can be overridden to 3.3 V to enter the factory bootloader | Hand-traced |
| 2026-12-18 | G13 | Mic circuit is self-contained: **U9 MAX9812** (3V3 on two pins, GND) + **3 parts in a row under it**: 100 nF (U9 out → AUDIO / AUD pad), **10k (mic bias → MIC1+)**, 100 nF (MIC1+ → U9 in) + **one 100 nF 3V3–GND decoupling cap right of U9**. Nothing else connects to them → **all safe to delete**; module pin 2 / AUD pad left open (or keep the pad) | Netlist script + soldering map values |
| 2026-12-18 | G15 | RF path (bottom): module pin 10 pad **1.6 × 3.2 mm** → **1.27 mm track / 1.6 mm neck** → MMCX center pad **1.0 × 3.2 mm**. Pad edge to pad edge ≈ **0.1 mm** (3.29 mm center-to-center), i.e. the connector sits directly on the ANT pin. Gap to GND pour ≈ 0.26–0.55 mm (tapers). MMCX GND legs 1.5 × 5.2 mm, tied down by **stitching vias: 0.305 mm drill, 0.762 mm pitch, 2×5 grid (left) + 2×4 grid (right)**. Path is far below λ/10 at 5.8 GHz (~3 mm on FR4), so it is **electrically short** and needs no controlled 50 Ω line. **Rebuild rule: keep the MMCX right at pin 10, copy the stitching**; if the connector ever moves several mm away, design a 50 Ω grounded coplanar waveguide for the JLC stackup | Gerber geometry (script) |
| 2026-12-18 | G16 | Copper share by net: **Top** 61% GND / 31% signals / 7% 5 V. **Inner1** 82% GND / 17% signals (LEDs, UART, CH1). **Inner2** 86% GND / 13% signals (CH2, CH3, the 5 V feed to the module). **Bottom** 83% GND. → Both inner layers are **GND pours with signal traces cut through them**, not a dedicated power plane. Improvement for the rebuild: keep **one inner layer an unbroken GND plane** (cleaner return paths under the RF module and the buck) and route signals/power on the other | Netlist script (copper area by net) |
| 2026-12-18 | G4 | Round test pads: **BIAS → PB5 (pin 26)**, pad printed **"VPD" → PA0 (pin 6)**, pad printed **"VREF" → PA1 (pin 7)**. Firmware has VREF = PA0 and VPD = PA1 → **silkscreen labels VPD/VREF are swapped** vs firmware. All three connect **only to the MCU** (test pads, no power mod) | Hand-traced, confirmed by netlist script |
| 2026-12-18 | G9 | Remaining caps: **22 µF 5 V–GND at the LDO input** (left, above L1); **22 µF 3V3–GND at the LDO output** (row under the MCU, left); row under MCU L→R = **22 µF (3V3) · 10k R1 (BOOT0) · 100 nF (NRST→GND, reset filter) · 100 nF (3V3 decoupling)**; **100 nF 3V3–GND above the MCU** (VDD decoupling); **100 nF on LDO BP pin → GND** | Netlist script + soldering map values |
| 2026-12-18 | Note | MCU silkscreen reads **GD32F130 G6U6** while the BOM lists **G8U6**: the builder likely used either. Both work (G8 = more flash) | Soldering map |
| 2026-12-18 | ✔ | **All Gerber checks G1–G16 complete** | |
| 2026-12-18 | — | **Design issue: VPD/VREF silkscreen swapped** (see G4). Label your rebuild by firmware names | |
| 2026-12-18 | — | **Design issue: PA6 has no pull-up.** Net = MCU pin 12 + 2 vias + 1 switch pad, nothing else. Firmware enables no internal pull-up (`gpio_in_setup(BUTTON, 0)`) and reads low = pressed, so the input **floats** when the button is released → possible phantom presses | Hand-traced, confirmed by netlist script + `button.c` |

### Decision log
| # | Block | Decision | Why | Date |
|---|---|---|---|---|
| 1 | RF module | **Proposed:** ~$15 TX5823, 200 mW, 11-pin, 3.5–5 V | Fits footprint + 5 V rail. Lock after confirming the listing's voltage | 2026-12-18 |
| 2 | MCU | **Proposed:** GD32F130G8U6TR (C94321) | Only MCU OpenVTx supports; in stock; 64 KB leaves room for buzzer code | 2026-12-18 |
| 3 | 5 V buck | **Option A: keep the buck**, input from the FC's 9–12 V VTX pad | G2 showed the module runs on the 5 V buck rail. A 600 mW module (~500 mA) would load the FC's 5 V BEC heavily (RX/camera brownout and noise risk). An LDO from 12 V would burn ~3.5 W. JP1 bypass stays optional | 2026-12-18 |
| 3b | Buck IC | **TI TPS54202DDCR (C191884)** | Active, ~279k stock, synchronous (D1 removed), 28 V max input, spread-spectrum EMI. Requires: new pinout, new FB divider (0.596 V ref), inductor/output cap per datasheet for 500 kHz | 2026-12-18 |
| 4 | 3.3 V LDO | **Proposed:** keep RT9193-33GB (C15651) | Load is only MCU + LEDs | 2026-12-18 |
| 5 | Buzzer + supply option | **(a) Buzzer powered from `+3V3`**, no series resistor | 5×5 passive buzzers are rated ~3 V / ~100 mA; LDO (300 mA) has headroom (MCU + LEDs ≈ tens of mA) | 2026-12-19 |
| 6 | MOSFET | | | |
| 7 | Library tool | | | |
| 8 | Button pull-up fix | **(c) Both:** 10k `BUTTON` → `+3V3` on the board **and** firmware `gpio_in_setup(BUTTON, 1)` | Hardware works with any firmware; firmware change is belt-and-braces | 2026-12-19 |

---

### Schematic log (Eeschema)
| Date | Step | What was done / decided | Notes |
|---|---|---|---|
| 2026-12-18 | S1 | **Single sheet** (no hierarchy): blocks marked with rectangles + text titles, connected with **net labels** | ~30 parts; hierarchy not worth it |
| 2026-12-18 | S2 | Imported via JLCImport: **GD32F130G8U6TR (C94321)**, **RT9193-33GB (C15651)**, **TPS54202DDCR (C191884)** | Pinouts checked vs datasheets |
| 2026-12-18 | S3 | TPS54202 symbol rearranged to **functional layout** (VIN/EN/GND left, BOOT/SW/FB right); **pin numbers unchanged** (1 GND, 2 SW, 3 VIN, 4 FB, 5 EN, 6 BOOT) | Verify against the datasheet's Pin Configuration table |
| 2026-12-18 | S4 | Placement flow: buck (left) → LDO → MCU (center) → module (right) → MMCX; UI under the MCU | |
| 2026-12-18 | S5 | TX5823 symbol drawn in the **project library** (`Open_VTX.kicad_sym`), **package-order layout** (pins 1–5 left, 6–11 right). Pin numbers/names match the 11-pin spec | Check: pin electrical types (DATA = bidirectional, VCC/GND = power input, ANT = passive), Reference field = `U` visible |
| 2026-12-18 | S6 | TX5823 placed (right side) | |
| 2026-12-19 | S7 | **Buck passives = TI TPS54202 reference design (Fig. 7-1), adapted:** C_in 10 µF (≥25 V) + 0.1 µF; UVLO divider **511k / 105k** (EN, turn-on ≈ 7 V); C_boot **0.1 µF** (BOOT–SW); **L 15 µH** (I_sat ≥ 1.5 A, shielded); C_out **2 × 22 µF** (≥10 V, 16 V better); R_inj **49.9 Ω** (or 0 Ω); R_fb top **100k**; **R_fb bottom 13.7k (changed from TI's 13.3k)**; C_ff **75 pF**; D1 removed (synchronous) | V_OUT = 0.596 × (1 + 100/13.3) = **5.08 V** → above the module's 5 V max. With **13.7k: 4.95 V** (same as the original board). 14.0k → 4.85 V if more margin wanted |
| 2026-12-19 | S7 | Input rail named with a **net label `VIN`** (no stock power symbol), `+5V` / `GND` power symbols, **PWR_FLAG** on VIN and GND | Ceramic caps use the non-polarized `C` symbol |
| 2026-12-19 | S8 | Buck drawn in Eeschema. **Review fixes:** (1) `+5V` symbol is on the **SW** node → move to the output (after L); (2) L shows **10 µH** → should be **15 µH**; (3) output net label `VOUT=5V,2A` → replace with the `+5V` power symbol; (4) output wire ends unconnected near U3 (LDO) → connect to LDO VIN via `+5V`; (5) add **PWR_FLAG on GND**; (6) use standard references (R#, C#, L#) via Annotate | Then run ERC |
| 2026-12-19 | S8 | **Buck review fixes done.** Annotation deferred to the end by choice; descriptive names (R_EN, C_Out…) kept for now. Plan: copy each descriptive name into a custom **`Function` field** before annotating, so one schematic shows both | |
| 2026-12-19 | S9 | **LDO block done** (RT9193 per datasheet Typical Application): C_IN **1 µF X7R**, EN tied to VIN (always on, no pull-down needed), C_BP **100 nF** (your choice, matches the original; datasheet example uses 22 nF, bigger BP = slower soft start), C_OUT ≥ **1 µF X7R** → `+3V3` | Original used 22 µF in/out; both work |
| 2026-12-19 | S10 | MCU block planned: (a) power + decoupling per GD32 datasheet power scheme; (b) BOOT0 10k→GND, NRST 100 nF→GND, SWD pads (PA13 DIO, PA14 CLK) + 3V3/GND pads; (c) net labels for SPI/UART/LEDs/button/buzzer/test pads, no-connect flags on unused pins (PF0, PF1, PA7, PA8, PA10, PB0, PB1, PB6, PB7) | Original: PF0/PF1 unused (no crystal, internal oscillator) |
| 2026-12-19 | S10a | **MCU power done** per GD32 Fig. 4-1: VDD (pin 17) **4.7 µF + 100 nF** → `+3V3`/GND; VDDA (pin 5) **1 µF + 10 nF** → `+3V3`/GND. QFN-28 has **no VBAT and no VSSA pin** (VSSA bonded to VSS/EP internally). Original used only 100 nF on VDDA | Layout: caps right at their pins |
| 2026-12-19 | S10b | **Done:** BOOT0 10k → GND; NRST 100 nF → GND; **SWD group = 5 pads: SWDIO (PA13), SWCLK (PA14), NRST, 3V3, GND** (NRST added for connect-under-reset); EP → GND; no-connect flags on unused pins | First flash via ST-Link on SWD; updates later via FC passthrough (OpenVTx bootloader) |
| 2026-12-19 | S10c | **MCU net labels done**: `SPI_DATA` (PB4), `SPI_LE` (PB3), `SPI_CLK` (PA15), `VTX_UART` (PA9), `LED1/2/3` (PA4/PA3/PA2), `BUTTON` (PA6), `BUZZER` (PA5), `BIAS`/`VREF`/`VPD` (PB5/PA0/PA1). No-connects on PF0, PF1, PA7, PA8, PA10, PB0, PB1, PB6, PB7. **Module wired**: SPI labels on pins 6/7/8, VCC → `+5V`, GNDs, `VIDEO` on pin 1 | Check: one 3.3 V symbol name used everywhere (`+3.3V` vs `+3V3`) |
| 2026-12-19 | S11 | MMCX (KH-MMCX-PBS): center → module pin 10 (direct wire), all shield legs → GND | |
| 2026-12-19 | S12 | **FC connector = JST GH 1.25 6-pin only (no solder pads, by choice).** Pin order copied from the original (read from Gerbers): **1 `VTX_UART`, 2 `VIN`, 3 `GND`, 4 `VIDEO`, 5 `GND`, 6 `+5V`**. ⚠ Verify against your FC's VTX plug pinout before ordering (no universal standard) | |
| 2026-12-19 | S13 | **UI block drawn:** 3× LED (`LEDx` → 1k → LED → GND), button (`BUTTON` → SW → GND + **10k pull-up to `+3V3`**), buzzer from **`+3V3`** (100 Ω gate R, 100k gate pull-down, AO3400A N-channel low-side switch, 1N4148WS flyback diode across buzzer) | |
| 2026-12-19 | S14 | **Pre-annotation pass (Claude):** backed up schematic to `Open_VTX_Schematic.before-function-fields.bak`; added a hidden **`Function`** field to all 45 parts holding the old descriptive name + role (e.g. `R_Gate: buzzer MOSFET gate resistor`); reset descriptive refs (`R_*`, `C_*`, both `C_in1`s) to `R?`/`C?` so Annotate numbers them. U/TP/LED/Q/D/J/SW/RF/TX/L/BUZZER refs left as drawn. Next: ERC → fix → Annotate (keep existing) | Show Function: Symbol Fields Table, tick its **Show** column |
| 2026-12-19 | S15 | **Fixes before ERC (Claude):** J1 pin 2 local label `VIN` → **VIN power symbol** (local labels on a subsheet don't join power nets); J1 pin 6 local `+5V` label removed → **no-connect** (safe default: avoids the FC 5 V fighting the buck output; rewire to `+5V` only if you decide to); deleted leftover `VOUT=5V,2A` label; L1 value 15µF → **15µH**; D1 value → **1N4148WS**; LED values → Red/Green/Blue; R_BOOT 10K → 10k; BUZZER1 → **BZ1**. C_BP kept at **100 nF** by choice | Still to verify: your FC plug pinout vs J1 |
| 2026-12-19 | S16 | **Annotated** (R1–R12, C1–C14; U1 buck, U2 LDO, U3 MCU). **ERC errors fixed (Claude):** PWR_FLAGs added on GND, +5V, +3.3V; no-connect on TX1 pin 2 (AUDIO, mic amp dropped); VREF/VPD/BIAS labels removed → no-connects on PA1/PA0/PB5 (unused with the TX5823 module). Remaining ERC = ignorable warnings (lib_symbol_mismatch; JLCImport "unspecified" pin types) + 2 false "pin not driven" on TX1 SPI_LE/SPI_CLK | J1 pin 6: no-connect; builder re-pins the GH cable to match their FC |
| 2026-12-19 | P1 | **PCB stage 1, footprints (in progress):** (a) all small R/C = **0603**; (b) bulk caps: C1 10 µF **1206 25 V** (buck in), C4/C5 22 µF **1206 10–16 V** (buck out), C12 22 µF **0805 10 V** (LDO out), C13 4.7 µF **0603 10 V** (MCU); C2 (on VIN) must be **≥25 V**; (c) LEDs 0603, D1 SOD-323; **R11/R12 (green/blue LED) → 220 Ω** (1k gave ~0.3 mA on blue); (d) L1 candidate **Sunlord SWPA4030S150MT (C83475)**: 15 µH, I_sat 1.65 A, I_rated 1.11 A, ~247 mΩ, 4×4 mm shielded (alt: SXN SMNR4030-150MT C135273). Peak current est. ≈0.55 A at 12.6 V in | Verify C4/C5 DC-bias curve when picking the real part; check L1 stock |
| 2026-12-19 | P2 | **J1** = `Connector_JST:JST_GH_SM06B-GHS-TB_1x06-1MP_P1.25mm_Horizontal`; **TP1–5** = `TestPoint:TestPoint_Pad_D1.5mm`. **TX1 footprint drawn (Claude):** `Open_VTX:TX5823_11pin` in new project lib `Open_VTX.pretty` (added to fp-lib-table). Pads 3.2×1.6 mm copied from the original Gerbers (bottom-side module, mirrored to top view), checked to 0.001 mm; pin numbers confirmed by net (VIDEO→CN4, VCC→CN6/+5 V, CH1–3→PB4/PB3/PA15, ANT→MMCX); body 22.0×19.0 mm per TX5823 spec drawing (pins 5/6 4.5 mm from edge ✔) | ⚠ Spec sheet says VCC 3.2–3.4 V; your listing says 3.5–5 V and the original fed 5 V. Confirm on your actual module before power-up |
| 2026-12-20 | P3 | **Board setup done:** 4-layer JLC7628 1.6 mm stackup; rules 0.127 mm track/clearance, via 0.6/0.3, annular 0.15, hole-hole 0.5, copper-edge 0.5; outline = original board (DXF from GKO, centred at 100,100); 4× MountingHole_3.2mm_M3 (no copper) at 100±15.25 | Inner layers still named In1/In2 (rename GND/PWR optional) |
| 2026-12-20 | P4 | **Placement (Claude), from original layout:** TX1 + RF1 on **bottom** (user placed); everything else top. SW1 on top edge (actuator out); LEDs+R in top bar; MCU top-left rot 180 (SPI pins face module pins 6–8, LED/button pins face top bar); buck lower-left (L1 left of U1, C2/C1 on VIN pin, C4/C5 under L1, FB/EN divider right of U1 away from SW); buzzer group right-top; LDO right-middle; **SWD pads TP1–5 on bottom** under the MCU (order 3V3, SWDIO, SWCLK, GND, NRST). Backup: `Open_VTX.before-placement.kicad_pcb.bak` | SW1 actuator only ~0.3 mm past edge (tab pads kept 0.5 mm from edge); silkscreen text needs tidying |
| 2026-12-20 | P5 | **Routing (user: In1 GND plane, In2 +5V lower / +3.3V upper zones, VIN J1→C1, C2→U1, SW, BOOT, +5V out; Claude: everything else).** Added: C1↔C2 VIN hop, C2 GND via, VIN→R1 via In2 hop, EN/FB divider (C6 flipped, R3 flipped), LDO, buzzer driver, MCU fan-out (EP vias, C14 between VDD/VSS pins, VDDA caps, NRST/BOOT0), SPI vias in module pads, SWD to bottom TPs, UART + buzzer on In2, LEDs, VIDEO via into TX1.1, RF1→TX1.10 0.9 mm bottom trace, GND vias at every GND pad, stitching vias by RF1. New zones: GND top, GND bottom, In2 GND under RF (priority 3). Small moves: LEDs/R +0.3 mm & LED order swapped (LED1 top, LED3 bottom), C7/C9/C8/R8 rearranged, C13 moved, C14 flipped, TPs to y 85.4 (order 3V3, SWDIO, SWCLK, NRST, GND). Checks (own script): 0 clearance errors at 0.15 mm, all nets connected incl. simulated zone fills. Backup: `Open_VTX.before-routing.kicad_pcb.bak` | Run KiCad DRC (refill zones), tidy silkscreen |
| 2026-12-20 | P6 | **Tracks rounded** (Round Tracks plugin, 0.5 mm radius) → working board is now `Open_VTX-rounded.kicad_pcb`. **DRC fixes (Claude):** (1) Default net class clearance 0.2 → **0.15 mm** (all 10 clearance hits were 0.15–0.198 mm; JLC min is 0.09) in both .kicad_pro files; (2) **outline fix:** RF1 footprint carries its own Edge.Cuts notch expecting the board edge 0.542 mm lower, which clashed with the DXF notch → deleted DXF notch, joined top edge to RF1 notch, moved RF1 up 0.542 mm (RF trace now ~1.2 mm, still electrically short); (3) bottom GND traces tie both MMCX legs to the stitching vias. Remaining = expected/cosmetic: RF1 pads at board edge (edge-mount connector), 105 silkscreen, lib_footprint_mismatch (TPs flipped), TP5 courtyard over SW1 peg, TX1.9 starved thermal (pad has a via) | Exclude the RF1 edge items in DRC |
| 2026-12-20 | P7 | **Silkscreen cleanup (Claude, scripted placement):** refs 0.8 mm (0.6–0.65 where tight), placed outside part bodies, clear of pads/holes/other silk; hidden: mounting-hole REF**, RF1, TP refs, C12, LED1–3 and R10–12 (LED block too dense; replaced by R/G/B row letters). Added labels: top `ANT`, `J1: SA VIN G VID G NC` (pin order L→R), `LED R=PWR G=FC B=SA`, `BTN tap=CH hold=PWR`, `OpenVTX / TX5823`; bottom SWD pad names (3V3 DIO CLK RST GND), `SWD`, `VIN 9-12V  rev 1.0`, TX1 ref centred in module outline. Backup: `Open_VTX-rounded.before-silk.kicad_pcb.bak` | Check in 3D viewer; nudge anything you dislike |
| 2026-12-20 | P8 | **Files consolidated (Claude):** rounded + silk board copied to the main `Open_VTX/Open_VTX.kicad_pcb` so it pairs with `Open_VTX.kicad_pro` and the schematic again (Update-from-schematic works). Old un-rounded board backed up as `Open_VTX.unrounded.kicad_pcb.bak`. Open **Open_VTX.kicad_pro** from now on, not the -rounded files. Cleanup list = section 9; audit inputs = section 10 | |

---

## 2. Spec (requirements)

| Parameter | Target | Source / note |
|---|---|---|
| Function | Analog 5.8 GHz VTX carrier for a TX5823 module | Rebuild of the aytwartoofyoroo board |
| Firmware | OpenVTx, `Generic_GD32F130` target | [FW] every active OpenVTx target is GD32F130 |
| RF module | TX5823, **~200 mW**, 11-pin (5 + 6), VCC 3.5–5 V | ~$15 AliExpress listing in `datasheets/`. Firmware caps power at 400 mW (`MAX_POWER 400`) [FW], irrelevant at fixed power |
| Power levels | **Fixed** at the module's rating (no power-control pins) | Pit mode not required |
| Input power | FC VTX pad, typically 9–12 V (some FCs 8 V or switchable 9/12 V) | Buck input range set by the chosen buck (section 4c). **Check your FC's diagram** |
| FC control | MSP / SmartAudio / Tramp, auto-detected | [FW] single-wire **half-duplex** UART on PA9 → FC hardware UART TX |
| Video in | Composite from the camera on VID | |
| Camera power | From the FC, not the VTX | Keep the 5V pad, since it costs nothing |
| Audio | None | Mic amp removed |
| UI | 1 button, 3 LEDs (R/G/B), passive buzzer | Buzzer [NEW] |
| Antenna | MMCX | [BOM] |
| Mounting / outline | 30.5 × 30.5 mm M3, about 35.7 × 35.7 mm | Measured from `Gerber_BoardOutlineLayer.GKO` |
| Stackup | 4-layer (module + MMCX on bottom) | Original: GND pours on all layers with traces cut through (G16). Rebuild: L1 signals, **L2 solid GND**, L3 power/signals, L4 module side |
| Programming | SWD pads (CLK = PA14, DIO = PA13) for the first flash, then UART passthrough | [FW] the non-develop env uses a flash offset + UART bootloader |

---

## 3. Confirm on their Gerbers (✔ all done, results in the Findings log)

Their Gerbers have **no net names** (no X2 attributes), so GerbView's *Net* dropdown stays empty. Tracing is visual: turn on **one copper layer + silkscreen + drill** at a time, follow the copper, and switch layers at each via.

| # | Check | Layer(s) | Why it matters | Status |
|---|---|---|---|---|
| G1 | **TX5823 footprint pin order**: which pad is VCC, VIDEO, AUDIO, CH1–3, ANT | Bottom copper + bottom silk | Your footprint has to match the module you buy | ✔ |
| G2 | **Module VCC net**: buck output (5 V) or LDO output (3.3 V)? | Bottom → vias → Top | Sets the power tree and the buck decision | ✔ |
| G3 | **CH1/CH2/CH3 → MCU pins** (expect PB4 / PB3 / PA15) | Bottom → vias → Top | Confirms the OpenVTx pin map | ✔ |
| G4 | **PB5, PA1, PA0**: routed anywhere? | Top | Did they attempt power control | ✔ |
| G5 | **RX pad / CN1 RX → PA9** | Top | UART pin | ✔ |
| G6 | **LED1–3 → PA4/PA3/PA2**, button → PA6 | Top | UI pins | ✔ |
| G7 | **PA5 unused** (proposed buzzer pin) | Top + vias | Avoids a clash | ✔ |
| G8 | **C9, C8**: VCC input side or 5 V output side? | Top | Voltage rating (input ≥ 25 V for a 9–12 V pad) | ✔ |
| G9 | **C4/C5, C1/C2/C3/C6**: which IC pins | Top | Decoupling / LDO caps | ✔ |
| G10 | **R7**: VIN → MP2359 EN? | Top | EN pull-up | ✔ |
| G11 | **R1**: BOOT0 → GND, or NRST → 3.3 V? | Top | Boot behavior | ✔ |
| G12 | **C7**: across MP2359 BST–SW? | Top | Bootstrap cap | ✔ |
| G13 | **R8, C10–C12**: only in the mic circuit? | Top | Safe to delete | ✔ |
| G14 | **L1 pad size** (BOM wrongly says 0603; pads span about 7.6 × 5.5 mm) | Top paste | Inductor package | ✔ |
| G15 | **RF trace** module ANT → MMCX: width, gap to pour, via fence spacing | Copper + drill | Copy it exactly | ✔ |
| G16 | **In1/In2**: solid planes or signals? | In1, In2 | Stackup | ✔ |

---

## 4. Parts by block

### 4a. RF module: TX5823

**"TX5823" covers several different modules**, and their spec sheets disagree:

| Variant (per source) | Supply | Current | Notes | Source |
|---|---|---|---|---|
| TX5823 Spec V1, 200 mW | **3.2–3.4 V** | 320–340 mA | 11 pins: VIDEO_IN, AUDIO, GND, VCC, GND, CH1, CH2, CH3, GND, ANT, GND. 22×20×3 mm | https://www.foxtechfpv.com/product/5.8G%20modules/tx5823/TX5823-Spec-V1.pdf |
| TX5823 regulated variant | **3.5–5.5 V** | 170–180 mA | **Different pin order** (pin 1 GND, pin 2 ANT …), 22×19×3 mm | https://www.skytech.ir/DownLoad/File/6640_TX5823-Spec-V1.pdf |
| TX5823S 600 mW (seller) | 3.3–5 V, 3.5 typ | — | Claims a **power-adjust pin**, 0–600 mW, SPI 48CH | https://shop.rfid-life.com/products/tx5823s-rx5808-600mw-5-8ghz-long-range-fpv-video-transmitter-module-wireless-image-transmission-transceiver-for-uav |
| TX5823S 600 mW (seller) | 5 V (3.3–5 V) | 500 mA | Mentions an RTC6659 PA | https://electropeak.com/5-8g-200mw-8ch-wireless-audio-video-fpv-av-transmitter-module-tx5823 |

- Many "5 V compatible" modules lack the 3.3 V regulator the RTC6705 needs: https://github.com/eltoozero/lil-scrubber
- In SPI mode the RTC6705 uses pins 5/6/7 as SPIDATA/SPILE/SPICLK: https://wildlab.org/wp-content/uploads/2015/07/RTC6705-DST-001.pdf. A similar module labels CH1/SPI_DATA, CH2/SPI_LE, CH3/SPI_CLK: https://www.farnell.com/datasheets/1303091.pdf
- The original designer says the usual TX5823 ships already set up for SPI: https://en.eeworld.com.cn/Reference_Designs/detail/77731
- Not on LCSC. Buy from AliExpress and **draw the symbol and footprint yourself**.

| Ref | Part | Footprint (orig) | Status |
|---|---|---|---|---|
| CM1 | TX5823 (600 mW) | `COMM-SMD_L22.2-W19.0-P2.54_TX5823` | [BOM] |

**You verify:** [ ] exact listing + its spec sheet saved · [ ] supply V and current · [ ] power-adjust pin? · [ ] pin order vs G1

### 4b. MCU: GD32F130 (fixed by OpenVTx)

| Part | LCSC # | Flash / RAM | Supply | Package | Seen price | Source |
|---|---|---|---|---|---|---|
| GD32F130G6U6TR | **C94320** | 32 KB / 4 KB | 2.6–3.6 V | QFN-28-EP 4×4 | (check) | https://www.lcsc.com/product-detail/GigaDevice_GigaDevice-Semicon-Beijing-GD32F130G6U6TR_C94320.html |
| GD32F130G8U6TR | **C94321** | 64 KB / 8 KB | 2.6–3.6 V | QFN-28-EP 4×4 | $1.59 @ 1 | https://www.lcsc.com/product-detail/GigaDevice_GD32F130G8U6_C94321.html |

The original BOM uses G8. OpenVTx builds for `gd32f130g6`, and G8 is a superset, which leaves room for buzzer code. The 0.4 mm pitch QFN needs JLC assembly or hot air with a stencil.

| Ref | Part / value | Footprint | Role | Tag |
|---|---|---|---|---|
| U1 | GD32F130G8U6 | QFN-28 4×4 | Runs OpenVTx | [BOM] |
| R1 | 10 kΩ | 0603 | BOOT0 pull-down or NRST pull-up (G11) | [BOM] value, [INF] role |
| — | SWD pads CLK/DIO | 1 mm round | Programming (U4–U8 are bare solder pads) | [BOM] |

**You verify:** [ ] stock C94320/C94321 · [ ] datasheet + GD32F1x0 user manual · [ ] imported footprint vs datasheet land pattern

### 4c. 5 V buck

| Part | Vin | Iout | Type | Package | Status | Source |
|---|---|---|---|---|---|---|
| **MP2359** (original) | 4.5–24 V | 1.2 A | Non-synchronous (needs SS14) | SOT-23-6 | **Not recommended for new designs** (still produced) | https://www.monolithicpower.com/en/products/mp2359.html |
| MP2331H (MPS replacement) | 4.2–24 V | 2 A | Synchronous | SOT-583 | Active | https://www.monolithicpower.com/en/mp2331h.html |

MP2359: V_FB = 0.810 V typ (0.790–0.830), 1.4 MHz, 1.8 A current limit. Datasheet: https://docs.rs-online.com/48a6/A700000013717454.pdf
Tradeoff: MP2359 is an exact copy of a proven board. MP2331H is a current part, but a new footprint and layout.

| Ref | Part / value | Footprint | Role | Tag |
|---|---|---|---|---|
| U3 | MP2359DJ-LF-Z | SOT-23-6 | Buck, VIN → 5 V | [BOM] |
| L1 | 10 µH | BOM says R0603 (wrong) | Energy storage. Pick a shielded part, I_sat ≥ 1.5 A (G14) | [BOM] value, [INF] size |
| D1 | SS14 | SMA | Catch diode | [BOM] |
| C7 | 22 nF | 0603 | Bootstrap cap (G12) | [INF] |
| R3 / R2 | 49.9 kΩ / 9.76 kΩ | 0603 | Feedback divider → about 4.95 V. **Recompute yourself** | [BOM] |
| R7 | 100 kΩ | 0603 | EN pull-up (G10) | [INF] |
| C9 | 10 µF | 1206 | Probably the input cap (G8) | [INF] |
| C8 | 47 µF | 1206 | Input or output bulk? (G8) | [INF] |
| C4, C5 | 22 µF | 0603 | 5 V out / LDO in (G9) | [INF] |
| JP1 | 0 Ω / solder jumper | 0603 | Optional buck bypass for a 5 V input | [NEW] |

**You verify:** [ ] FC VTX pad voltage + current · [ ] stock MP2359DJ-LF-Z (and MP2331HGTL-Z if considering) · [ ] divider math

### 4d. 3.3 V LDO

| Part | LCSC # | Iout | Vin max | Dropout | Source |
|---|---|---|---|---|---|
| **RT9193-33GB** (original) | **C15651** | 300 mA | 5.5 V | 220 mV @ 300 mA | https://www.lcsc.com/product-detail/Linear-Voltage-Regulators-LDO_Richtek-Tech-RT9193-33GB_C15651.html |
| AP2112K-3.3TRG1 | **C51118** | 600 mA | 6 V | 250 mV @ 600 mA | https://www.lcsc.com/product-detail/C51118.html |

**Depends on G2.** If the LDO only runs the MCU and LEDs, the RT9193 is plenty. If the module needs 3.3 V at 300–500 mA, work out the heat first: P = (V_in − V_out) × I, then ΔT = P × θ_JA (from the datasheet). Decide whether a SOT-23-5 survives, or whether the module needs its own 3.3 V buck.

| Ref | Part / value | Footprint | Role | Tag |
|---|---|---|---|---|
| U2 | RT9193-33GB | SOT-23-5 | 5 V → 3.3 V | [BOM] |
| C1, C2, C3, C6 | 100 nF | 0603 | LDO in/out/BP + MCU decoupling (G9) | [INF] |

**You verify:** [ ] total 3.3 V load (+ buzzer if option a) · [ ] heat math · [ ] stock

### 4e. Buzzer

| Part | LCSC # | Type | Rated V | Current | Source |
|---|---|---|---|---|---|
| **MLT-5020** | **C94598** | Passive electromagnetic, 4 kHz, 5×5 mm | 3 V | (datasheet) | https://lcsc.com/product-detail/Buzzers_MLT-5020_C94598.html |
| KLJ-5020 | C556937 | Same | 3.3 V | 110 mA | https://www.lcsc.com/product-detail/C556937.html |
| FUET-5020 | C391029 | Same | 3 V (2–4 V) | 110 mA | https://www.lcsc.com/product-detail/C391029.html |

These are rated **about 3 V / about 100 mA**, so don't run them straight off 5 V. Options: **(a)** supply from 3.3 V and add about 100 mA peak to the LDO budget, or **(b)** supply from 5 V with a series resistor sized from the datasheet's coil resistance and rated current.

| Ref | Part / value | Footprint | Role | Tag |
|---|---|---|---|---|
| BZ1 | Passive 5×5 buzzer | per part | Tones | [NEW] |
| Q1 | AO3400A / SI2302 (or 2N7002) | SOT-23 | Low-side switch, logic-level gate | [NEW] |
| D2 | 1N4148WS | SOD-323 | Flyback diode across BZ1 | [NEW] |
| R9 | 100 Ω | 0603 | Gate series resistor | [NEW] |
| R10 | 100 kΩ | 0603 | Gate pull-down (silent during boot) | [NEW] |
| R11 | per option (b) | 0603 | Series / volume resistor | [NEW] |

Circuit: supply → (R11) → BZ1 → Q1 drain, Q1 source → GND, D2 across BZ1 (cathode to supply), PA5 → R9 → gate, R10 gate → GND.
**You verify:** [ ] datasheet (rated V, coil R, current, polarity) · [ ] option a or b + math · [ ] stock

### 4f. UI

| Ref | Part / value | Footprint | Role | Tag |
|---|---|---|---|---|
| SW1 | TS24CA | SMD | Button (PA6) | [BOM] |
| LED1 / LED2 / LED3 | Red / Green / Blue | 0603 | Power (PA4) / FC connected (PA3) / SmartAudio msg (PA2) | [BOM] parts, [FW] pins |
| R4, R5, R6 | 1 kΩ | 0603 | LED current limit (about 1–1.5 mA) | [BOM] |

### 4g. Connectors and pads

| Ref | Part | Footprint | Role | Tag |
|---|---|---|---|---|
| CN1 | JST SM06B-GHS-TB (GH 1.25, 6-pin) | SMD R/A | FC harness: RX, VCC, GND, VID, GND, 5V | [BOM] |
| RF1 | KH-MMCX-PBS | SMD MMCX | Antenna (copy the RF trace, G15) | [BOM] |
| H1–H7 | 1.5 mm pads | — | AUD, RX, 5V, VID, VCC, GND (drop AUD) | [BOM] |
| TP1–TP3 | Test pads | — | PB5, PA1, PA0 for possible power control | [NEW] |

### 4h. Removed (audio)

| Ref | Part | Note |
|---|---|---|
| U9 | MAX9812LEXT-T | Drop |
| MIC1 | 4 mm electret | Drop |
| R8 | 10 kΩ | Drop (mic bias; it uses the plain `R0603` footprint, unlike the `_S` parts). Confirm with G13 |
| C10–C12 | 100 nF | Drop, after G13 |
| — | Module AUDIO pin | Per the TX5823 datasheet: leave it open or AC-couple it to GND |

### 4i. Commodity parts (sanity-check stock only)
AO3400A / SI2302 / 2N7002 · 1N4148WS · SS14 · 0603 R/C (check **voltage ratings** on bulk caps) · SM06B-GHS-TB · KH-MMCX-PBS · TS24CA

---

## 5. MCU pin map (GD32F130Gx, OpenVTx Generic target [FW])

| Pin | OpenVTx name | Function | Connects to | Check |
|---|---|---|---|---|
| PA9 | UART_RX = UART_TX | Half-duplex UART | RX pad / CN1 RX | G5 |
| PB3 | SPI_SS | Chip select | Module CH2 (SPI_LE)? | G3 |
| PA15 | SPI_CLOCK | SPI clock | Module CH3 (SPI_CLK)? | G3 |
| PB4 | SPI_MOSI | SPI data (write-only) | Module CH1 (SPI_DATA)? | G3 |
| PA0 | VREF | PA enable output | TP3 | G4 |
| PA1 | VPD | ADC, power detect | TP2 | G4 |
| PB5 | RTC_BIAS | PWM (TIMER2 CH1), PA bias | TP1 | G4 |
| PA4 / PA3 / PA2 | LED1 / LED2 / LED3 | Status LEDs | R4–R6 → LEDs | G6 |
| PA6 | BUTTON | Button input | SW1 | G6 |
| **PA5** | (new) BUZZER | PWM, **TIMER1 CH0** | R9 → Q1 gate | G7. Not on TIMER2, because PB5 uses it and channels on one timer share a frequency |
| PA13 / PA14 | — | SWDIO / SWCLK | DIO / CLK pads | |
| NRST, BOOT0 | — | Reset / boot | R1? | G11 |
| VDD, VDDA, VSS | — | Power | 3.3 V / GND + 100 nF each | VDDA feeds the ADC |

---

## 6. Open questions
Resolved: module pinout/power (G1, G2, G4), buck decision (Option A), cap roles (G8, G9), R1/R7 (G10, G11), L1 size (G14).
Still open:
1. **TPS54202 support parts**: inductor value, output cap, BOOT cap, FB divider (from its datasheet).
2. **Confirm the module listing** states 3.5–5 V (or 5 V) before ordering.
3. Your FC's VTX pad voltage/current (sets the input cap rating and buck input range).
4. Buzzer supply option (3.3 V vs 5 V + series resistor) and part.
5. Button pull-up fix (hardware 10k and/or firmware change).
6. Buzzer firmware: stock OpenVTx has no buzzer support, so you'll add a TIMER1 tone driver plus beep patterns (good C practice).
7. License of the OSHWHub design before publishing a derivative.

---

## 6b. Main ICs: datasheet + availability check (2026-12-18)

| Role | Original (BOM) | Status | Options | LCSC # | Stock / price seen | Datasheet |
|---|---|---|---|---|---|---|
| MCU | GD32F130G8U6TR | Active | **Keep** (G6U6 also works) | **C94321** (G6: C94320) | 1,681 in stock, from ~$0.86 | in `datasheets/` ✔ |
| 5 V buck | MP2359DJ-LF-Z (MPS) | **Not recommended for new designs** (genuine still sold, ~$2.55 at DigiKey) | **A) Pin-compatible clone** (true drop-in, layout unchanged): JSMSEMI MP2359DJ-LF-Z-JSM / MSKSEMI MP2359DJ-LF-Z-MS | C18198375 / C30197555 | ~27k / ~13k in stock, ~$0.13–0.27 | MPS MP2359 datasheet (link below) |
| | | | **B) TI TPS54202DDCR**: 4.5–28 V in, 2 A, **synchronous (no catch diode)**, SOT-23-6, 500 kHz, internal compensation, 5 ms soft start, **spread-spectrum EMI reduction** | **C191884** | ~279k in stock, from ~$0.10 | https://www.ti.com/lit/ds/symlink/tps54202.pdf |
| | | | C) MPS MP2331H (official MPS replacement): SOT-583, thin stock (~100 at MPS, not seen at LCSC) → **skip** | — | — | — |
| 3.3 V LDO | RT9193-33GB | Active | **Keep** (load = MCU + LEDs only). Alt: AP2112K-3.3 | **C15651** (alt C51118) | tens of thousands in stock | RT9193 datasheet from the LCSC page |
| RF module | TX5823 | Sold on AliExpress | ~$15, 200 mW, 11-pin, 3.5–5 V | — | — | listing images in `datasheets/` ✔ |

**If you pick TPS54202 (option B), the buck section changes:**
- **Different pinout** (same SOT-23-6 package): redo the symbol hookup; **verify pin order in its datasheet**.
- **Delete D1 (SS14)**: synchronous = a second internal switch replaces the diode.
- **FB reference = 0.596 V** (vs 0.81 V) → **recompute the divider**: V_out = 0.596 × (1 + R_top / R_bot).
- **500 kHz vs 1.4 MHz** → check the datasheet's recommended **inductor value** and **output cap** for 5 V out (likely a larger L than 10 µH).
- Use the datasheet's recommended **BOOT cap** and EN connection.
- Bonus: 28 V max input gives margin on a 12 V pad (and even 6S), and spread spectrum helps keep switching noise out of analog video.

MPS MP2359 datasheet: https://docs.rs-online.com/48a6/A700000013717454.pdf

---

## 7. KiCad library tool

| Tool | What it does | Notes |
|---|---|---|
| **JLCImport** (`jvanderberg/kicad_jlcimport`) **← recommended** | Search LCSC/JLC, then import symbol + footprint + 3D model together. Also does JLC stock/price checks and assembly files | Plugin (PCB Editor → External Plugins), CLI (`jlcimport-cli`) or GUI (`jlcimport-gui`). For the schematic stage: import once and the symbol appears in Eeschema. https://github.com/jvanderberg/kicad_jlcimport |
| kicad-lcsc-suite | Parametric search, JLC + LCSC stock, import | https://github.com/Hung-Chi970104/kicad-lcsc-suite |
| easyeda2kicad | CLI converter | Works, but takes more manual steps |

Rules: **check every imported footprint against the datasheet land pattern** (especially the QFN-28). Draw the TX5823 symbol and footprint yourself. Keep everything in one project library (`Open_VTX/libs/`). Passives, LEDs, MOSFET, diodes and buzzer can use KiCad's built-in `Device` / `Transistor_FET` symbols. Only the ICs need importing.

---

## 8. Datasheet folder (`Open_VTX/datasheets/`)
- [ ] TX5823 (your exact listing)
- [ ] RTC6705 (SPI register reference)
- [ ] GD32F130xx datasheet + GD32F1x0 user manual
- [ ] MP2359 (and MP2331H if considering)
- [ ] RT9193 (and AP2112K if considering)
- [ ] Buzzer (chosen part)
- [ ] MOSFET (chosen part)


---

## 11. Board audit (2026-12-20)

Audit inputs: board `Open_VTX.kicad_pcb` (saved 11:13), `Open_VTX.net`, `ERC_final.rpt`, `DRC_final_agin.rpt`, the datasheets in `datasheets/`, and the OpenVTx firmware (Generic_GD32F130). All results are **candidates to verify**. RF numbers come from a rough transmission-line model, not a field solver.

### 11a. Passed
| Check | Result |
|---|---|
| Schematic ↔ board parity | 45 parts, 137 pin-net pairs, **0 mismatches** |
| ERC / DRC leftovers | No real errors. DRC: copper/silk at the edge on RF1 and SW1 (expected), starved thermal TX1.9 (via in pad, fine), TP5 courtyard vs SW1 peg (harmless) |
| Buck V_OUT | 0.596 × (1 + 100k/13.7k) = **4.95 V** |
| Buck UVLO (511k/105k) | Turns on **6.74 V**, turns off **5.83 V** → feed it from the FC's 9–12 V pad. A 5 V pad will not start it |
| EN pin at max input | 12 V → 2.2 V; 25 V → 4.5 V (abs max 7 V) ✔ |
| Inductor | Ripple 0.39 A p-p at 12 V in; peak ≈ 0.75 A at 0.55 A load vs I_sat 1.65 A ✔ |
| Buck passives | Match TI's 5 V reference row (15 µH, 2×22 µF, 100k/13.3k, 75 pF) |
| LDO RT9193-33 | VIN 4.95 V (abs max 6 V) ✔, EN tied to VIN (max 5.5 V) ✔, pinout 1 VIN, 2 GND, 3 EN, 4 BP, 5 VOUT ✔ |
| AO3400A | V_GS(th) max 1.45 V, R_DS(on) < 48 mΩ at 2.5 V → fully on from 3.3 V GPIO ✔ |
| 1N4148WS | 150 mA continuous, 300 mA repetitive, 75 V ✔ (buzzer ≤ 100 mA) |
| Button | 10k pull-up to 3.3 V, press = low = `BUTTON_PRESSED` (0) in firmware ✔. With the hardware pull-up, `gpio_in_setup(BUTTON,1)` is optional |
| Q1 at boot | R7 100k holds the gate low while PA5 floats ✔ |
| TX1 placement | Courtyard x 90.2–109.9 fits inside the 89.84–110.16 body ✔ |

### 11b. Findings (most important first)
| # | Finding | Why it matters | Candidate fix | Decision |
|---|---|---|---|---|
| A1 | **RF path is low impedance.** The In2 GND pour sits 0.21 mm under the 1.0 mm MMCX center pad (≈26 Ω) and the 0.9 mm trace (≈28 Ω) | Rough model: VSWR ≈ 3, ≈1.4 dB mismatch loss (~25% of 200 mW), and more power reflected back into the PA | Add an In2 **rule area (no copper)** under RF1's center pad so it references In1 (≈77 Ω), and narrow the trace to **0.36 mm** (≈49 Ω over In2) → ≈0.3 dB. Optional: also void In2 under TX1 pin 10 | ✔ Fixed (F1). Original board checked first: it has the **same** layout (≈1 mm path, solid In1 + In2 under it), so it worked but likely lost the same ≈1 dB. The fix is a deliberate improvement over the original |
| A2 | **TX5823 supply** = 5 V rail. The spec sheet says 3.2–3.4 V; your listing says 3.5–5 V; the original board fed 5 V | Wrong module = dead module | Buy the 3.5–5 V listing. At bring-up, check 4.95 V **before** fitting TX1. If you end up with a 3.3 V-only module: R5 → **22.1k** (buck = 3.3 V; LDO then gives ≈3.1 V, which is fine for the MCU) | ✔ Buying the 3.5–5 V listing |
| A3 | **MMCX slot is 3.45 mm**, which equals the connector tongue (3.45). The datasheet asks for **3.55** plus R0.40 corner reliefs; the footprint has sharp inner corners | A tight slot plus the router's ≈0.5 mm corner radius → the connector may not drop in fully | Widen the slot to 3.55 and add dog-bone reliefs, or keep it and file the slot by hand with a needle file | ✔ Fixed (F2), no filing. Original board's slot: **3.81 × 5.77 mm**, square corners |
| A4 | **Two-sided board.** TX1 and RF1 are on the bottom; everything else is on top | Second-side reflow can drop or shift parts | Stencil-reflow the top only, then **hand-solder TX1 and RF1** with an iron (big castellated pads). The via-in-pad on the TX1 pads is fine with an iron; just add a bit more solder | ✔ **Stencil + reflow both sides.** Top first, bottom (TX1, RF1) last. No castellations on this PCB (the half-holes are on the bought module), so no extra fab cost |
| A5 | **QFN EP vias** (2 × 0.3 mm) sit inside the EP paste windows | Paste wicks down the via → voids, and less solder under the EP | Acceptable (tented on the back). Optional: move the vias to the gaps between paste squares, or shrink paste there | ✔ Accepted as is |
| A6 | **HASL + 0.4 mm-pitch QFN** | HASL is uneven on fine pitch → bridges/opens under a stencil | Pick **ENIG** if the price difference is small at checkout | ✔ **ENIG** |
| A7 | **Buzzer**: OpenVTx has **no buzzer code**, and the buzzer runs from the LDO | Silent until firmware is written. Up to 100 mA on the LDO → ≈0.2 W, ≈+50 °C (θ_JA 250 °C/W); fine for beeps, warm for a long lost-model alarm | Write a PA5 4 kHz PWM driver. Optional: feed the buzzer from +5 V through a ≈10 Ω series resistor to take the load off the LDO | ✔ You'll write the buzzer firmware. Hardware unchanged |
| A8 | **Input protection**: no TVS, no reverse-polarity protection | The 9–12 V pad is regulated, so this is OK. Raw 5–6S VBAT with spikes can pass 30 V (abs max) | Keep it on the 9–12 V pad. C1 ≥ 25 V (35 V if you ever use VBAT); C4/C5 ≥ 10 V (16 V better, for DC bias) | Use the 9–12 V pad; apply these ratings when picking caps |
| A9 | **SW1 actuator** sticks out only **0.28 mm** past the edge | Hard to press with a finger once installed | Press it with a hex driver, or move SW1 up ≈0.6 mm (check pad-to-edge clearance) | ✔ Fine as is |
| A10 | **Power levels**: PA0/PA1/PB5 are unused | Betaflight power changes do nothing (fixed ≈200 mW, same as the original) | Known / accepted | ✔ |
| A11 | **Housekeeping** | — | (a) Function fields don't match the refs (TP1 says "TP5", U2/U3 swapped) → BOM confusion; (b) 16 silk labels at 0.6–0.7 mm may print fuzzy; (c) press **B**, re-run DRC and save before the Gerbers; (d) BOM with LCSC numbers still to do | (a) ✔ Fixed (F3); (b) accepted; (c) you'll do it before export; (d) still open |

### 11c. Bring-up order (suggested)
1. Top side only (no TX1, RF1 or buzzer): bench supply at 12 V, 0.2 A limit → check VIN current, **+5V ≈ 4.95 V**, **+3.3V ≈ 3.3 V**.
2. Flash over SWD (TP pads): OpenVTx bootloader + firmware. LEDs should blink.
3. Solder RF1 + TX1. **Never power with no antenna attached** (it can kill the PA).
4. Connect to the FC: check SmartAudio (blue LED), change the channel, check the video on goggles.

### 11d. Fix log (2026-12-20, Claude)
Backup before these edits: `Open_VTX/Open_VTX.before-audit-fixes.kicad_pcb.bak` (delete after the next DRC passes).

| # | File(s) | Change | Check |
|---|---|---|---|
| F1 | `Open_VTX.kicad_pcb` | **RF path.** (1) RF1 → TX1.10 trace **0.9 → 0.36 mm** (B.Cu, ≈49 Ω over In2 GND at 0.21 mm, JLC7628). (2) New **rule area on In2** `RF: no In2 copper under MMCX pin pad`, x 104.6–106.15, y 86.5–89.95, keepout copper pour/tracks/vias, so the 1.0 mm MMCX pin pad references In1 (≈1.29 mm away) instead. Model: ≈1.4 dB → ≈0.3 dB mismatch loss | Press **B**: the In2 pours should show a rectangular hole under the MMCX pin pad. In1 stays solid |
| F2 | `Open_VTX.kicad_pcb` (RF1) + `JLCImport.pretty/KH-MMCX-PBS.kicad_mod` | **MMCX slot** widened **3.45 → 3.55 mm** (datasheet value), depth unchanged (4.57 mm). Added **R0.5 mouse-ear reliefs** at both inner corners (R0.5 instead of the datasheet's R0.4, so a 1.0 mm router bit can cut them). The ears clip a corner of each GND pad; the fab mills that copper away | New DRC copper-to-edge items on RF1's GND pads = expected. The outline must still be closed (no "board outline" error) |
| F3 | `Open_VTX_Schematic.kicad_sch` + `Open_VTX.kicad_pcb` | **Function fields** now match the refs: TP1 GND, TP2 3.3V, TP3 NRST, TP4 SWCLK, TP5 SWDIO; U2 = 3.3 V LDO, U3 = MCU | Board and schematic changed together, so parity holds |

Comparison with the original board (Gerbers in `PCB_PCB_OpenVTX-TX5823_2_...zip/`): it is also a 4-layer board. MMCX pin pad to module pad ≈1 mm wide on the bottom, In1 **and** In2 solid copper under it (same as ours before F1). Slot 3.81 × 5.77 mm, square corners, no relief drills.

### 11e. DRC re-check + BOM (2026-12-20)
- `DRCAGAAAIN.rpt` (11:38) was run on **`Open_VTX-rounded.kicad_pcb`** (the old copy), not the fixed `Open_VTX.kicad_pcb`. Its copper-to-edge items still point at the old 3.45 mm slot corner (103.65, 86.722), and its one new item is "KH-MMCX-PBS does not match library" (the library has the new slot, the old board doesn't). 0 unconnected, nothing else new. **Re-run DRC on `Open_VTX.kicad_pcb`** (open `Open_VTX.kicad_pro`, then open the board from *that* project). `Open_VTX.kicad_pcb` itself was untouched since F1–F3 (no overwrite)
- **BOM:** `OpenVTX-BOM.xlsx` (top folder). 31 line items, 40 parts per board (TP1–5 are bare pads). LCSC numbers are candidates checked 2026-12-20; confirm stock before ordering. Choices worth knowing: C1 = **50 V** 10 µF 1206 (C13585), so it keeps more capacitance at 12 V and covers VBAT; R1 = 511k (KOA, C4223846), with 510k (C23192) as a drop-in alternative; LEDs = KENTO 0603 red/green/blue (C2286 / C12624 / C2288); TX1 from AliExpress (3.5–5 V listing)
- **DRC on the fixed board (`DRCCORRECT.rpt`, 11:43, `Open_VTX.kicad_pcb`): PASS.** 41 items, all expected/accepted: 0 unconnected, 0 footprint errors, outline closed, MMCX footprint now matches the library. Changes vs before: the old 0.15 mm pad-2-to-slot item is gone (the wider slot moved the edge away from the pad); the R0.5 ears **do not** actually touch the GND pad copper (no item for it); one new item: GND stitching via at (102.45, 86.35) is 0.41 mm from the left ear (rule 0.5). That's above JLC's routed-edge minimum, so it's accepted as is. Remaining: RF1 pads at the edge (by design), TX1.9 starved thermal (via in pad), TP5/SW1 peg, silk warnings, TS24CA + test pad library mismatches (flipped copies)
- **Order settings to match the RF math:** 4 layers, 1.6 mm, stackup **JLC04161H-7628**, ENIG, stencil top + bottom

### 11f. Production files check (2026-12-20, 11:46 export)
`Open_VTX/production/Open_VTX.zip` (Fabrication Toolkit) checked layer by layer: **PASS.**
| Check | Result |
|---|---|
| Layers in zip | F/In1/In2/B copper, F/B mask, F/B paste, F/B silk, Edge.Cuts, PTH + NPTH drill (+ drill maps) ✔ |
| Exported from the fixed board | Board saved 11:44 with zones filled (573 KB), Gerbers 11:46 ✔ |
| RF trace | 0.36 mm on B.Cu ✔ |
| In2 under MMCX pin pad | Copper-free rectangle present in the In2 Gerber ✔ |
| Slot | 3.55 mm with both corner ears in Edge.Cuts ✔ |
| Drills | 50 × 0.30 mm vias (PTH); NPTH 4 × 3.2 mm mount holes + 2 × 0.7 mm SW1 pegs ✔ |
| Paste | Top: all top parts incl. 4-square QFN EP. Bottom: only TX1 + RF1 (test pads have none) ✔ |
| BOM/CPL CSVs | Only for JLC assembly → not used (self assembly). `ibom.html` = interactive placement guide for hand assembly |
| Cosmetic | C2/C3 value "0.1µF" vs "100nF" on the others → split BOM lines; harmless |

Order: upload the zip only; 4 layers, 1.6 mm, JLC04161H-7628, ENIG; stencil top + bottom; no PCB assembly.
