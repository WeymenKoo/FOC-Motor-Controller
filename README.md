# FoC Motor Controller · Rev 1

Single-axis FOC controller for one joint of a cat-scale biped. 70 × 70 mm, 6 layers, designed for a 12S bus, with CAN-FD and an on-board encoder.

**Status:** Rev 2 changes listed in [`BENCH.md`](BENCH.md); on hold for capstone.

**Measured / not tested:** measured at 30 V and 10 A DC in one phase, sensorless, 3,000 rpm unloaded (22 Nov 2026). Not tested: 12S bus, 10 A RMS, shaft load, encoder, CAN-FD.

<table>
  <tr>
    <td width="33%" align="center"><img src="Documentation/images/gallery/board.jpg" alt="Assembled Rev 1 board on a dark desk"><br><sub>Rev 1</sub></td>
    <td width="33%" align="center"><img src="Documentation/images/gallery/top-labelled.jpg" alt="Top side render with the main parts labelled"><br><sub>Top: bridge, driver, bulk caps</sub></td>
    <td width="33%" align="center"><img src="Documentation/images/gallery/bottom-labelled.jpg" alt="Bottom side render with the main parts labelled"><br><sub>Bottom: encoder under the shaft</sub></td>
  </tr>
  <tr>
    <td width="33%" align="center"><img src="Documentation/images/gallery/bench.jpg" alt="Rev 1 on the bench with the motor, a scope, a supply and a meter"><br><sub>Bench, 22 Nov 2026</sub></td>
    <td width="33%" align="center"><img src="Documentation/images/gallery/test-upright.jpg" alt="Render of the board on its 3D-printed upright with the motor behind it"><br><sub>Test upright (render)</sub></td>
    <td width="33%" align="center"><img src="Documentation/images/gallery/gui.jpg" alt="Spin control page of the bench GUI"><br><sub>FOCLINK, the bench GUI</sub></td>
  </tr>
  <tr>
    <td width="33%" align="center"><img src="Documentation/images/gallery/layers.jpg" alt="Exploded view of the six copper layers"><br><sub>Six copper layers</sub></td>
    <td width="33%" align="center"><img src="Documentation/images/gallery/signal-layers.jpg" alt="The four routing layers overlaid"><br><sub>Routing layers overlaid</sub></td>
    <td width="33%" align="center"><img src="Documentation/images/gallery/layout.jpg" alt="Top and bottom layout with numbered call-outs"><br><sub>Layout, called out</sub></td>
  </tr>
</table>

| | |
|---|---|
| Bus | 12S lithium pack: 44.4 V nominal, 50.4 V full (design, tested to 30 V). Continuous limit 51 V (TVS stand-off). Absolute max 65 V (DRV8323); 70 V for the LMR36520, 65 V recommended. The TVS breaks down at ≥ 56.7 V and clamps at up to 82.4 V, above both: an accepted Rev 1 risk that relies on over-voltage protection upstream (Rev 2 fix) |
| Phase current | 10 A RMS continuous, 14 A peak (design target, not yet reached) |
| MCU | STM32G431RB, 170 MHz Cortex-M4F |
| Gate driver | TI DRV8323S (SPI, 3 integrated current-sense amplifiers) |
| Power stage | 6 × Infineon ISC030N10NM6, 100 V, TDSON-8 |
| Current sensing | 3 × 3 mΩ low-side shunts, Kelvin-connected |
| Position | AS5047P 14-bit magnetic encoder, on the back of the board under the motor shaft |
| Comms | CAN-FD (TCAN1044), UART to the bench GUI, SWD |
| DC link | 3 × 100 µF / 100 V aluminium polymer + 9 × 4.7 µF / 100 V X7R next to the FETs |
| Power tree | SMCJ51CA TVS → LMR36520 buck to 5 V → TLV75733 LDO to 3.3 V (analog shares the digital 3.3 V) |
| Board | 70 × 70 mm, 6 layers, KiCad 10, fabricated and assembled by JLCPCB |
| Code | Firmware, FOCLINK GUI and bench scripts written by Claude (Anthropic), which also proposed the firmware limits inside my caps. Hardware, test plan, bench work, the caps and approval of every limit by me. Firmware in a private repo |

## Files

| File | What |
|---|---|
| [`Documentation/FoC_Motor_Controller_Schematic.pdf`](Documentation/FoC_Motor_Controller_Schematic.pdf) | Schematic, 14 pages |
| [`Documentation/FoC_Motor_Controller_PCB_Artwork.pdf`](Documentation/FoC_Motor_Controller_PCB_Artwork.pdf) | Board drawing |
| [`Documentation/FOC_Motor_Controller_Sim_and_Bench_Results.pdf`](Documentation/FOC_Motor_Controller_Sim_and_Bench_Results.pdf) | Early simulation-vs-bench slides (October), 17 slides. Partly superseded: the motor resistance, control mode and bus maximum in them are out of date, see [`BENCH.md`](BENCH.md) |
| [`Hardware/Project Outputs/Fabrication/FoC_Motor_Controller_Rev1.zip`](Hardware/Project%20Outputs/Fabrication/FoC_Motor_Controller_Rev1.zip) | Gerbers + drill (JLCPCB) |
| [`Hardware/Project Outputs/BOM/For_Upload_FoC_Motor_Controller_Rev1_BoM.csv`](Hardware/Project%20Outputs/BOM/For_Upload_FoC_Motor_Controller_Rev1_BoM.csv) | BOM (JLCPCB upload) |
| [`Hardware/Project Outputs/Assembly/FoC_Motor_Controller_Rev1_positions.csv`](Hardware/Project%20Outputs/Assembly/FoC_Motor_Controller_Rev1_positions.csv) | Pick-and-place |
| [`Hardware/FoC Motor Controller.kicad_pro`](Hardware/) | KiCad 10 project (local libraries in `Hardware/Libraries/`) |
| [`docs/motor-intuition-bench.html`](https://weymenkoo.github.io/FOC-Motor-Controller/motor-intuition-bench.html) | Interactive learning page on PMSM physics and FOC, one offline HTML file (written by Claude). Opens in the browser via GitHub Pages |
| [`Testing/`](Testing/) | LTspice decks, raw scope captures, bench scripts (Python, written by Claude). Bench summary: [`Testing/Bench/README.md`](Testing/Bench/README.md) |

## Status

Rev 1 built and bench-tested at 30 V / 10 A DC per phase (22 Nov 2026). Not tested: 12S bus, 10 A RMS, shaft load, encoder, CAN-FD.

| Result | Value |
|---|---|
| Current sense | within 1–2 % (phase A, 3 A and 5 A) |
| Switch node, low-side hard edge | Phase A, at the phase pad: −10 V at default IDRIVE (driver pin rated −7 V) → −0.8 V at 190/380 mA. Phase C at that setting: up to −3.5 V |
| Gate-driver short-circuit trip | ≈ 280 A at default VDS setting → 0.13 V (≈ 48 A cold). Both scaled from a measured 22–23 A trip at 0.06 V |
| Firmware OC trip | 9.5 µs after sample, ≤ 50 µs worst case |
| Heartbeat watchdog | 501 ms (500 ms set) |
| Sensorless starts | 50 / 50 |

Full results and the Rev 2 list: [`BENCH.md`](BENCH.md).

## How AI was used

I set the requirements, architecture, parts and limits, and signed off every result. Claude (Anthropic) wrote the firmware, the bench GUI and the test scripts, built the SPICE models, drove the supply and scope while I probed, and proposed firmware limits inside caps I set, and I reviewed and approved each one before it was used. Claude also reviewed the schematic and checked part sizing; the decisions, the schematic capture and the layout are mine. The 22 Nov bench day took 5 h 14 min for 56 saved runs (measured). What it did, what it got wrong and what caught it: [`docs/ai-workflow/`](docs/ai-workflow/README.md).

<p align="center">
  <a href="docs/ai-workflow/README.md"><img src="Testing/Bench/PROBE_MAP.png" width="100%" alt="Probe map: every test point and ground pad on the board, generated from the KiCad file for the bench day"></a>
</p>

## Licence

Hardware design files (`Hardware/`, `Documentation/`): [CERN-OHL-S-2.0](LICENSE). Scripts in `Testing/`: [MIT](LICENSE-MIT).

<p align="center"><sub>Board renders and layer views are made from the KiCad board files. Not AI-generated.</sub></p>
