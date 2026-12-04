# Theory of Operations

This document explains how the SHDT Tunnel Boring Machine (TBM) starts up, digs, stops, handles faults, and recovers. All state diagrams are in [state-machine.pdf](diagrams/state-machine.pdf). See also [architecture.md](architecture.md), [requirements.md](requirements.md), and [power-distribution.md](decisions/power-distribution.md).

---

## 1. How the System Is Controlled

* **Hardware Safety Circuit (Power + Control):** The physical latching E-stop button, safety relay, main 480 VAC contactor, Lock-Out/Tag-Out (LOTO) disconnect, and motor drive Safe Torque Off (STO — a hardwired signal that prevents the motors from spinning). This circuit works **independently of software**.
* **Teensy 4.1 (Control):** The authoritative machine controller. It runs the state machine, checks safety interlocks, watches for communication loss (>10 s), and sends speed/direction commands to the Digging and Thrust motor drives (VFDs).
* **Raspberry Pi 5 & Operator GUI (Software):** Sends operator commands to the Teensy, displays live telemetry, alarms, and stale-data warnings, logs data externally, and sends ≥0.1 Hz telemetry to the TBC server.
* **Power Rail Rule:** The **Unswitched 24 VDC** rail (Teensy, Pi, sensors, telemetry) stays **ON** whenever the machine has control power (even during an E-stop). **480 VAC** and **Switched 24 VDC** (motor power and STO) are physically cut whenever the machine is not armed.

---

## 2. Full-Machine State Machine (PackML)

*Diagram: [state-machine.pdf](diagrams/state-machine.pdf) (Page 1 — `Machine (PackML)`).*

The machine follows the **Minimal PackML (ISA-TR88.00.02)** standard with three global safety rules:
* **From any powered state (`POWERED`):** Losing 120 VAC / 24 VDC control power immediately drops the machine to `POWER_OFF`. When power returns, the machine always boots safely into `ABORTED`.
* **From any active or standby state (`ABORTABLE`):** Pressing E-stop, losing 480 VAC, losing Teensy–Pi communication for >10 s, or hitting a critical fault immediately runs `Abort → ABORTING → ABORTED`.
* **From any armed or running state (`STOPPABLE`):** Clicking Stop, pausing, hitting a soft limit, or reaching target bore depth runs `Stop → STOPPING → STOPPED` (disarming the motors cleanly).

### Machine States (Shared by Firmware & Software)
Both the Teensy firmware and Raspberry Pi software must use these exact state names (listed in operational order; standard PackML IDs included for reference):

| PackML ID | State | Type | Motor Power (480V / STO) | What the Machine Is Doing | How It Exits |
| :-: | :--- | :--- | :--- | :--- | :--- |
| `0` | `POWER_OFF` | External | Off | Completely unpowered (LOTO or power outage). | Power turned on → `ABORTED` |
| `8` | `ABORTING` | Acting | Cutting off | Emergency stop in progress: opens the 480V contactor, engages STO/brakes, and latches the fault. | Automatic (`SC`) once safe → `ABORTED` |
| `9` | `ABORTED` | Wait | Off (STO active) | Safe latched E-stop / fault / boot-up state. Telemetry stays online. | **Action 1 (`Clear`)** → `CLEARING` |
| `1` | `CLEARING` | Acting | Off (STO active) | Verifies the E-stop is released, safety relay is reset, 480V is healthy, and comms are up. | Automatic (`SC`) → `STOPPED`; `Abort` → `ABORTING` |
| `2` | `STOPPED` | Wait | Off (STO active) | Safe disarmed standby (also the post-Action-1 lockout state). Mode changes and shutdown are allowed here. | **Action 2 (`Reset`)** → `RESETTING`; Shutdown → `POWER_OFF`; `Abort` → `ABORTING` |
| `15` | `RESETTING` | Acting | Turning on | Runs POST, verifies live sensors and interlocks, closes the 480V enable path, and turns on the 480V stacklight. | Automatic (`SC`) → `IDLE`; `Stop` → `STOPPING`; `Abort` → `ABORTING` |
| `4` | `IDLE` | Wait | Armed (0 RPM) | Energized and ready to dig, with motors held at zero speed. Mode changes are allowed here. | `Start` → `STARTING`; `Stop` → `STOPPING`; `Abort` → `ABORTING` |
| `3` | `STARTING` | Acting | Armed | Confirms requirements for the chosen Unit Mode and enables the Digging and Thrust VFDs. | Automatic (`SC`) → `EXECUTE`; `Stop` → `STOPPING`; `Abort` → `ABORTING` |
| `6` | `EXECUTE` | Active | Running | Motors are actively moving according to the selected Unit Mode (`PRODUCTION`, `MANUAL`, or `MAINTENANCE`). | `Stop` → `STOPPING`; `Abort` → `ABORTING` |
| `7` | `STOPPING` | Acting | Ramping down → Off | Smoothly decelerates both motors to 0 RPM (finishes immediately if already at 0 RPM), then disables the drives. | Automatic (`SC`) → `STOPPED`; `Abort` → `ABORTING` |

### Unit Modes (What Happens in `EXECUTE`)
Unit Modes can **only be changed while in `STOPPED` or `IDLE`** so the machine never switches modes while moving:

| Mode ID | Unit Mode | What `EXECUTE` Does |
| :-: | :--- | :--- |
| `1` | `PRODUCTION` | Normal automated digging: Teensy automatically regulates cutterhead and thrust speeds using sensor feedback. |
| `2` | `MAINTENANCE` | Diagnostics, sensor testing, calibration, and homing (no automated digging). |
| `3` | `MANUAL` | Open-loop manual fallback: operator directly controls start/stop, speed, and direction from the GUI when a non-critical sensor fails. |

---

## 3. Normal & Manual Operating Sequences

* **Startup & Two-Action Recovery:**
  1. Turn on 120 VAC and 480 VAC power → the machine boots safely into **`ABORTED`** (motors locked out).
  2. **Action 1 (`Clear`):** Release the physical E-stop, confirm 480 VAC and comms are healthy, and press the hardware safety reset → moves through `CLEARING` into **`STOPPED`**.
  3. **Action 2 (`Reset`):** Pick a Unit Mode if needed and click **Reset / Initialize** in the GUI → moves through `RESETTING` into **`IDLE`** (armed and ready).
* **Normal Digging & Stop:** In `PRODUCTION` mode from `IDLE`, click **Start** (`STARTING → EXECUTE`). Clicking **Stop** or reaching the target bore depth runs `STOPPING → STOPPED` (smooth ramp-down to 0 RPM, motors disarmed, and "Target Depth Reached" flagged in telemetry).
* **Manual Fallback (`MANUAL` Mode):** Used only if non-critical feedback (Drill RPM or Machine Inclination) fails while **all mandatory safety inputs stay healthy** (motor temperature, motor current, E-stop, Teensy–Pi comms, and GUI). The operator must stop to `STOPPED` or `IDLE` and deliberately choose `MANUAL` in the GUI—and must stop again before returning to `PRODUCTION`.
* **Controlled Shutdown:** From `STOPPED`, trigger GUI shutdown (saves datastore logs and shuts down the Raspberry Pi cleanly), then open the LOTO main disconnect → **`POWER_OFF`**.

---

## 4. Subsystem States

**Control (Teensy 4.1)** directly executes the Page 1 PackML machine state machine, so it does not have a separate redundant diagram. Only subsystems with distinct physical or network states (**Power** and **Software**) have their own diagrams in [state-machine.pdf](diagrams/state-machine.pdf) (Pages 2–3).

### 4.1 Power — Physical Rails (`docs/power/` — Page 2)
* **`UNPOWERED`** *(Machine: `POWER_OFF`)* — All power disconnected (LOTO or outage).
* **`CONTROL_24V_ONLY`** *(Machine: `ABORTED`, `CLEARING`, `STOPPED`)* — Unswitched 24V is on for telemetry, 480V contactor and Switched 24V / STO are open, and HV capacitors are safe (<50 V).
* **`HV_ENERGIZED`** *(Machine: `RESETTING`..`STOPPING`)* — 480V contactor is closed (stacklight on) and STO permit is active.
* **`CAP_DISCHARGING`** *(Machine: `ABORTING` / post-`STOPPING`)* — 480V contactor just opened; VFD capacitors bleed through discharge resistors to <50 V within ≤30 s before entering `CONTROL_24V_ONLY`.

### 4.2 Software — Raspberry Pi 5 & GUI (`docs/software/` — Page 3)
* **`SW_OFFLINE`** *(Machine: `POWER_OFF`)* — Raspberry Pi powered off.
* **`SW_CONNECTING`** *(Boot)* — Pi booted and connecting to the Teensy 4.1.
* **`SW_MONITOR_ONLY`** *(Machine: `ABORTING`, `ABORTED`, `CLEARING`)* — Live telemetry and logging active, but motion controls are locked out.
* **`SW_CONTROL_ACTIVE`** *(Machine: `STOPPED`..`STOPPING`)* — Normal operator controls enabled on the GUI.
* **`SW_COMM_STALE`** *(Comm Loss → `ABORTED`)* — Heartbeat lost (>10 s); GUI flags data **STALE**, locks controls, and logs the outage.
* **`SW_SHUTTING_DOWN`** *(Machine: `STOPPED → POWER_OFF`)* — Saves external datastore logs and shuts down the Pi cleanly.

### 4.3 Machine-to-Subsystem Mapping
Every subsystem is always in a defined state for every machine state:

| Machine State (Control / Teensy 4.1) | Power (Hardware Rails) | Software (Pi 5 & GUI) |
| :--- | :--- | :--- |
| `POWER_OFF` | `UNPOWERED` | `SW_OFFLINE` *(or `SW_COMM_STALE` if externally powered)* |
| `ABORTING` | `CAP_DISCHARGING` | `SW_MONITOR_ONLY` *(or `SW_COMM_STALE`)* |
| `ABORTED` | `CONTROL_24V_ONLY` | `SW_MONITOR_ONLY` *(or `SW_COMM_STALE`)* |
| `CLEARING` | `CONTROL_24V_ONLY` | `SW_MONITOR_ONLY` |
| `STOPPED` | `CONTROL_24V_ONLY` | `SW_CONTROL_ACTIVE` *(or `SW_SHUTTING_DOWN`)* |
| `RESETTING` | `HV_ENERGIZED` | `SW_CONTROL_ACTIVE` |
| `IDLE` | `HV_ENERGIZED` | `SW_CONTROL_ACTIVE` |
| `STARTING` | `HV_ENERGIZED` | `SW_CONTROL_ACTIVE` |
| `EXECUTE` | `HV_ENERGIZED` | `SW_CONTROL_ACTIVE` |
| `STOPPING` | `HV_ENERGIZED` → `CAP_DISCHARGING` | `SW_CONTROL_ACTIVE` |
