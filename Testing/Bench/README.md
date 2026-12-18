# Bench results: Rev 1, 22 November 2026

One day of power-stage characterization at 30 V and up to 10 A DC in one phase (Korad KA3005P supply, Rigol DHO804
scope with hand-held ×10 probes, DMM, thermocouple). The T-Motor MN601-S was the load, parked by a DC current vector
or spinning unloaded without the encoder.

| Read this | What |
|---|---|
| [`BENCH.md`](../../BENCH.md) | The full bench report: circuit, methods, measured specification, 15 test cases with labelled scope captures, findings, Rev 2 list |
| [`FOC_Motor_Controller_Sim_and_Bench_Results.pdf`](../../Documentation/FOC_Motor_Controller_Sim_and_Bench_Results.pdf) | The early tests (October): three LTspice decks against scope captures, 17 slides |
| [`PROBE_MAP.png`](PROBE_MAP.png) ([PDF](PROBE_MAP.pdf)) | Top view with every test point and usable ground pad |
| [`CHAR_LOG.md`](CHAR_LOG.md) | Lab notebook: every run with its conditions and numbers, including failed and repeated ones |
| [`CHARACTERIZATION_PLAN.md`](CHARACTERIZATION_PLAN.md) | The test plan written before the session, with the energy tiers |
| [`plots/`](plots/) | Python plots used in the report: supply, UART and thermocouple logs, and the undershoot summary |

## Raw data

`char/<test>/<timestamp>/` holds the raw waveforms (`.npz`), scope screenshots and per-test JSON / CSV for every run,
including failed and repeated ones.

| Folder | Test |
|---|---|
| `A12` | Bus-voltage reading, OV / UV thresholds |
| `A3` | +3V3 and +5V rails |
| `A5`, `A5b`, `A5c` | Current-sense scale: DMM in series with the supply, shunt voltage on the scope, floating DMM across the shunt |
| `B1`, `B1neg` | Phase A switch node vs current, sourcing and sinking |
| `B4`, `B4neg` | Gate-current (IDRIVE) sweep on the high-side and low-side hard edge |
| `B5`, `B5b` | Bus at the input terminals, idle and during a sensorless spin |
| `B6` | Shunt-side pins during the hard edges |
| `B7` | Phases B and C switch nodes |
| `B8` | Phase A edges and bus ripple at 12 V and 24 V |
| `B9` | Switch node on the gate driver's sense trace (TP38) |
| `B10` | Phase C hard edges vs current and vs IDRIVE |
| `B11` | Repeatability of the ringing readings over fresh probe placements |
| `B12` | Phase C hard edges up to 10 A at IDRIVE 7 |
| `BEMF` | Back-EMF while coasting |
| `C1b`, `C2` | Phase C current reading at high duty; B vs C mismatch at 50–95 % duty |
| `D1C1`, `D1b` | Firmware over-current trip and its latency |
| `DMM` | DMM spot checks, board idle |
| `DT` | Dead time: MCU vs DRV8323 setting |
| `DTC`, `DTC2` | Bridge voltage-error compensation |
| `E1` | Thermal, rotor parked |
| `F2` | Gate driver VDS short-circuit trip |
| `FW` | Firmware changes from the findings, verified on the board |
| `MOTOR_R` | Motor winding resistance, 4-wire |
| `NP` | No-probe batch: CSA offsets, noise, stop paths, 50 sensorless starts, brown-out |
| `REGEN` | Braking into the bus |

## Script

[`instruments.py`](instruments.py) drives the supply and scope (written by Claude). Run on its own, it prints the
instrument identities and supply state and changes nothing.
