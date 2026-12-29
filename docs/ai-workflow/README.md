# AI-assisted workflow (simulation, firmware, bench)

This page records how I used Claude (Anthropic's AI assistant) on the FoC Motor Controller Rev 1, what it did, where it was wrong, and how each of its outputs was checked. I did the schematic capture and the PCB layout myself in KiCad. Claude also reviewed the schematic and checked part sizing, and the decisions were mine. This page covers simulation, firmware and bench testing, which is where Claude did hands-on work. I do not have an intern or a second pair of hands at the bench. On this board Claude filled that role: I held the probes and made the calls, and it drove the supply, the scope and the board, saved every run and kept the notebook.

**Status of the board:** Rev 1 is built. Measured at 30 V and 10 A DC in one phase, sensorless, 3,000 rpm unloaded (22 Nov 2026). Not tested: 12S bus, 10 A RMS, shaft load, encoder, CAN-FD. Full results: [`BENCH.md`](../../BENCH.md).

## Summary

| | |
|---|---|
| What I did | Requirements, part choices, schematic, layout, the fab order. What to test and in what order of risk. Every probe placement. Approval of each new use of the power stage and of every limit before it was raised. Review of each firmware change. |
| What Claude did | LTspice and ngspice models of the half-bridge. The firmware, the bench GUI and its simulator. Instrument control (supply, scope, board over UART), one script per test, data analysis, the lab notebook and the bench report. It proposed and implemented the firmware limits that came out of the bench day. |
| What the team did | There is no team. This is a solo project. |
| How it saw the design | Files only: the KiCad schematic and netlist, datasheets, the CubeMX project, UART telemetry logs. |
| How it saw the bench | Through instruments only: SCPI over USB to the scope, serial to the supply, UART to the board. Waveforms came back as sample arrays and screenshots. |
| What it could not do | See the board, place or check a probe, feel a warm part, or raise the supply's current limit. It could not tell a bad probe contact from a real signal without a check I or a script had to add (see Mistakes). |
| Time, bench day (measured) | **5 h 14 min** from the first run folder (17:04) to the last (22:17) on 22 Nov 2026: 56 saved runs, 203 waveform captures, 19 commits. Raw data: [`Testing/Bench/char/`](../../Testing/Bench/char/). |
| Time, firmware (measured) | 6 calendar days from the first commit (22 Sept) to firmware 0.6.1 (28 Sept), by which point the motor had spun open-loop to 2,000 rpm. Hours worked were not logged. |
| Time, simulation | Dates only: first models 29 to 30 Sept, bench correlation 30 Oct. No duration was logged. |

The bench-day figure is the one I would put weight on. A day like that normally needs two people: one on the probes and one on the instruments and the notebook. I would not call it "AI testing". The speed came from never having to put the probe down to save a file, set a supply or write a number.

## The loop

Blue is AI-generated, green is me, grey is a tool or the bench.

```mermaid
flowchart TD
    classDef ai fill:#DCEBFA,stroke:#1F77B4,color:#0B2545
    classDef human fill:#DFF3E1,stroke:#2CA02C,color:#12351A
    classDef tool fill:#EEEEEE,stroke:#888888,color:#222222

    Q["Question and risk tier<br/>what to measure, how much energy"]:::human
    S["Prediction<br/>SPICE deck or hand calculation"]:::ai
    F["Firmware mode with hard caps<br/>compile-time limits"]:::ai
    A["Approve the scope<br/>review the change"]:::human
    P["Place the probe<br/>supply output off while moving it"]:::human
    T["Test script<br/>sets supply, arms board, captures"]:::ai
    B["Supply, scope, board, motor"]:::tool
    D["Raw data saved per run<br/>waveform, screenshot, JSON"]:::tool
    N["Analysis and notebook entry<br/>result against the prediction"]:::ai
    R["Decide<br/>accept, repeat, or change a limit"]:::human

    Q --> S --> F --> A --> P --> T --> B --> D --> N --> R
    R -. next test .-> Q
    N -. mismatch .-> S
    R -. new limit .-> F
```

## The rules I kept

1. **Limits live in code.** Each use of the power stage (PWM test, motor identification, open-loop spin, sensorless) was a separate scope I approved, with its caps compiled into the firmware and checked in three places. Raising a cap is a code change I review, not a setting. The firmware repository holds the locked build, with the outputs disabled.
2. **Energy goes up in tiers.** Up to 3 A and 60 s per run unattended. 3 to 5 A and thermal soaks with me in the room. Above 5 A, trip tests and gate-drive changes only with me supervising and the motor held down.
3. **The supply switch is the E-stop.** Rev 1 has no hardware E-stop input. The supply's current limit is the second line and the firmware trip is the third.
4. **Every run is saved, including the failed ones.** Numbers in the report come from files in [`Testing/Bench/char/`](../../Testing/Bench/char/), not from memory of a screen.
5. **A simulated number is a prediction until a capture agrees.** And a millivolt reading on a switching board is not trusted until a floating instrument agrees with it.

## 1. Simulation

**September.** The first half-bridge models (ngspice, then LTspice) used a FET model fitted to the ISC030N10NM6 datasheet ([`ISC030N10NM6_fit.lib`](../../Testing/Simulation/lib/ISC030N10NM6_fit.lib)). They answered design questions before the board had switched: voltage margin on the 100 V FETs, whether the snubber footprints needed populating, and gate-drive strength. Two of the conclusions were later reversed (see Mistakes).

The figure below is from the second ngspice run on 30 Sept, as Claude produced it. The top row shows why the first run's shoot-through worry went away once the gate driver's 2 A hold-off was modelled. The bottom row shows the cost of a stronger gate drive: lower switching energy, higher overshoot. The 30 V bench later showed the same trade on the low-side edge.

![ngspice results from 30 Sept: induced gate voltage by driver model, and switching energy and overshoot against gate current](img/sim_sept_gate_drive.png)

**October.** Three LTspice decks, each written to predict a waveform the bench could capture, then compared with the scope on 30 Oct at 12 V. Index: [`Testing/Simulation/README.md`](../../Testing/Simulation/README.md).

| Deck | Simulated | Measured | Verdict |
|---|---|---|---|
| [01 hot plug](../../Testing/Simulation/01_hot_plug/bench/README.md) | Up to 36.3 V peak on a 30 V plug-in (low-ESR case) | 30.1 V peak, no overshoot, two runs | The model was wrong for this bench: it used an ideal source and the supply cannot slew that fast |
| [02 leg switching](../../Testing/Simulation/02_leg_switching/bench/README.md) | 7.0 ns rise, 9.0 ns through the probe model | 8.8 ns | Agrees once the 70 MHz probe is modelled |
| [03 current sense](../../Testing/Simulation/03_standstill_csa/bench/README.md) | 120 mV amplifier pulse at 2 A | 112 mV | Agrees; settled well before the ADC sample |

Simulated against measured, deck 02 (left) and deck 01 (right). Both figures were plotted by Claude from the LTspice output and the scope's raw samples.

| Half-bridge edge: sim and capture overlaid | Hot plug: sim predicted an overshoot the bench did not show |
|---|---|
| ![Phase A high-side turn-on at 12 V, bench capture overlaid on the simulation](../../Testing/Simulation/02_leg_switching/bench/bench02_vs_sim.png) | ![Hot-plug bus voltage, two bench runs against two simulated cases](../../Testing/Simulation/01_hot_plug/bench/bench01_vs_sim.png) |

Where simulation fell short at 30 V: deck 02 predicted a low-side undershoot of −2.5 V at the node (−6.2 V as seen through a long ground clip) at the default gate drive. The bench measured −7.8 to −10 V with a spring ground ([`CHAR_LOG.md`](../../Testing/Bench/CHAR_LOG.md), tests B1neg and B4neg). The layout parasitics in the deck were estimates, and it says so. The measurement, not the model, set the firmware's gate-drive limit.

## 2. Firmware

The firmware, the FOCLINK bench GUI and the scripts were written by Claude. The firmware is in a private repository because it is still in development and I do not want it used on other hardware yet. What I did here was set the order of work, approve each scope, and review the changes.

| Date | Scope I approved | Caps compiled in | Result on the board |
|---|---|---|---|
| 23 Sept | First switching: PWM test, open phase outputs | 12 V supply, 25 kHz, timed run | Duty within ±0.3 %, 200 ns dead time, no overlap |
| 26 Sept | Motor identification | 12 V, 1 A test current, 2 A trip | Phase check passed after a sign fix; R and L identified |
| 27 Sept | Open-loop spin, in tiers | 0.5 A, then 2 A, then 3 A; speed capped below the coast-safe speed | 0.5 A did not move the rotor; spun at 1.5 A; 2,000 rpm on 28 Sept |
| 22 Nov | Sensorless speed and position hold | 32 V bus, heartbeat dead-man; 5 A and a 7 A trip at first, raised under supervision for the 10 A holds | 50 of 50 starts; 3,000 rpm unloaded; the parked rotor became the load for the bench day |

What made this workable without a second firmware engineer:

- **A simulator of the firmware** lets the GUI be tested with no board attached (85 GUI tests).
- **A plant model on the MCU** checked the identification routines before the motor was connected (R within 0.15 %, L within 0.4 %).
- **The GUI logs every signal on every connection.** Three of the bugs below were found by reading those logs afterwards.

GUI screenshots: [`Documentation/images/gui/`](../../Documentation/images/gui/).

On 22 Nov I was at the bench all day and let Claude choose the test order and propose the firmware limits inside the caps above. The limits that came out of the day (gate current, short-circuit threshold, dead time, braking clamp) are listed in [`BENCH.md`](../../BENCH.md#decisions-from-the-session) as chosen and implemented by Claude, reviewed by me, and verified on the board. That is the accurate split and I would rather state it than round it up.

## 3. Bench testing

**Plan.** [`CHARACTERIZATION_PLAN.md`](../../Testing/Bench/CHARACTERIZATION_PLAN.md) was written before the session: the tests, the energy tiers and the pre-test checklist. The goals were mine. The test list and the tiers were worked out in conversation, and Claude wrote the document.

**Probe map.** Claude generated one drawing from the KiCad board file with every test point and usable ground pad, colour-coded by what is safe to probe live, so that a probe position in the notebook means one place on the board. Hand-held probing is the part of the day only I could do, and this was the reference for it.

<p align="center"><img src="../../Testing/Bench/PROBE_MAP.png" width="100%" alt="Top view of the board with every test point and ground pad marked"></p>

**Instrument control.** [`instruments.py`](../../Testing/Bench/instruments.py) drives the Korad KA3005P over serial and the Rigol DHO804 over USB. Each test was a short script on top of it: set the supply, arm the board over UART, hold a current, capture, save, disarm. Probe changes happened with the supply output off.

**Notebook.** [`CHAR_LOG.md`](../../Testing/Bench/CHAR_LOG.md) has every run with its conditions and numbers, written as the day went, including the runs that failed, the hypotheses that were wrong and the readings that were later withdrawn.

**Raw against labelled.** The scope screenshot as saved during the run (left) and the same capture as it appears in the report (right). The labels are added by a script that anchors each call-out to the saved samples. The scope image underneath is unchanged.

| Raw, from [`char/B4neg/20261122_202344/`](../../Testing/Bench/char/B4neg/20261122_202344/) | Labelled, in [`BENCH.md`](../../BENCH.md) |
|---|---|
| ![Raw scope screenshot: phase A low-side turn-on at 440/880 mA gate current](../../Testing/Bench/char/B4neg/20261122_202344/ID11_fall.png) | ![Labelled capture of the same edge: -2.7 V minimum against the -7 V rating](../../Documentation/images/scope/scope_10_lowside_medium.png) |

| Raw, from [`char/C1b/20261122_173922/`](../../Testing/Bench/char/C1b/20261122_173922/) | Labelled |
|---|---|
| ![Raw scope screenshot: phase C low-side window at 95 % duty](../../Testing/Bench/char/C1b/20261122_173922/C1b_cm95.png) | ![Labelled capture: phase C low-side window of 1.9 us with the ADC sample instants marked](../../Documentation/images/scope/scope_15_phaseC_window.png) |

**What the day found.** Three gate-driver power-on settings had to change before the board was safe at 30 V and 10 A. The findings table and the Rev 2 list are in [`BENCH.md`](../../BENCH.md#findings).

## Mistakes the AI made

| What | Effect | What caught it |
|---|---|---|
| First simulation recommended raising gate current to 1.0/2.0 A for shoot-through margin | Would have been the firmware default | A second simulation with a better gate-driver model reversed it; the bench then measured −10 V on the switch node at that setting, against a −7 V rating |
| Snubber loss estimated at 224 mW from C·V²·f | Suggested the 0805 parts were marginal | Its own simulation gave 80 mW; the formula assumed a step edge |
| Deck 01 modelled the bench supply as an ideal source | Predicted up to 36 V on hot plug | The capture: 30.1 V, no overshoot |
| Current-sense signs derived from the datasheet were inverted | First phase check on the motor failed | The phase check itself, before any current loop ran |
| Carried 98 mΩ phase resistance from the firmware's identification into the sims and the control gains | Wrong plant model for two months | An energy balance that did not add up on the bench day, then a 4-wire measurement: 17.97 mΩ |
| Blamed phase C's bad readings at high duty on the reversed shunt | Wrong root cause in the notebook for one test | The next test: the cause was ADC sampling order |
| Quoted a 19 µs trip latency from an assumed sample instant | Overstated latency | Re-measured from the PWM pattern: 9.5 µs |
| A script ran every step of a sweep with no probe contact | One run of empty captures at 3 to 5 A | Reading the captures; the script now checks the probe at zero current and stops on a missed capture |
| Misread the lab supply by 10× | A second false alarm about the current scale | Re-reading the numbers; retracted |
| Streamed 8 recorder signals during a spin without measuring the interrupt cost | Two runs tripped on an interrupt overrun | The firmware's own overrun fault |
| Slow ADC readings (bus voltage, temperature) frozen at their boot value | Over-voltage and over-temperature protection read a stale number for five days | Noticing the same bus voltage in every row of every log |

The pattern: its analysis of data it had captured was reliable, and its first explanation of a surprise often was not. Models were wrong where they depended on parasitics or on the bench supply. Nothing here was caught by Claude re-reading its own work in the abstract. It was caught by a measurement, by an independent instrument, or by a fault the firmware was built to raise.

## What I would do the same way next time

1. Write the test plan and the energy tiers before the session, and have the scripts refuse to run outside them.
2. Save raw samples, a screenshot and the board's telemetry for every run, good or bad.
3. Ask for the prediction before the measurement, and write both down.
4. Cross-check any scale factor with an instrument that shares no ground with the board.
5. Make every protection report the age of its input, and treat "no update" as a fault.

## Reproducing the pictures

- The September figure is a crop of the image Claude delivered in the project chat on 30 Sept. The netlist behind it is not in this repo.
- The probe map is [`Testing/Bench/PROBE_MAP.png`](../../Testing/Bench/PROBE_MAP.png), unmodified.
- Simulation-against-bench figures are the files in each deck's `bench/` folder, unmodified.
- Raw captures are the scope's own screenshots from the run folders.
- Labelled captures are the raw screenshots with a title, legend and call-outs added by a script. The script is not in this repo.
- No picture on this page is AI-generated artwork. The board images in the main README are rendered from the KiCad files.
