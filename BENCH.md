# FoC Motor Controller Rev 1: bench report (Sep to Nov 2026)

One board, tested in three stages: bring-up in September, simulation against the scope in October, and a full day of
power-stage characterization on 22 November. This report is mostly that last day. The early simulation-vs-bench slides
are in [`FOC_Motor_Controller_Sim_and_Bench_Results.pdf`](Documentation/FOC_Motor_Controller_Sim_and_Bench_Results.pdf).

**Result in one paragraph.** At 30 V and up to 10 A the board switches cleanly, measures its own current to within
1–2 % and protects itself, **but only after three of the gate driver's power-on settings were changed**. At its defaults
the DRV8323 puts −10 V on a pin rated −7 V and its short-circuit trip sits at about 280 A. The board cannot absorb
braking energy, cannot read all three phase currents above about 95 % duty, and has no hardware E-stop. Nothing above
30 V, above 10 A, under shaft load, with the encoder or over CAN-FD has been tested yet.

## The circuit

![Three-phase inverter bridge: Q3-Q8 ISC030N10NM6, 3 mΩ low-side shunts R22/R27/R32, DC-link capacitors](Documentation/images/sch_inverter_bridge.png)

Full schematic: [`FoC_Motor_Controller_Schematic.pdf`](Documentation/FoC_Motor_Controller_Schematic.pdf) (14 pages).

- **Bridge:** six ISC030N10NM6 (100 V, 3.0 mΩ max), gate resistors fitted as 0 Ω, so the edge rate is set only by the
  DRV8323's IDRIVE register. The RC snubbers are on the board but not fitted.
- **Bus:** 3 × 100 µF polymer plus 4.7 µF X7R ceramics, about 350 µF in total. Protected by an SMCJ51CA TVS.
- **Current sense:** a 3 mΩ low-side shunt per phase, read by the DRV8323's amplifiers and the STM32G431's ADCs at
  25 kHz PWM. The shunts only carry current while their low-side FET is on (test 6).
- **Designed for:** a 12S bus (44.4 V nominal, 50.4 V full) and 10 A RMS per phase.

## Bench setup, equipment and methods

<table>
  <tr>
    <td width="57%"><img src="Documentation/images/photo_bench_setup.jpg" alt="Bench setup: Rev 1 board and MN601-S motor, Rigol DHO804 scope, Korad KA3005P supply at 30 V, DMM reading a thermocouple"></td>
    <td width="43%"><img src="Documentation/images/photo_bench_scope.jpg" alt="Rev 1 board with the MN601-S motor in front of the DHO804 scope"></td>
  </tr>
</table>

| Equipment | Use |
|---|---|
| **KORAD KA3005P** (0–30 V, 0–5 A) | the supply; current limit set before every output-on; its readback is the input-power reference |
| **RIGOL DHO804** (70 MHz, 12-bit, 4 ch), ×10 probes with spring grounds | switch nodes, shunts, rails and bus over USB-TMC |
| DMM + K-type thermocouple | DC reference, a battery-powered DMM floating across a shunt, FET case temperature |
| **T-Motor MN601-S** | the load: parked by a DC current vector (an inductor), or spinning unloaded (a source of power and kinetic energy) |
| PC, Python ([`instruments.py`](Testing/Bench/instruments.py)) | one script per test: sets the supply, arms the board over UART, captures and logs |

**Methods.**
- **Phase current is not supply current.** A parked rotor needs only the winding's I·R drop, so a 10 A DC hold in one
  phase draws under 1 A from the 30 V supply, while the bridge still hard-switches 30 V at 10 A every PWM period. All
  "10 A" results below are 10 A DC in one phase: the peak of the design point, not 10 A RMS.
- **Bounded runs.** The test firmware needs an ARM command, a heartbeat from the PC, a run-time limit and a healthy gate
  driver before it switches. Energy was raised in tiers: up to 3 A and 60 s unattended; 3–5 A and thermal soaks with me
  in the room; above 5 A, trip tests and gate-drive changes only with me supervising and the motor held down.
- **Probing.** Every probe ground is the board's ground (the supply negative), so only ground-referenced nodes were
  measured: switch nodes, shunts, current-sense outputs, rails. Probe locations are on the
  [probe map](Testing/Bench/PROBE_MAP.png).
- **DC values** come from the DMM and the supply. Millivolt measurements with the grounded scope were spoiled by a ground
  loop, so the shunt check used a battery DMM floating across the shunt.
- **What is shown.** Scope captures are the real screenshots, labelled with the conditions, a channel legend and
  call-outs. Python plots appear only for data the scope cannot show (supply and UART logs, thermocouple readings) or to
  summarize many captures in one view. Every run, including failed and repeated ones, is in
  [`Testing/Bench/char/`](Testing/Bench/char/).

## Measured specification

| Parameter | Rev 1, measured (30 V unless noted) |
|---|---|
| Hard switching edge (high-side, sourcing) | **7.9 ns**, 0.9 V overshoot |
| Low-side hard edge undershoot | **−10 V at the DRV8323 default** (rating −7 V); −2.7 V at 440 / 880 mA; −0.8 V at 190 / 380 mA (phase A, at the phase pad; phase C up to −3.5 V at 190 / 380 mA) |
| Dead time at the switch node | 189–213 ns |
| Current-sense scale | within **1–2 %** (phase A, floating DMM, 3 A and 5 A) |
| Current-sense noise | 20–27 mA RMS per sample, switching or not |
| Current-sense offsets, 12 to 30 V | move less than 7 mA |
| All three phases readable | up to about **95 % duty** (phase C rebuilt from A and B above that) |
| Bus voltage reading | 0.36 % low |
| Firmware over-current trip | outputs off **9.5 µs** after the sample; ≤ 50 µs worst case |
| Gate-driver VDS trip | 22–23 A at 0.06 V; **≈ 280 A at the 0.75 V default**; set to 0.13 V (≈ 48 A cold) |
| Low-side FET case rise, 10 min, still air | +7.5 °C at 3 A, +10.2 °C at 5 A |
| Supply power, 10 A DC hold | 5.8 W for the whole board |
| Sensorless speed, unloaded | to **3000 rpm**; 50 of 50 starts; 6 W at 1000 rpm, 21 W at 3000 rpm |
| Bus ripple, spinning | 58–79 mV p-p between edges (6–21 W) |
| Brown-out | runs to 5 V, off at 4 V, clean restart between 5 and 6 V |
| Heartbeat loss | outputs off at 501 ms for a 500 ms setting |
| Motor (MN601-S) | 17.97 mΩ per phase (4-wire); flux linkage 1.396 mWb |

## Before the characterization day

**Bring-up (September).** The DRV8323 first returned nothing over SPI: the firmware had two pins swapped, and the
driver's open-drain data line could not rise fast enough at 2.66 MHz (it reads correctly at 332 kHz). First switching was
done at 12 V with nothing connected: duty within 0.3 %, 200 ns dead time, 20 enables without a fault. Three firmware
bugs surfaced and were fixed (an ADC sequence one channel short, a wake-up fault latch, frozen housekeeping readings).
Phase C's shunt is wired with the opposite polarity on Rev 1, corrected in firmware. The first motor spin needed 1.5 A to
break the MN601-S's cogging, and fell out of step near 600 rpm until the one-and-a-half-period control delay was
compensated.

**Simulation against the scope (October).** Three LTspice decks in [`Testing/Simulation/`](Testing/Simulation/), each
checked against a capture. Slides: [`FOC_Motor_Controller_Sim_and_Bench_Results.pdf`](Documentation/FOC_Motor_Controller_Sim_and_Bench_Results.pdf).

| Deck | Question | Result |
|---|---|---|
| Hot-plug | Does plugging into a live 30 V supply overshoot the bus? | 30.15 V peak, no overshoot. The simulation's 36.3 V assumed an ideal source |
| Half-bridge switching | How fast are the edges? | 8.8 ns rise at 12 V against 7.0 ns simulated, mostly the 70 MHz probe |
| Current sense | Has the amplifier settled when the ADC samples? | 112 mV pulse against 120 mV simulated |

One gap mattered later: the switching deck was only compared with the phase *sourcing* current. The damaging edge is the
other polarity (test 3).

## Test cases (22 November 2026)

### 1. Can the board's own readings be trusted?
**Method:** bus reading against the DMM; a battery DMM floating across the phase A shunt during 3 A and 5 A holds; current
offsets calibrated eight times each at 12, 18, 24 and 30 V; rails on the scope at idle, armed and spinning.
**Result:** bus reads 0.36 % low. The shunt reads −4.52 mV at 3 A and −7.57 mV at 5 A across 3 mΩ: the current scale is
right within 1–2 %. Offsets move less than 7 mA between 12 and 30 V. +3V3 sits near the probe floor; +5 V carries about
100 mV of ripple at 120–160 kHz from its own converter at light load, the same with the bridge off.

<p align="center"><img src="Documentation/images/scope/scope_16_rails_spinning.png" width="100%" alt="Labelled scope capture: +3V3 and +5V rails while the motor spins at 2000 rpm"></p>

### 2. The switch node, phase sourcing current
**Method:** rotor parked with 1 A and 3 A flowing out of phase A; both edges captured at the phase pad.
**Result:** a hard rising edge of 7.9 ns with 0.9 V overshoot, a soft falling edge of 38 ns (load current charging about
5 nF of node capacitance), dead time 189–213 ns at the node. It looked healthy. That was half the picture.

<p align="center"><img src="Documentation/images/scope/scope_01_sourcing_edge.png" width="100%" alt="Labelled scope capture: phase A high-side turn-on at 3 A, 7.9 ns edge, 0.9 V overshoot, 203 ns dead time"></p>

### 3. Reversing the current: −10 V on a −7 V pin
**Method:** hold vector rotated by 180° electrical so phase A sinks 3 A. The low-side FET now makes the hard edge. Captured
at three gate-drive settings (IDRIVE 15, 11, 7), then across the shunt.
**Result:** at the DRV8323's power-on gate current the node rings to **−10 V** (absolute maximum −7 V) and the shunt pins
see **−4.6 V** (rating ±3 V). Every earlier run had done this whenever a phase sank current. The firmware now powers up at
190 / 380 mA and refuses anything above 440 / 880 mA.

| Gate current (source / sink) | Edge time | Switch-node minimum | Across the shunt |
|---|---|---|---|
| 1000 / 2000 mA (DRV8323 default) | 7.1 ns | **−10.0 V** | **−4.6 V** |
| 440 / 880 mA | 8.9 ns | −2.7 V | −2.4 V |
| 190 / 380 mA (now the default) | 18.4 ns | −0.8 V | not measured |

| Default, 1000 / 2000 mA | 440 / 880 mA |
|---|---|
| ![Labelled scope capture: low-side turn-on at the default gate drive, -10 V](Documentation/images/scope/scope_02_lowside_default.png) | ![Labelled scope capture: low-side turn-on at 440/880 mA, -2.7 V](Documentation/images/scope/scope_10_lowside_medium.png) |
| **190 / 380 mA** | **Across the shunt, default gate drive** |
| ![Labelled scope capture: low-side turn-on at 190/380 mA, -0.76 V](Documentation/images/scope/scope_03_lowside_slow.png) | ![Labelled scope capture: -4.6 V across the phase A shunt](Documentation/images/scope/scope_04_shunt_pins.png) |

The cost of the slow setting is about 10 ns of edge time, about 0.5 µJ more per hard edge at 3 A and 30 V (≈ 10 mW per
phase at 25 kHz). Switching loss scales with current and voltage, so it is several times that at 10 A and 50 V.

### 4. Does it get worse with voltage, current or phase?
**Method:** the same low-side edge at 12 and 24 V, on phases B and C, at 3–10 A, and with repeated probe placements
(five per phase).
**Result:**
- **Bus voltage does not matter:** −2.70 V at 12 V, −2.76 V at 24 V, −2.66 V at 30 V (440 / 880 mA). Good news for the
  50 V bus, still unproven above 30 V.
- **Current barely matters:** about −0.1 V per amp at 440 / 880 mA, −0.06 V per amp at 190 / 380 mA.
- **Phase C rings about twice as hard as A and B**, in five of five placements. A larger commutation loop is the likely cause; the loop inductance has not been measured or extracted.
- At 190 / 380 mA, phase C readings depend on probe placement by up to 2.5 V. The 10 A capture below (−1.1 V) is the best
  placement; with the worst added, the 10 A worst case is about −3.6 V against −7 V.

| 12 V bus, phase A | Phase B |
|---|---|
| ![Labelled scope capture: low-side turn-on on a 12 V bus, -2.70 V](Documentation/images/scope/scope_13_lowside_12V.png) | ![Labelled scope capture: phase B low-side turn-on, -3.1 V](Documentation/images/scope/scope_11_phaseB_sink.png) |
| **Phase C, same setting** | **Phase C at 10 A, 190 / 380 mA** |
| ![Labelled scope capture: phase C low-side turn-on, -4.5 V](Documentation/images/scope/scope_12_phaseC_sink.png) | ![Labelled scope capture: phase C low-side turn-on at 10 A, -1.1 V](Documentation/images/scope/scope_05_phaseC_10A.png) |

The four trends from about 20 captures in one view (Python, from the saved waveforms):

![Switch-node minimum against gate drive, bus voltage, current and phase](Testing/Bench/plots/undershoot_summary.png)

### 5. What the gate driver's own pin sees
**Method:** probe on TP38, the SHA sense trace 9.6 mm from the DRV8323, phase A sinking 3 A, at 12 V and then 30 V.
**Result:** at 12 V the trace and the phase pad agree (−2.62 / −2.70 V). At 30 V the trace reads **−4.18 V**, 1.5 V more
than the pad. Part of that may be the longer probe ground (4.8 mm); it cannot be separated by hand. The trace does not
filter the spike on its way to the driver.

<p align="center"><img src="Documentation/images/scope/scope_14_sense_trace.png" width="100%" alt="Labelled scope capture: SHA sense trace at TP38, -4.18 V at 30 V"></p>

### 6. Why phase C's current reads wrong at high duty
**Method:** fixed open-loop current while the common duty was raised, shrinking the low-side windows from 20 µs to under
1 µs; the three readings compared, and phase C's switch node captured.
**Result:** A and B read correctly down to about a 1.2 µs window. Phase C fails at about 3 µs and reads −0.39 A for a true
−0.8 A at 95 % duty. The amplifier is fine; the ADC is not: A and B are each converted first on their ADC, while C is
second in a sequence, 0.87–1.45 µs after the window centre, which is after its window has closed. The firmware now
rebuilds the phase with the shortest window from the other two. Above about 95 % two phases are unreadable.

<p align="center"><img src="Documentation/images/scope/scope_15_phaseC_window.png" width="100%" alt="Labelled scope capture: phase C low-side window of 1.9 us at 95 % duty, with the A/B and C ADC sample times"></p>

### 7. Firmware over-current trip
**Method:** a duty step ramps phase A's current through a 2.5 A limit; two switch nodes show when the outputs go off.
**Result:** outputs off **9.5 µs** after the ADC sample that sees the over-current, four of four. With one sample per
40 µs, the worst case is about 50 µs: fine for overload, far too slow for a short circuit.

<p align="center"><img src="Documentation/images/scope/scope_06_firmware_trip.png" width="100%" alt="Labelled scope capture: firmware over-current trip, outputs off 9.5 microseconds after the ADC sample"></p>

### 8. Gate-driver short-circuit trip
**Method:** DRV8323 VDS threshold at its lowest (0.06 V); phase A's current ramped with the firmware trip as a ceiling at
10, 15, 20 and 22 A, so each pulse was bounded.
**Result:** at 22 A the gate driver tripped first, three of three, at 22–23 A: 0.06 V across 2.7 mΩ of on-resistance. So
the **power-on setting of 0.75 V is a trip at about 280 A**: no usable short-circuit protection. It is now 0.13 V (about
48 A cold, 30 A hot) and cannot be loosened. The current sense saturates near 22 A, so firmware cannot protect above that.

<p align="center"><img src="Documentation/images/scope/scope_07_vds_trip.png" width="100%" alt="Labelled scope capture: gate driver VDS trip at 22 A while phase A current ramps"></p>

### 9. Dead time: who really sets it?
**Method:** no probes. The voltage needed to hold 1–5 A was read from the firmware at MCU dead times of 200 and 100 ns and
DRV8323 dead times of 100 and 50 ns. The bridge's voltage error is a direct measure of the effective dead time.
**Result:** halving the MCU's dead time changes nothing (within 3 mV). The driver's 100 → 50 ns removes 43 mV, what 50 ns
is worth at 30 V. The driver waits for the outgoing gate to fall and then adds its own delay, which at the slow gate drive
already exceeds 200 ns. No shoot-through at any setting.

| MCU dead time | DRV8323 dead time | Voltage error at 5 A |
|---|---|---|
| 200 ns | 100 ns | 229 mV |
| 100 ns | 100 ns | 229 mV |
| 200 ns | 50 ns | 186 mV |

![Bridge voltage error against hold current, from the firmware's logged duties](Testing/Bench/plots/dead_time_voltage_error.png)

### 10. Braking into the bus
**Method:** speed loop braking with up to 3 A, speed command dropped abruptly to 300 rpm from 1000, 2000 and 2500 rpm,
from a 12 V bus. A clamp withdraws braking above 90 % of the over-voltage limit (set to 30 V). Logged over UART.
**Result:** up to about 1 A of braking nothing happens. At 3 A one stop from 1000 rpm raised the bus from 12 to 23 V. From
2000 and 2500 rpm the bus reached the clamp and held within 0.1 V of it, four of four. The rotor held at most about 2.7 J;
the bus capacitors take about 0.13 J between 12 and 30 V. A robot joint stores far more: Rev 2 needs a braking resistor or
an active clamp.

| Peak bus per stop | Speed and bus against time |
|---|---|
| ![Peak bus voltage under braking](Testing/Bench/plots/braking_peak_bus.png) | ![Speed and bus voltage during braking](Testing/Bench/plots/braking_vs_time.png) |

### 11. Heat
**Method:** 3 A and then 5 A held in phase A for ten minutes each; thermocouple taped to the phase A low-side FET case;
board sensor from telemetry; supply power logged.
**Result:** FET case **+7.5 °C at 3 A, +10.2 °C at 5 A** in still air. The board sensor reads 1.5–2 °C above the FET
case. A fit of a + b·I² gives about +23 °C at 10 A: an extrapolation, the 10 A soak has not been run.

![FET case and board sensor temperature during the 3 A and 5 A holds](Testing/Bench/plots/thermal_3A_5A.png)

### 12. Losing power, losing the link, starting again
**Method:** supply ramped 30 → 4 → 30 V in 1 V steps with the board idle; heartbeat stopped while switching; 50 sensorless
starts.
**Result:**

| Event | Behaviour |
|---|---|
| Supply ramped 30 → 4 → 30 V | Runs down to 5 V, off at 4 V, clean restart between 5 and 6 V |
| Heartbeat stopped while switching | Outputs off at 501 ms for a 500 ms setting, 5 of 5 |
| STOP / DISARM command | Acted on in 11–44 ms, mostly USB-serial delay |
| 50 sensorless starts | 50 reached closed loop, 2.45 s each ± 40 ms |

The board draws more current as the bus falls (27 mA at 12 V, 64 mA at 5 V), so a weak supply can stall on the way up.

![Supply current against bus voltage during the brown-out sweep, from the supply's readback](Testing/Bench/plots/brownout_psu_current.png)

### 13. Bus ripple while spinning
**Method:** sensorless closed loop at 1000–3000 rpm, unloaded; bus at the input terminals, AC-coupled.
**Result:** 58–79 mV p-p between edges, with edge spikes up to 281 mV. This is only 6–21 W, so it is not a test of the
bulk capacitors' ripple rating.

<p align="center"><img src="Documentation/images/scope/scope_09_bus_ripple.png" width="100%" alt="Labelled scope capture: DC bus ripple at 3000 rpm, 79 mV peak to peak between edges"></p>

### 14. Motor constants
**Method:** outputs off and the rotor coasting for the back-EMF; four-wire resistance with the motor unplugged.
**Result:** flux linkage **1.396 mWb** (KV ≈ 282 rpm/V, Kt ≈ 0.029 N·m/A), within 0.5 % of the firmware's value; the
datasheet KV is 320. Resistance **17.97 mΩ per phase**, consistent with the datasheet's 39 mΩ line to line. The 98 mΩ
identified in September was the bridge's dead-time voltage error read as resistance at 1 A, plus the supply leads
(110–145 mΩ) in a DC check.

| Back-EMF while coasting | Apparent resistance against hold current |
|---|---|
| ![Labelled scope capture: phase A and B back-EMF while coasting](Documentation/images/scope/scope_08_back_emf.png) | ![Apparent winding resistance against hold current](Testing/Bench/plots/apparent_resistance.png) |

### 15. Running without an encoder
There is no encoder magnet mount yet, so sensorless modes were added for this session: a speed loop that starts open-loop
and hands over to a flux observer, and a position mode that parks the rotor with a current vector (the electronic load for
most tests above). Closed-loop speed reached 3000 rpm unloaded. A standstill saliency scan finds the rotor angle with no
torque current, but cannot track it under load on this ~9 µH motor: the bridge's voltage error is larger than the signal.

## Findings

| ID | Status | Finding | Test |
|---|---|---|---|
| F1 | fixed in firmware | DRV8323 default gate current puts −10 V on SHx (−7 V rating) and −4.6 V on the shunt pins (±3 V) | 3 |
| F2 | fixed in firmware | DRV8323 default VDS threshold (0.75 V) is a ~280 A trip | 8 |
| F3 | worked around | Phase C is sampled after its low-side window closes at high duty | 6 |
| F4 | open, Rev 2 | Phase C's half-bridge rings about twice as hard as A and B | 4 |
| F5 | open, Rev 2 | The SHA sense trace shows 1.5 V more undershoot than the pad at 30 V | 5 |
| F6 | limited in firmware | Nowhere for braking energy to go: 3 A from 1000 rpm lifts the bus 12 → 23 V | 10 |
| F7 | confirmed | The DRV8323 sets the real dead time; the MCU value does not matter | 9 |
| F8 | open, Rev 2 | SMCJ51CA clamps at up to 82 V, above the absolute maximum of the DRV8323 (65 V) and the LMR36520 (70 V) | design review |
| F9 | open, Rev 2 | No hardware E-stop; the input follows the gate driver's enable | design review |
| F10 | explained | September's 98 mΩ winding resistance was dead-time error plus supply leads | 14 |
| F11 | measured | +5 V carries ~100 mV of light-load ripple from its own converter | 1 |
| F12 | not a fault | Firmware over-current trip takes up to ~50 µs: overload only, not short circuit | 7 |

## Protection as configured after the session

| Layer | Threshold | Response | Covers |
|---|---|---|---|
| Firmware over-current | Per mode (12 A for position holds); cannot exceed 22 A | 9.5 µs after the sample, ≤ ~50 µs worst case | Overload |
| DRV8323 VDS monitor | 0.13 V ≈ 48 A cold, ≈ 30 A hot | Datasheet: 4 µs deglitch plus turn-off (not measured) | Short circuit |
| Firmware bus limits | Over / under-voltage, 36 V / 22 V saved for the 30 V bench | Every control period | Supply faults, braking |
| Heartbeat watchdog | 500 ms | 501 ms measured | Lost control link |
| SMCJ51CA TVS | Breakdown ≥ 56.7 V, clamps at up to 82.4 V | Nanoseconds | Transients, **but clamps above the absolute maximum of the DRV8323 (65 V) and the LMR36520 (70 V)** |
| E-stop | None on Rev 1 | — | The supply switch was the E-stop |

## Decisions from the session

**Firmware limits** (chosen and implemented by Claude during the session, reviewed by me, verified on the board):

| Change | Why |
|---|---|
| Gate current 190 / 380 mA at power-up, capped at 440 / 880 mA | F1 |
| VDS short-circuit threshold 0.13 V, cannot be loosened | F2 |
| DRV8323 dead time 50 ns; MCU stays at 200 ns | F7 |
| Phase with the shortest low-side window rebuilt from the other two | F3 |
| Braking withdrawn above 90 % of the over-voltage limit | F6 |
| Over-current check moved ahead of the encoder read | Shorter trip latency |
| Refuses to arm on stale measurements | September bring-up |

## Rev 2

| Priority | Change | Why |
|---|---|---|
| High | Bus protection that clamps below 65 V (TVS with a lower clamp, or an active clamp) | SMCJ51CA clamps at up to 82 V, above the DRV8323 (65 V) and LMR36520 (70 V) absolute maximums |
| High | Braking resistor or active bus clamp sized for the joint's energy | Braking |
| High | Current-sense outputs routed so both ADCs sample together, none second in a sequence | Phase C at high duty |
| High | Hardware E-stop input independent of the gate driver's enable | Rev 1 has none |
| High | Bulk capacitors with a verified ripple rating: 6.5 A RMS worst case at the 10 A RMS design target (calculated, 0.65 × phase current), ≈ 8 A with 20 % margin | Rev 1 has 3 polymer parts rated 2.5 A each at 100 kHz where the sizing called for 5; ripple not measured |
| Medium | Phase C shunt sense pins wired the same way as A and B | SPC/SNC swapped on Rev 1; firmware flips the sign |
| Medium | Review phase C's commutation loop against A and B | Phase C rings harder |
| Medium | Low-inductance shunt layout, Kelvin sensing, input filter | −4.6 V on the shunt pins |
| Medium | Gate resistors (or footprints) so edge rate does not depend on a register that powers up at its fastest | −10 V at the default |
| Medium | MCU with more headroom, or a leaner control loop | Flash 95.5 % and RAM 96.7 % full; control interrupt peaks near 38 of its 40 µs |
| Medium | Thermal vias under the low-side FETs; temperature sensor next to the bridge | Neither on Rev 1; 10 A thermal not yet measured |
| Medium | Test points with a ground pad beside each: switch nodes, shunts, driver pins | Hand-held probe readings varied by up to 2.5 V |
| Low | Separate analog 3.3 V rail | Analog shares the digital rail |
| Low | CAN node-ID strapping | Six boards on one bus need distinct addresses |
| Low | Move FDCAN_RX off PB8 (BOOT0) | Option bytes must currently disable pin boot |
| Low | Pull-up on DRV_CS; stronger pull-up on the DRV8323 SPI data line | SPI had to be slowed to 332 kHz at bring-up |
| Low | Non-blocking encoder read | Takes 3.5 µs of each 40 µs period |
| Low | Quieter +5 V rail if anything sensitive is added to it | Rails |

## Limits of these numbers

- Not tested: above 30 V and 10 A DC (the 50 V bus and 10 A RMS are extrapolation), FET temperature at 10 A, the gate
  driver's reaction time on a short-circuit trip, efficiency under shaft load, bulk-capacitor ripple at full power, the
  high-side gate waveform, EMC, CAN-FD, anything using the encoder.
- A 70 MHz scope and hand-held probes under-read 7–9 ns edges: real peaks are higher than stated.
- Switch-node voltages are measured against the shunt's ground end, not the gate driver's ground pin.
- Braking energies rest on an estimated rotor inertia, and the supply's output capacitor was in parallel with the bus.

## Raw data

Every run, including failed and repeated ones, is in [`Testing/Bench/char/`](Testing/Bench/char/): waveforms (`.npz`),
the scope's own screenshots and per-test JSON / CSV, one folder per test and timestamp. What each folder holds:
[`Testing/Bench/README.md`](Testing/Bench/README.md). Python plots: [`Testing/Bench/plots/`](Testing/Bench/plots/).

## Bench GUI: FOCLINK

FOCLINK is the bench console: a PySide6 app that talks to the firmware over UART. It holds no safety logic; it only
requests, and the firmware decides what is allowed. Like the firmware, it was developed by Claude and is in a private
repository.

<p align="center">
  <img src="Documentation/images/gui/gui_boot.gif" width="100%" alt="FOCLINK start-up: title card, boot log, then the dashboard">
</p>

<table>
  <tr>
    <td><img src="Documentation/images/gui/gui_dashboard_running.png" alt="Dashboard while the motor spins: RUNNING banner, live phase currents, speed and bus trends"></td>
    <td><img src="Documentation/images/gui/gui_spin_control_running.png" alt="Spin control while the motor spins at 300 rpm: bench sync, limits, throttle and live run data"></td>
  </tr>
  <tr>
    <td align="center"><b>Dashboard</b>: armed and switching, phase currents and speed live</td>
    <td align="center"><b>Spin control</b>: limits set first, then the throttle; 300 rpm at 2 A</td>
  </tr>
  <tr>
    <td><img src="Documentation/images/gui/gui_motor_bringup.png" alt="Motor bring-up: preflight sync, bench settings and the run sequence with CSA calibration passed"></td>
    <td><img src="Documentation/images/gui/gui_terminal_running.png" alt="Terminal: the command log of setting limits, arming, calibrating and spinning, with the parameter table"></td>
  </tr>
  <tr>
    <td align="center"><b>Motor bring-up</b>: preflight sync, bench settings, one click per step</td>
    <td align="center"><b>Terminal</b>: every command and acknowledgement, parameter table</td>
  </tr>
</table>

These captures come from FOCLINK's built-in board simulator (`--sim foclink-spin`), spinning a simulated motor open-loop
at 300 rpm and 2 A with the protection limits saved on the real board. They show the GUI, not bench data.
