# Architecture Simplification

**Status:** Accepted  
**Supersedes / Updates:** [power-distribution.md](power-distribution.md), [inter-controller-comms.md](inter-controller-comms.md), [safety-interlocks.md](safety-interlocks.md), [fault-recovery-lock.md](fault-recovery-lock.md), [manual-fallback.md](manual-fallback.md)

## Decision

Simplify the electrical, safety, and software architecture across six areas prior to detailed schematic design and VFD procurement:

1. **Single 24 VDC Power Supply (`Mean Well NDR-240-24`):**
   - Replace the dual-PSU scheme (`EDR-120-24` + `NDR-240-24`) with a **single `Mean Well NDR-240-24`** (240 W; 180 W usable @ 60 °C) on 120 VAC Circuit #1, split at a fused distribution terminal block into:
     - **Unswitched 24 VDC:** 5 V / 3 A buck (Teensy 4.1 & 5 V sensors), field sensors, power monitors, RCM, and Safety Relay supply power.
     - **Switched (Safety-Gated) 24 VDC:** Routed through the Safety Relay NO contacts to the Main 480 VAC Contactor coil (fitted with a flyback diode/RC snubber), VFD Dual-Channel `STO1/STO2`, and DC-bus bleed relay coil (if required after VFD selection).
   - Keep the existing `EDR-120-24` as a bench/spare power supply.

2. **Keep Main 480 VAC Contactor Closed on Normal `Stop` / Pause:**
   - Normal `Stop`, pauses, soft limits, and Unit Mode switches ramp motors to 0 RPM and disable Run via Modbus while **leaving the Main 480 VAC Contactor closed**.
   - Opening the Main 480 VAC Contactor and discharging VFD DC-bus capacitors (`CAP_DISCHARGING`) occur **only** on E-stop, RCM trip, Critical Abort, Controlled Shutdown, or power loss.
   - Confirm the 480 VAC energized stacklight is wired directly downstream of the LOTO Main Disconnect (upstream of the main contactor), independent of firmware state.

3. **Add Teensy Watchdog / Interlock Relay into Hardware Safety Loop:**
   - Wire a Teensy-controlled **Watchdog/Interlock Relay (NO contact)** in series with the physical latching NC E-stop and RCM NC ground-fault contact feeding the Safety Relay input loop.
   - Wire the Main 480 VAC Contactor's mechanically linked NC auxiliary contact into the Safety Relay **EDM (External Device Monitoring)** input to detect welded contacts.

4. **Remove Redundant Discrete 24 V VFD Control Wires:**
   - Drop discrete 24 V opto-I/O `RUN_ENABLE`, `FAULT_RESET`, and `VFD_READY/FAULT` wires between the Teensy 4.1 and the VFDs.
   - Rely on **Isolated RS-485 Modbus RTU** (10 Hz, backed by each VFD's 1 s internal comm-loss auto-stop watchdog) for Run/Stop, speed/direction, fault reset, and fault/current telemetry, and **Switched 24 VDC Dual-Channel STO + Main 480 VAC Contactor** for hardwired safety.

5. **Defer External HV Bleed Hardware Until VFD Selection:**
   - Because Digging and Thrust VFDs are not yet procured, verify on selected VFD datasheets whether `+DC`/`-DC` bus terminals are exposed and check native internal bleed times before purchasing 1000 VDC bleed relays.
   - Ensure any external bleed circuit addresses the welded-contactor failure mode (Safety Relay EDM + HV-DC-rated interlock/fuse strategy rather than relying on a standard 600 VAC aux contact or unguarded NC bleed coil).

6. **Simplify Software State Machine & PackML Presentation:**
   - Retain full ISA-TR88.00.02 Minimal PackML (including acting states) in firmware and [Theory of Operations](../theory-of-operations.md), while foregrounding the 5 stable states (`POWER_OFF`, `ABORTED`, `STOPPED`, `IDLE`, `EXECUTE`) and grouping acting states into a compact transition table.
   - Collapse the Raspberry Pi 5 Software subsystem from 6 states to **4 link/lifecycle states** (`SW_OFFLINE`, `SW_DISCONNECTED`, `SW_CONNECTED`, `SW_SHUTTING_DOWN`), letting the GUI enable/disable buttons directly from the Teensy's reported PackML state.
   - Supersede stale details in earlier decision records (no onboard batteries/UPS, no spring-applied holding brakes on STO, and no hydraulic thrust/pressure sensors).

## Why

- **Single 24 V PSU:** Realistic continuous 24 V load across both branches is ~50–65 W (~3× thermal margin on one `NDR-240-24` at 60 °C). Dropping the second PSU reduces DIN-rail space, 120 VAC wiring, enclosure heat, and eliminates the contradiction of tying two "isolated" 0 V commons together for Teensy ADC rail monitoring.
- **No Contactor Cycling on Normal `Stop`:** Repeatedly cycling 480 VAC line power on every pause stresses VFD internal pre-charge circuits and forces 16–30 s capacitor discharge and VFD reboot delays on Dig Day.
- **Teensy Watchdog Relay:** Closes a missing hardware path so firmware can actually open the 480 VAC contactor and engage STO on >10 s comm loss or critical faults (motor overtemp/overcurrent).
- **Modbus + STO Without Extra Discrete VFD I/O:** Cuts 6–8 opto-isolated channels and wiring points with zero reduction in safety (STO and Main Contactor remain 100% hardwired).
- **Lean Software FSM:** Eliminates a redundant mirror of the Teensy's state machine in the GUI, preventing state-desync bugs.
