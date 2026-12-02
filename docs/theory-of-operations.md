# Theory of Operations

This document defines the **Minimal PackML (ISA-TR88.00.02)** state machine and operating behavior for the SHDT Tunnel Boring Machine (TBM). See [architecture.md](architecture.md) for system architecture, [requirements.md](requirements.md) for NABC rules, [power-distribution.md](decisions/power-distribution.md) for power rails, and [state-machine](diagrams/state-machine.vsdx) for the Visio source diagram.

---

## 1. Control Authority & Global Rules

* **Hardware Safety Layer (Power + Control):** Physical latching E-stop, safety relay, main 480 VAC contactor, LOTO disconnect, and VFD Safe Torque Off (STO). Operates independently of software.
* **Low-Level Controller — Teensy 4.1 (Control):** Authoritative owner of the PackML state machine, Unit Mode, real-time interlocks, >10 s heartbeat watchdog, and VFD commands.
* **High-Level Computer — Raspberry Pi 5 & GUI (Software):** Sends PackML commands/mode requests, displays state/alarms/stale data, logs I/O to an external datastore, and POSTs ≥0.1 Hz telemetry to the TBC server.
* **Power Rail Rule:** **Unswitched 24 VDC** (Teensy, Pi, sensors, telemetry) stays **ON** in every state except `POWER_OFF`. **480 VAC** and **Switched 24 VDC / STO** are physically cut whenever the machine is not armed.

---

## 2. State Machine (PackML) & Unit Modes

Refer to [state-machine](diagrams/state-machine.vsdx)

### Canonical States (Firmware & Software Sync)
All controllers must use these exact state names (string tokens recommended for JSON/telemetry; standard ISA-TR88.00.02 `PackML ID` numbers are listed for reference). Rows are ordered by operational flow, and optional `SUSPEND`, `HOLD`, and `COMPLETE` loops are omitted so any pause or bore completion safely disarms to `STOPPED`. (`SC` = internal State Complete.)

| PackML ID | State | Type | Hazardous Power (480V / STO) | Behavior | Exits |
| :-: | :--- | :--- | :--- | :--- | :--- |
| `0` | `POWER_OFF` | External | Off (STO active) | All power absent (LOTO / outage). | Power on → `ABORTED` |
| `8` | `ABORTING` | Acting | Cutting (STO engaging) | Hard-stop: open 480V contactor, cut Switched 24V, latch fault. | `SC` → `ABORTED` |
| `9` | `ABORTED` | Wait | Cut (STO active) | Latched E-stop, boot-safe, or critical abort; telemetry live. | `Clear` (Action 1) → `CLEARING` |
| `1` | `CLEARING` | Acting | Cut (STO active) | Verify E-stop released, safety relay reset, 480V & comms OK. | `SC` → `STOPPED`; `Abort` → `ABORTING` |
| `2` | `STOPPED` | Wait | Cut (STO active) | Disarmed safe standby / post-Action-1 lockout; mode changes OK. | `Reset` (Action 2) → `RESETTING`; Shutdown → `POWER_OFF`; `Abort` → `ABORTING` |
| `15` | `RESETTING` | Acting | Arming (STO permit) | Run POST, verify live sensors & interlocks, arm 480V & stacklight. | `SC` → `IDLE`; `Stop` → `STOPPING`; `Abort` → `ABORTING` |
| `4` | `IDLE` | Wait | Energized (0 RPM) | Armed & ready; all interlocks OK; mode changes OK. | `Start` → `STARTING`; `Stop` → `STOPPING`; `Abort` → `ABORTING` |
| `3` | `STARTING` | Acting | Energized | Verify active Unit Mode prerequisites and enable Digging & Thrust VFDs. | `SC` → `EXECUTE`; `Stop` → `STOPPING`; `Abort` → `ABORTING` |
| `6` | `EXECUTE` | Active | Energized (Running) | Active motion per selected Unit Mode (closed-loop Auto or open-loop Manual). | `Stop` → `STOPPING`; `Abort` → `ABORTING` |
| `7` | `STOPPING` | Acting | Decelerating → Cut | Controlled VFD ramp to 0 RPM (instant `SC` if already at 0 RPM), then disable drives & engage inhibit. | `SC` → `STOPPED`; `Abort` → `ABORTING` |

### PackML Unit Modes
Unit Modes define behavior inside `EXECUTE` and **may only be changed in `STOPPED` or `IDLE`** (preventing spontaneous mode switches):

| Mode ID | Unit Mode | Behavior in `EXECUTE` |
| :-: | :--- | :--- |
| `1` | `PRODUCTION` | Automated closed-loop digging (Digging VFD + Thrust Micro-VFD regulated by Teensy). |
| `2` | `MAINTENANCE` | Diagnostics, sensor verification, calibration, and homing (no automated digging). |
| `3` | `MANUAL` | Deliberate open-loop GUI fallback (start/stop, speed, direction) when non-critical feedback fails. |

---

## 3. Operating Sequences

* **Startup & NABC Two-Action Recovery:** Apply 120 VAC & 480 VAC → boots into **`ABORTED`** → **Action 1 (`Clear`):** release physical E-stop, confirm 480 VAC/comms, press hardware safety reset (`CLEARING → STOPPED`) → **Action 2 (`Reset`):** select Unit Mode if needed and click GUI Reset/Init (`RESETTING → IDLE`).
* **Normal Digging & Stop:** In `PRODUCTION` mode from `IDLE`, click `Start` (`STARTING → EXECUTE`). Clicking `Stop` or reaching target bore depth triggers `STOPPING → STOPPED` (disarmed at 0 RPM; "Target Depth Reached" flagged in telemetry).
* **Manual Fallback (`MANUAL` Mode):** Allowed only if non-critical feedback (e.g., Drill RPM, Inclination) fails while **all mandatory safety inputs remain healthy** (motor temp, motor current, E-stop, Pi–Teensy comms, GUI). Requires stopping to `STOPPED`/`IDLE` and deliberately selecting `MANUAL` in the GUI; returning to `PRODUCTION` likewise requires stopping first.
* **Controlled Shutdown:** From `STOPPED`, trigger GUI shutdown (flushes datastore logs and halts Raspberry Pi cleanly), then open the LOTO main disconnect → **`POWER_OFF`**.

---

## 4. Abnormal & Fault Handling

Per-sensor warning/alarm thresholds are maintained in the Safety Interlocks specification (Control). **Abort Recovery Rule:** Whenever the hardwired safety loop opened (physical E-stop, power loss, or a Teensy-opened safety relay), **Action 1 (`Clear`)** requires releasing the E-stop and pressing the physical hardware safety reset; if only a software/interlock trip occurred with the hardwired safety loop intact, `Clear` is acknowledged via the GUI once the fault clears—followed in all cases by **Action 2 (`Reset`)** in the GUI.

| Condition | Trigger / Detection | Response | Recovery |
| :--- | :--- | :--- | :--- |
| **Physical / GUI E-Stop** | Hardwired safety loop or GUI button | `Abort → ABORTING → ABORTED` (480V contactor open, STO & brakes engaged; telemetry stays live). | Two-action recovery (`Clear` → `STOPPED`, `Reset` → `IDLE`). |
| **Comm Loss (>10 s)** | Teensy heartbeat watchdog / Pi telemetry timeout | Teensy aborts locally to `ABORTED` (no blind drilling); GUI flags **STALE** data & disables controls. | Restore comms + two-action recovery. |
| **480 VAC Loss** | Power telemetry / VFD under-voltage (24V still on) | `Abort → ABORTING → ABORTED`; Unswitched 24V telemetry stays live. | Restore 480 VAC + two-action recovery. |
| **120 VAC / 24 VDC Loss** | Hardware fail-safe dropout | All relays drop out → `POWER_OFF`; boots into `ABORTED` when power returns. Baseline sensors read live state on reboot (any incremental sensor must home before `IDLE`). | Restore power + two-action recovery + POST check. |
| **Critical Interlock Trip** | Motor over-temp, over-current, over-RPM, or critical sensor timeout (>10 s) | `Abort → ABORTING → ABORTED`; latch fault code & alert GUI. | Clear physical fault + two-action recovery. |
| **Soft Interlock / Limit** | Travel limit or inclination limit exceeded | `Stop → STOPPING → STOPPED` (controlled stop & disarm; `Abort` if hard over-travel). | Clear limit/alignment + `Reset` (or switch to `MANUAL` in `STOPPED` if inclination sensor failed). |
