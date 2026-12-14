# Theory of Operations

This document explains how the SHDT Tunnel Boring Machine (TBM) starts up, digs, stops, handles faults, and recovers. All state diagrams are in [state-machine.pdf](diagrams/state-machine.pdf). See also [architecture.md](architecture.md), [requirements.md](requirements.md), and [architecture-simplification-audit.md](decisions/architecture-simplification-audit.md).

---

## 1. How the System Is Controlled

* **Hardware Safety Circuit (Power + Control):** Physical latching NC E-stop button, Residual Current Monitor (RCM) ground-fault contact, **Teensy Watchdog/Interlock Relay** (NO contact in series with the safety loop), Safety Relay (with hardware reset and contactor EDM), Main 480 VAC Contactor, Lock-Out/Tag-Out (LOTO) disconnect, 480 VAC stacklight (wired downstream of LOTO), and VFD Dual-Channel Safe Torque Off (STO). Physical E-stop and RCM trips work completely without software/firmware.
* **Teensy 4.1 (Control):** The onboard machine controller. It runs the PackML state machine, checks safety interlocks, watches for communication loss (>10 s), trips the hardware safety loop via its Watchdog Relay on critical faults/comm loss, and sends speed/direction/stop commands to the Digging and Thrust VFDs over Isolated RS-485 Modbus RTU (backed by a 1 s VFD internal comm-loss stop watchdog).
* **Raspberry Pi 5 & Operator GUI (Software):** Located at the **Surface Operator Station** (powered independently from 120 VAC Circuit #2). Sends operator commands to the Teensy over shielded Ethernet, displays live telemetry/alarms/stale-data warnings, logs data off-machine to SQLite/CSV, and sends ≥0.1 Hz telemetry to the TBC server.
* **24 VDC Power Rail:** One `24 VDC` power supply (`Mean Well NDR-240-24`) split at a fused distribution block into two branches:
  * **Unswitched 24 VDC** (Teensy via 5 V buck, sensors, RCM, Safety Relay supply) stays on whenever 120 VAC Circuit #1 is powered (even during an E-stop).
  * **Switched (Safety-Gated) 24 VDC** routes through the Safety Relay NO contacts to power the Main 480 VAC Contactor coil, VFD Dual-Channel STO, and DC-bus bleed relay coil—physically cut whenever E-stop, RCM, or the Teensy Watchdog Relay trips.

---

## 2. Full-Machine State Machine (PackML)

*Diagram: [state-machine.pdf](diagrams/state-machine.pdf) (Page 1 — `Machine (PackML)`).*

The machine follows the **Minimal PackML (ISA-TR88.00.02)** standard with three global safety rules:
* **From any powered state (`POWERED`):** Losing 120 VAC / 24 VDC control power immediately drops the machine to `POWER_OFF`. When power returns, the machine always boots safely into `ABORTED`.
* **From any active or standby state (`ABORTABLE`):** Pressing E-stop, an RCM ground fault, losing 480 VAC, losing Teensy–Pi communication for >10 s, or hitting a critical fault immediately trips the Safety Relay (`Abort → ABORTING → ABORTED`), opening the 480 VAC contactor, engaging STO, and bleeding VFD capacitors.
* **From any armed or running state (`STOPPABLE`):** Clicking Stop, pausing, hitting a soft limit, or reaching target bore depth runs `Stop → STOPPING → STOPPED` (smooth Modbus ramp-down to 0 RPM while keeping the 480 VAC contactor closed to avoid unnecessary VFD pre-charge cycling and capacitor bleed delays).

### Core Stable States (Wait & Active)
In normal operation, the machine rests in one of these 5 states (listed in operational order; shared identically by Teensy firmware and Pi software):

| PackML ID | State | Type | 480 VAC / STO | What the Machine Is Doing | How It Exits |
| :-: | :--- | :--- | :--- | :--- | :--- |
| `0` | `POWER_OFF` | External | Off | Completely unpowered (LOTO open or power outage). | Power turned on → `ABORTED` |
| `9` | `ABORTED` | Wait | **Off** (Contactor open, STO off, caps <50 V) | Safe latched E-stop / fault / boot-up state. Telemetry stays online. | **Action 1 (`Clear`)** via HW Safety Reset → *(CLEARING)* → `STOPPED` |
| `2` | `STOPPED` | Wait | **On**, 0 RPM (VFDs disabled via Modbus) | Safe standby with VFDs energized and disabled. Mode changes and controlled shutdown are allowed here. | **Action 2 (`Reset`)** in GUI → *(RESETTING)* → `IDLE`; Shutdown → *(ABORTING)* → `ABORTED` → LOTO → `POWER_OFF`; `Abort` → *(ABORTING)* → `ABORTED` |
| `4` | `IDLE` | Wait | **On**, 0 RPM (Armed, ready to run) | POST passed, sensors/Modbus verified, ready to dig at zero speed. Mode changes are allowed here. | `Start` → *(STARTING)* → `EXECUTE`; `Stop` → *(STOPPING)* → `STOPPED`; `Abort` → *(ABORTING)* → `ABORTED` |
| `6` | `EXECUTE` | Active | **On**, Running | Motors are actively moving via Modbus commands according to the selected Unit Mode. | `Stop` → *(STOPPING)* → `STOPPED`; `Abort` → *(ABORTING)* → `ABORTED` |

> **480 VAC Stacklight:** Wired directly downstream of the LOTO Main Disconnect (upstream of the Main 480 VAC Contactor), so it stays illuminated whenever hazardous 480 VAC is present inside the enclosure—independent of firmware state.

### PackML Transitional (Acting) States
Per ISA-TR88.00.02, transitions between stable states pass through brief automated Acting States that complete automatically (`SC` = State Complete):

| PackML ID | Acting State | Transition | What Happens Automatically (`SC`) |
| :-: | :--- | :--- | :--- |
| `8` | `ABORTING` | Any `ABORTABLE` → `ABORTED` | Trips Safety Relay (opens 480 V contactor, engages STO, bleeds VFD caps) and latches fault. |
| `1` | `CLEARING` | `ABORTED` → `STOPPED` | Verifies E-stop/RCM released, Teensy Watchdog closed, Safety Relay reset (480 V energized), and comms up. |
| `15` | `RESETTING` | `STOPPED` → `IDLE` | Runs firmware POST and verifies live sensors, VFD Modbus health, and safety interlocks. |
| `3` | `STARTING` | `IDLE` → `EXECUTE` | Confirms prerequisites for the selected Unit Mode and enables Modbus Run commands. |
| `7` | `STOPPING` | `STOPPABLE` → `STOPPED` | Smoothly ramps both VFDs to 0 RPM via Modbus (instant if already at 0 RPM) and disables Run; **480 V contactor stays closed**. |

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
  1. Close LOTO disconnect (480 VAC stacklight illuminates) and energize 120 VAC → machine boots safely into **`ABORTED`** (Safety Relay open, 480 V contactor open, STO off).
  2. **Action 1 (`Clear`):** Release physical E-stop, confirm RCM/480 VAC/comms are healthy, and press the **Hardware Safety Reset** button → Safety Relay closes (energizing 480 V contactor and VFD STO while VFDs remain disabled at 0 RPM) → moves through `CLEARING` into **`STOPPED`**.
  3. **Action 2 (`Reset`):** Select a Unit Mode if needed and click **Reset / Initialize** in the GUI → moves through `RESETTING` into **`IDLE`** (verified and ready).
* **Normal Digging & Stop:** In `PRODUCTION` mode from `IDLE`, click **Start** (`STARTING → EXECUTE`). Clicking **Stop**, pausing, or reaching target bore depth runs `STOPPING → STOPPED` (smooth VFD Modbus ramp-down to 0 RPM, VFDs disabled, "Target Depth Reached" flagged in telemetry). **The 480 VAC contactor remains closed** so operators can change modes or resume without cycling VFD pre-charge circuits or waiting on capacitor discharge.
* **Manual Fallback (`MANUAL` Mode):** Used only if non-critical feedback (Drill RPM or Machine Inclination) fails while **all mandatory safety inputs stay healthy** (motor temperature, motor current, E-stop, Teensy–Pi comms, and GUI). The operator must stop to `STOPPED` or `IDLE` and deliberately choose `MANUAL` in the GUI—and must stop again before returning to `PRODUCTION`.
* **Controlled Shutdown:** From `STOPPED` (or `ABORTED`), click **Shutdown** in the GUI: Teensy opens its Watchdog Relay (opening the 480 V contactor, engaging STO, and bleeding VFD capacitors to <50 V), the Pi flushes SQLite/CSV logs and halts cleanly, and once the enclosure safe-voltage indicator confirms <50 V, the operator opens the LOTO main disconnect → **`POWER_OFF`**.

---

## 4. Subsystem States

**Control (Teensy 4.1)** directly executes the Page 1 PackML machine state machine, so it does not have a separate redundant diagram. Only subsystems with distinct physical or link states (**Power** and **Software**) have their own diagrams in [state-machine.pdf](diagrams/state-machine.pdf) (Pages 2–3).

### 4.1 Power — Physical Rails (`docs/power/` — Page 2)
* **`UNPOWERED`** *(Machine: `POWER_OFF`)* — All power disconnected (LOTO open or outage).
* **`CONTROL_24V_ONLY`** *(Machine: `ABORTED`)* — Unswitched 24 V is on for telemetry, Safety Relay is open (480 V contactor and Switched 24 V / STO open), and HV capacitors are safe (<50 V).
* **`HV_ENERGIZED`** *(Machine: `CLEARING`, `STOPPED`..`STOPPING`)* — Safety Relay is closed, Main 480 V Contactor is closed, and Dual-Channel STO permit is active (VFDs only commanded to spin in `EXECUTE`).
* **`CAP_DISCHARGING`** *(Machine: `ABORTING` / Shutdown disarm)* — Safety Relay just tripped and 480 V contactor opened; VFD capacitors bleed to <50 V within ≤30 s before entering `CONTROL_24V_ONLY`.

### 4.2 Software — Raspberry Pi 5 & GUI (`docs/software/` — Page 3)
The Surface Pi 5 GUI does not maintain a duplicate mirror of the machine's PackML state machine—it tracks only link/lifecycle state and dynamically enables or disables operator buttons directly from the Teensy's reported PackML state:

* **`SW_OFFLINE`** *(External)* — Raspberry Pi powered off.
* **`SW_DISCONNECTED`** *(Boot / Reconnecting / Link Lost)* — Pi is booting or has lost the Teensy Ethernet heartbeat (`>3 s` flags Critical I/O **STALE** and locks controls; `>10 s` latches Global Abort and logs outage). Automatically reconnects when link returns.
* **`SW_CONNECTED`** *(Live 10 Hz Teensy Link)* — Live telemetry, off-machine logging, and TBC server updates active; GUI enables/disables motion and mode buttons directly according to the Teensy's reported PackML state (`ABORTED`, `STOPPED`, `IDLE`, `EXECUTE`, etc.).
* **`SW_SHUTTING_DOWN`** *(Controlled Shutdown)* — Commands Teensy disarm, flushes SQLite/CSV datastore logs, and halts the Pi OS cleanly → `SW_OFFLINE`.

### 4.3 Machine-to-Subsystem Mapping
Every subsystem is always in a defined state for every machine state:

| Machine State (Control / Teensy 4.1) | Power (Hardware Rails) | Software (Surface Pi 5 & GUI) |
| :--- | :--- | :--- |
| `POWER_OFF` | `UNPOWERED` | `SW_OFFLINE` *(or `SW_DISCONNECTED` while Surface Ckt #2 stays live)* |
| `ABORTING` | `CAP_DISCHARGING` | `SW_CONNECTED` *(or `SW_DISCONNECTED` on comm loss / `SW_SHUTTING_DOWN`)* |
| `ABORTED` | `CONTROL_24V_ONLY` | `SW_CONNECTED` *(controls locked by state)* or `SW_DISCONNECTED` |
| `CLEARING` | `HV_ENERGIZED` | `SW_CONNECTED` |
| `STOPPED` | `HV_ENERGIZED` | `SW_CONNECTED` *(or `SW_SHUTTING_DOWN`)* |
| `RESETTING` | `HV_ENERGIZED` | `SW_CONNECTED` |
| `IDLE` | `HV_ENERGIZED` | `SW_CONNECTED` |
| `STARTING` | `HV_ENERGIZED` | `SW_CONNECTED` |
| `EXECUTE` | `HV_ENERGIZED` | `SW_CONNECTED` |
| `STOPPING` | `HV_ENERGIZED` | `SW_CONNECTED` |
