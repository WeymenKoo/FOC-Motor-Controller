# FoC Motor Controller Rev 1: bench session, 22 November 2026

One day of power-stage characterization on a 30 V / 5 A bench supply (Korad KA3005P), with a 70 MHz scope and
hand-held ×10 probes (Rigol DHO804), a DMM and a thermocouple. No encoder magnet mount and no dynamometer: the
T-Motor MN601-S was used as an inductive load, either parked by a DC current vector or spinning unloaded without the
encoder. The aim was to find what the firmware must respect, and what Rev 2 has to change.

Phase current is not supply current. A parked rotor needs only the winding's I·R drop, so a 10 A DC hold in one phase
draws well under 1 A from the 30 V supply, while the bridge still hard-switches 30 V at 10 A every PWM period. All
"10 A" results below are 10 A DC in one phase: the peak of the design point, not 10 A RMS.

<table>
  <tr>
    <td width="57%"><img src="Documentation/images/photo_bench_setup.jpg" alt="Bench setup: Rev 1 board and MN601-S motor, Rigol DHO804 scope, Korad KA3005P supply at 30 V, DMM reading a thermocouple"></td>
    <td width="43%"><img src="Documentation/images/photo_bench_scope.jpg" alt="Rev 1 board with the MN601-S motor in front of the DHO804 scope"></td>
  </tr>
</table>

**Result in one paragraph.** At 30 V and up to 10 A the board switches cleanly, measures its own current to within
1–2 % and protects itself, **but only after three of the gate driver's power-on settings were changed**. At its defaults
the DRV8323 puts −10 V on a pin rated −7 V and its short-circuit trip sits at about 280 A. The board cannot absorb
braking energy, cannot read all three phase currents above about 95 % duty, and has no hardware E-stop. Nothing above
30 V, above 10 A, under shaft load, with the encoder or over CAN-FD has been tested yet.

## Switching: the edge that broke the rating

With current flowing *out* of a phase, the high-side FET makes the hard edge, and it looked clean:

<p align="center"><img src="Documentation/images/scope/scope_01_sourcing_edge.png" width="100%" alt="Annotated scope capture: phase A high-side turn-on at 3 A, 7.9 ns edge, 0.9 V overshoot, 203 ns dead time"></p>

Reversing the current moves the hard edge to the low-side FET. At the gate driver's default gate current, the switch
node rings to −10 V against the DRV8323's −7 V absolute maximum, and the shunt pins see −4.6 V against ±3 V. Every
earlier run had done this whenever a phase sank current.

<table>
  <tr>
    <td><img src="Documentation/images/scope/scope_02_lowside_default.png" alt="Annotated scope capture: low-side turn-on at the default gate drive, minimum -10 V against the -7 V rating"></td>
    <td><img src="Documentation/images/scope/scope_03_lowside_slow.png" alt="Annotated scope capture: same edge at 190/380 mA gate drive, minimum -0.76 V"></td>
  </tr>
</table>

<p align="center"><img src="Documentation/images/scope/scope_04_shunt_pins.png" width="100%" alt="Annotated scope capture: -4.6 V across the phase A shunt during the low-side turn-on, against the -3 V rating"></p>

| Gate current (source / sink) | Edge time | Switch-node minimum | Across the shunt |
|---|---|---|---|
| 1000 / 2000 mA (DRV8323 default) | 7.1 ns | **−10.0 V** | **−4.6 V** |
| 440 / 880 mA | 8.9 ns | −2.7 V | −2.4 V |
| 190 / 380 mA (now the default) | 18.4 ns | −0.8 V | — |

Repeated on all three phases, at 12, 24 and 30 V, and up to 10 A:

- **Bus voltage does not matter:** −2.7 V at 12, 24 and 30 V (measured at 440 / 880 mA). The ringing is set by the edge
  and the layout, which is good news for the 50 V bus (still unproven above 30 V).
- **Current barely matters:** about −0.1 V per amp at 440 / 880 mA, about −0.06 V per amp at 190 / 380 mA.
- **Phase C is worse than A and B**, in five of five probe placements at 440 / 880 mA: its commutation loop is larger.
  At 190 / 380 mA, phase C readings depend on where the probe sits by up to 2.5 V. The capture below (−1.1 V at 10 A)
  is the best placement; with the worst placement added, the 10 A worst case is about −3.6 V against the −7 V rating.
- The cost of the slow setting is about 10 ns of edge time, or about 0.5 µJ more per hard edge at 3 A and 30 V
  (≈ 10 mW per phase at 25 kHz). Switching loss scales with current and voltage, so it is several times that at 10 A and 50 V.

<p align="center"><img src="Documentation/images/scope/scope_05_phaseC_10A.png" width="100%" alt="Annotated scope capture: phase C low-side turn-on at 10 A, minimum -1.1 V"></p>

## Protection

**Firmware over-current trip.** The outputs go off 9.5 µs after the ADC sample that sees the over-current, the same in
four of four trips. With one sample per 40 µs period, the worst case is about 50 µs: fine for overload, far too slow
for a short circuit.

<p align="center"><img src="Documentation/images/scope/scope_06_firmware_trip.png" width="100%" alt="Annotated scope capture: firmware over-current trip, outputs off 9.5 microseconds after the ADC sample"></p>

**Gate-driver short-circuit trip.** With the DRV8323 VDS threshold at its lowest (0.06 V), phase A's current was ramped
in steps, using the firmware trip as a ceiling at 10, 15, 20 and 22 A. At 22 A the gate driver tripped first, three
times out of three. 0.06 V across 2.7 mΩ (the FET on-resistance) is 22 A, so the **power-on setting of 0.75 V means a
trip at about 280 A**: no usable short-circuit protection. It is now set to 0.13 V (about 48 A cold, 30 A hot, as the
FET's on-resistance rises). Firmware trip thresholds cannot be set above 22 A, where the current sense saturates, and a
hard short can rise past that within one 40 µs sample interval; that is why the gate driver is the short-circuit protection.

<p align="center"><img src="Documentation/images/scope/scope_07_vds_trip.png" width="100%" alt="Annotated scope capture: gate driver VDS trip at 22 A while phase A current ramps"></p>

**Protection layers as configured after the session**

| Layer | Threshold | Response | Covers |
|---|---|---|---|
| Firmware over-current | Per mode (12 A for position holds); cannot exceed 22 A | 9.5 µs after the sample, ≤ ~50 µs worst case | Overload |
| DRV8323 VDS monitor | 0.13 V ≈ 48 A cold, ≈ 30 A hot | Datasheet: 4 µs deglitch plus turn-off (not measured) | Short circuit |
| Firmware bus limits | Over / under-voltage, 36 V / 22 V saved for the 30 V bench | Every control period | Supply faults, braking |
| Heartbeat watchdog | 500 ms | 501 ms measured | Lost control link |
| SMCJ51CA TVS | Breakdown ≥ 56.7 V, clamps at up to 82.4 V | Nanoseconds | Transients, **but clamps above the 65 V absolute maximum of the DRV8323 and LMR36520** |
| E-stop | None on Rev 1: the input follows the gate driver's enable | — | The supply switch was the E-stop |

**Losing power, losing the link.**

| Event | Behaviour |
|---|---|
| Supply ramped 30 → 4 → 30 V | Runs down to 5 V, off at 4 V, clean restart between 5 and 6 V. Draws more as the bus falls (27 mA at 12 V, 64 mA at 5 V) |
| Heartbeat stopped while switching | Outputs off at 501 ms for a 500 ms setting, 5 of 5 |
| STOP / DISARM command | Acted on in 11–44 ms, mostly USB-serial delay |
| 50 sensorless starts | 50 reached closed loop, 2.45 s each ± 40 ms |

## Current sensing

| Check | Result |
|---|---|
| Scale (battery DMM floating across one shunt, 3 A and 5 A holds) | Correct within 1–2 % |
| Offsets, 12 to 30 V | Move less than 7 mA |
| Noise | 20–27 mA rms per sample, switching or not |
| Bus voltage reading | 0.36 % low at 30 V |

**High duty.** Low-side shunts carry the phase current only while the low-side FET is on. Phases A and B read correctly
down to a 1.2 µs window; phase C fails at about 3 µs (half the true current at 95 % duty). The cause is in the
schematic: A and B are each converted first on their ADC, while C is second in a sequence, 0.9–1.5 µs later, after its
window has closed. The firmware now rebuilds the phase with the shortest window from the other two. Above about 95 %
duty two phases are unreadable.

## Dead time

Measured without probes, from the voltage needed to hold 1–5 A (the bridge's voltage error is a direct measure of the
effective dead time).

| MCU dead time | DRV8323 dead time | Voltage error at 5 A |
|---|---|---|
| 200 ns | 100 ns | 229 mV |
| 100 ns | 100 ns | 229 mV |
| 200 ns | 50 ns | 186 mV |

Halving the MCU's dead time changes nothing: the gate driver waits for the outgoing gate to fall and then adds its own,
and at the slow gate drive that already exceeds 200 ns. MCU stays at 200 ns; the driver is set to 50 ns. No
shoot-through at any setting (switching power at zero current unchanged, no faults).

## Braking

A braking motor is a generator, and the bench supply cannot sink current. Speed was dropped abruptly to 300 rpm with up
to 3 A of braking, from a 12 V bus.

| Stop | Peak bus |
|---|---|
| Up to 1 A of braking | No rise: the board's own consumption takes it |
| 3 A, from 1000 rpm | 12 → 23 V |
| 3 A, from 2000 and 2500 rpm, with a clamp at 0.9 × the 30 V limit | Held within 0.1 V of the clamp, 4 of 4 |

That was a bare rotor holding at most about 2.7 J; the bus capacitors take about 0.13 J between 12 and 30 V. The rest
went into winding and FET losses while braking, and into friction once the clamp withdrew braking and the rotor coasted.
A robot joint under load stores far more. Firmware now withdraws braking above 90 % of the over-voltage limit, and Rev 2 needs a braking
resistor or an active clamp.

## Heat, rails, bus

| Check | Result |
|---|---|
| Low-side FET case, 10 min hold, still air | +7.5 °C at 3 A, +10.2 °C at 5 A (10 A hold not yet run) |
| Board temperature sensor | Reads 1.5–2 °C above the low-side FET case in these holds |
| Holding 10 A DC in one phase | 5.8 W from the supply, of which ≈ 2.7 W is copper loss in the motor windings |
| +3.3 V rail | At the scope's noise floor |
| +5 V rail | About 100 mV ripple at 120–160 kHz: the buck's light-load pulse-skipping mode |
| Bus ripple, spinning 1000–3000 rpm | 58–79 mV p-p between edges, at only 6–21 W: not a test of the bulk capacitors' ripple rating |

<p align="center"><img src="Documentation/images/scope/scope_09_bus_ripple.png" width="100%" alt="Annotated scope capture: DC bus ripple at 3000 rpm, 79 mV peak to peak between edges"></p>

## Motor constants

- **Flux linkage:** with the outputs off and the rotor coasting, the back-EMF gives a phase flux linkage of 1.396 mWb
  (KV ≈ 282 rpm/V, Kt ≈ 0.029 N·m/A), within 0.5 % of the value in the firmware. The datasheet KV is 320.
- **Resistance:** four-wire with the motor unplugged, 17.97 mΩ per phase, consistent with the datasheet's 39 mΩ line to
  line. The 98 mΩ the firmware identified in September was the bridge's dead-time voltage error (150–190 mV) read as
  resistance at 1 A. A DC check that seemed to confirm it included the bench supply's leads (110–145 mΩ). The firmware
  still stores 98 mΩ; it has no measurable effect on the observer at 1000 rpm.

<p align="center"><img src="Documentation/images/scope/scope_08_back_emf.png" width="100%" alt="Annotated scope capture: phase A and B back-EMF while coasting, 3.04 V line-line peak"></p>

## Running without an encoder

There is no encoder magnet mount yet, so sensorless modes were added to the firmware for this session: a speed loop that
starts open-loop and hands over to a flux observer, and a position mode that parks the rotor with a current vector
(used as the electronic load for most of the tests above). Closed-loop speed reached 3000 rpm unloaded, drawing 6 W at
1000 rpm and 21 W at 3000 rpm. A standstill saliency scan finds the rotor angle with no torque current, but cannot
track it under load on this ~9 µH motor: the bridge's voltage error is larger than the signal.

## Decisions from the session

**Firmware limits** (chosen and implemented by Claude during the session, reviewed by me, verified on the board):

| Change | Why |
|---|---|
| Gate current 190 / 380 mA at power-up, capped at 440 / 880 mA | −10 V on a −7 V pin at the default |
| VDS short-circuit threshold 0.13 V, cannot be loosened | Default 0.75 V is a ~280 A trip |
| DRV8323 dead time 50 ns; MCU stays at 200 ns | The driver sets the real dead time |
| Phase with the shortest low-side window rebuilt from the other two | Phase C is sampled after its window closes |
| Braking withdrawn above 90 % of the over-voltage limit | Nowhere for braking energy to go |
| Over-current check moved ahead of the encoder read | Shorter trip latency |

## Rev 2

| Priority | Change | Why |
|---|---|---|
| High | Bus protection that clamps below 65 V (TVS with a lower clamp, or an active clamp) | SMCJ51CA clamps at up to 82 V, above the DRV8323 and LMR36520 ratings |
| High | Braking resistor or active bus clamp sized for the joint's energy | Braking |
| High | Current-sense outputs routed so both ADCs sample together, none second in a sequence | Phase C at high duty |
| High | Hardware E-stop input independent of the gate driver's enable | Rev 1 has none |
| High | Bulk capacitors with a verified ripple rating (≈ 8 A RMS at 10 A per phase), or polymer parts | Rev 1 electrolytics not checked against it |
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

Raw waveforms (`.npz`), scope screenshots and per-test results for every run, including failed and repeated ones,
are in [`Testing/Bench/char/`](Testing/Bench/char/), one folder per test and timestamp.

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
