# Interface Control Document (ICD)
This document defines the communication interfaces between the Surface Operator Station (Raspberry Pi 5 + Monitor), the onboard Teensy 4.1, the motor VFDs, the TBC Competition Server, and off-machine telemetry logging. All PackML state names, Unit Modes, and abort rules match [Theory of Operations](../theory-of-operations.md).

---

## 1. Communications Overview

```mermaid
flowchart LR
    MON["Surface Monitor & Controls"] <-->|"HDMI / USB"| PI["Raspberry Pi 5\n(Surface Station)"]
    PI -->|"HTTPS POST (0.2 Hz)"| TBC["TBC Server"]
    PI -->|"SQLite / CSV (10 Hz)"| LOG["Off-Machine Logs"]
    PI <-->|"Shielded Ethernet\nTCP + JSON (10 Hz)"| TEENSY["Teensy 4.1\n(Onboard Control)"]
    TEENSY <-->|"Isolated RS-485 Modbus\n+ 24V Enable/Fault"| VFDS["Digging & Thrust VFDs"]
    SENS["Sensors"] -->|"Analog / Digital"| TEENSY
    TEENSY <-->|"24V Permit & Status"| SAFETY["Hardwired Safety Relay"]
    SAFETY -.->|"Hardwired STO (No SW)"| VFDS
```

### Link Summary

| Link | Physical Connection | Protocol / Format | Nominal Rate |
| :--- | :--- | :--- | :--- |
| **Surface Monitor ↔ Pi 5** | Direct HDMI + USB (at Surface Station) | Local GUI application | `10 Hz` display refresh |
| **Pi 5 ↔ Teensy 4.1** | Direct shielded Ethernet cable | TCP, newline-delimited JSON (static IPs) | `10 Hz` each way |
| **Teensy 4.1 ↔ VFDs** | Shielded RS-485 + 24 V opto-isolated I/O | Modbus RTU + discrete Enable/Fault | `10 Hz` poll |
| **Safety Relay → VFDs** | Hardwired Switched 24 V (NC loop) | Dual-channel Safe Torque Off (STO) | Instant (Hardware) |
| **Pi 5 → TBC Server** | Site internet uplink | HTTPS `POST`, JSON (NABC Rev B §9.c) | `0.2 Hz` (every `5 s`) |
| **Pi 5 → External Logs** | Local storage on Surface Pi 5 (off-machine) | SQLite / CSV | `10 Hz` |

---

## 2. Raspberry Pi 5 ↔ Teensy 4.1 Interface

### 2.1 Connection & Message Format
* **Connection:** Static IP link over a direct shielded Ethernet cable. Teensy 4.1 acts as the TCP server; the Surface Pi 5 connects as the single TCP client.
* **Format:** One JSON object per line (`\n`-terminated). Every message includes `type`, `seq` (sequence number), and `ts_ms` (sender timestamp).

### 2.2 Commands (Pi 5 → Teensy 4.1)

| `type` | Rate | Fields | Validation on Teensy |
| :--- | :--- | :--- | :--- |
| `heartbeat` | `10 Hz` | `sw_state`, `tbc_uplink_ok` | Resets Teensy's comm-loss watchdog. |
| `packml_cmd` | On click | `cmd` (`CLEAR`, `RESET`, `START`, `STOP`, `ABORT`, `PREPARE_SHUTDOWN`), `operator_id` | `ABORT` allowed from any `ABORTABLE` state; `CLEAR` only from `ABORTED` after hardware E-stop & safety relay are reset; `RESET` only from `STOPPED` with interlocks clear; `START` only from `IDLE`. |
| `set_mode` | On click | `mode` (`PRODUCTION`, `MAINTENANCE`, `MANUAL`), `operator_id` | Allowed **only** in `STOPPED` or `IDLE`. `MANUAL` requires mandatory safety inputs (motor temp/current, E-stop, comms) to be healthy. |
| `manual_setpoint` | `10 Hz` while moving | `dig_enable`, `dig_speed_pct` (`0..100`), `dig_dir` (`FWD`/`REV`), `thrust_enable`, `thrust_vel_pct` (`-100..+100`) | Applied **only** in `EXECUTE` while in `MANUAL` or `MAINTENANCE`. If updates stop for `> 1.0 s`, Teensy ramps drives to `0%`. |
| `interlock_override` | On TBC approval | `channel`, `override` (`true`/`false`), `tbc_approval_code`, `operator_id` | Disables/re-enables a software interlock for a specific Master I/O channel. **Hardware E-stop, STO/contactor mismatch, RCM fault, 100 kW cap, and comm-loss abort cannot be overridden.** |
| `homing_sync` | Post-reboot | `action` (`restore_depth`, `zero_depth`), `depth_m`, `target_depth_m` | Restores physical bore depth/chainage after a power-loss reboot (`CTL-03` / NABC §10.h). |

### 2.3 Telemetry & Responses (Teensy 4.1 → Pi 5)

| `type` | Rate | Contents |
| :--- | :--- | :--- |
| `telemetry` | `10 Hz` | **State:** `packml_state`, `unit_mode`, `uptime_ms`, `last_pi_hb_age_ms`<br>**Safety & Status:** E-stop, safety relay, contactor aux, Digging/Thrust STO, RCM, HV cap `<50 V`, target depth, travel limits, active faults/warnings/interlocks/overrides, unresponsive sensors<br>**Power:** 480 V bus voltage/current, total power (kW), 120 V bus, 24 V unswitched/switched buses, PSU temp<br>**Drives & Bore:** digging RPM/cmd/current/temp/VFD fault, thrust velocity/current/VFD fault, drill depth, feed speed<br>**Guidance:** inclination, roll, pitch, heading |
| `cmd_ack` | On command | `acked_seq`, `acked_type`, `status` (`ACCEPTED` or reject reason), `packml_state`, `unit_mode` |
| `event` | On change | `severity` (`INFO`, `WARN`, `ALARM`, `ABORT`), `event_name`, `channel`, `value`, `prev_state`, `new_state` |

*(Warn/alarm thresholds live in the Master I/O List in [architecture.md](../architecture.md#master-io).)*

### 2.4 Link Health & Comm-Loss Watchdog

Both controllers run independent timers. These thresholds supersede the earlier `0.5 s / 1.0 s` draft values in `architecture.md` so brief network glitches do not cause nuisance trips while strictly meeting the `> 10 s` rule (`CTL-03`, NABC §10.c/10.f):

| Condition | Threshold | Owner | Action |
| :--- | :---: | :--- | :--- |
| **Manual Setpoint Hold** | `> 1.0 s` | Teensy 4.1 | Ramps manual VFD setpoints to `0%` while staying in `EXECUTE`. |
| **Link Degraded Warning** | `> 2.0 s` | Pi 5 & Teensy | GUI displays yellow `LINK DEGRADED` warning; event logged. |
| **Stale-Data Flag & Lockout** | `> 3.0 s` | Pi 5 GUI | All Critical I/O flagged **STALE**, motion controls locked, auto-reconnect starts. |
| **Hard Comm-Loss Abort** | **`> 10.0 s`** | **Both** | **Teensy Local Abort:** transitions to `ABORTING → ABORTED`, sets `0 RPM`, drops `RUN_ENABLE` & safety permit (opens 480 V contactor & asserts STO), latches `COMM_LOSS`.<br>**Pi Global Abort:** enters `SW_COMM_STALE`, locks controls, logs outage, sets `mining: false` in TBC POSTs. |
| **Unresponsive Sensor** | `> 10.0 s` | Teensy 4.1 | Flags sensor unresponsive and trips Critical I/O interlock (`CTL-02`). |

**Power Loss & Recovery:** Because the Pi 5 runs on surface power, it stays online if the machine loses power, immediately warns the operator, and auto-reconnects when the Teensy reboots. Reconnecting never auto-clears `ABORTED` — the operator must run PackML two-action recovery (`Clear` → `STOPPED`, then `Reset` → `IDLE`) and confirm depth via `homing_sync` if `uptime_ms` reset.

---

## 3. Teensy 4.1 ↔ Digging & Thrust VFD Interface

Both the **Digging 480 V VFD** and **Thrust 480 V Micro-VFD** use three layers:

1. **Hardwired Safety (Independent of Software):** The Safety Relay feeds Switched 24 V to Dual-Channel **Safe Torque Off (STO)** on both VFDs and the Main 480 V Contactor (wire-break = safe).
2. **24 V Opto-Isolated Discrete I/O:** Dedicated signals between Teensy and each VFD for `RUN_ENABLE` (DO), `FAULT_RESET` (DO), `VFD_READY / FAULT` (DI), and `STO_FB` (DI).
3. **Modbus RTU over Isolated RS-485:** One daisy-chained shielded twisted-pair cable from Teensy to Slave `#1` (Digging VFD) and Slave `#2` (Thrust Micro-VFD), polled at `10 Hz` to send speed/direction and read back RPM/frequency, motor current, DC bus voltage, active power, drive temp, and fault codes. Both VFDs are configured with an internal **1.0 s comm-loss timeout** to stop if Teensy stops polling.

---

## 4. External Telemetry & Logging

### 4.1 TBC Competition Server (≥ 0.1 Hz HTTP POST JSON)
Per **NABC 2027 Full Rules (Rev B), §9.c**, the Pi 5 sends an HTTPS `POST` (with TBC-provided URL and auth credentials) at **`0.2 Hz` (every 5 s)** — 2× faster than the `0.1 Hz` requirement (`Warn > 12 s`, `Alarm > 20 s`, diagnostic):

```json
{
  "team": "Smith Hyperloop Design Team",
  "timestamp": 1796345489,
  "mining": true,
  "chainage": 12.45,
  "easting": 621450.12,
  "northing": 3342100.88,
  "elevation": 148.30,
  "roll": 0.15,
  "pitch": -0.42,
  "heading": 180.05,
  "extra": {
    "packml_state": "EXECUTE",
    "unit_mode": "PRODUCTION",
    "comms_ok": true,
    "estop_healthy": true,
    "total_power_kw": 14.8,
    "dig_rpm": 28.4,
    "dig_current_a": 18.6,
    "dig_motor_temp_c": 46.2,
    "thrust_vel_pct": 35.0,
    "inclination_deg": 0.45
  }
}
```
* `mining` is `true` only when in `EXECUTE` + `PRODUCTION` during an official dig; `false` otherwise.
* Position (`easting`, `northing`, `elevation`) is transformed into the TBC-provided Texas Central Stateplane frame.

### 4.2 External Datastore (Off-Machine Logs on Surface Pi 5)
Per `SW-01` and **NABC §10.d**, the Surface Pi 5 logs all Master I/O List data off-machine into **SQLite databases (with CSV export)** so logs are preserved if the machine loses power and can be easily opened or plotted for debugging and TBC inspection:
* **`telemetry` (`10 Hz`):** UTC timestamp + all fields from Teensy `telemetry` + `comms_stale` flag.
* **`events` (on change):** UTC timestamp, severity, event name, channel, value, previous/new PackML state.
* **`commands` (on click):** UTC timestamp, operator ID, command, parameters, Teensy ack status, and `tbc_approval_code` (for any interlock override).

---

## 5. Communication Hardware & Cabling (BOM Additions)

Items to add to the shared Electrical BOM for this ICD:

| Component | Qty | Owner | Purpose |
| :--- | :---: | :--- | :--- |
| Teensy 4.1 Native Ethernet Kit (MagJack + ribbon) | 1 | Control | Isolated Ethernet port on Teensy 4.1 |
| Shielded Ethernet Tether Cable (surface-to-enclosure) | 1 | Software | Direct link between Surface Pi 5 and onboard Teensy 4.1 |
| Sealed Shielded RJ45 Bulkhead Pass-Through | 1 | Power / Software | Enclosure entry for the Ethernet tether |
| Isolated RS-485 Transceiver Module (3.3 V logic) | 1 | Control | Teensy ↔ VFD Modbus RTU bus |
| Shielded Twisted-Pair RS-485 Cable + 120 Ω Terminators | 1 set | Control | Daisy-chain bus to Digging & Thrust VFDs |
| 24 V Opto-Isolated Digital I/O Modules (3.3 V ↔ 24 V) | 2 | Control | Isolated VFD Enable/Reset/Fault/STO & Safety Relay signals |
| Surface Monitor, Keyboard & Mouse | 1 set | Software | Operator & Telemetry GUI at Surface Station (plugged into Pi 5) |
| USB-A to Micro-USB Cable | 1 | Control | Bench-only Teensy flashing & debug |
