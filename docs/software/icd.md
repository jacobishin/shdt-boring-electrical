# Interface Control Document (ICD)

**Owners:** Software & Control  
**Related:** [Communications Decision](../decisions/inter-controller-comms.md) · [Theory of Operations](../theory-of-operations.md) · [Electrical Architecture](../architecture.md)

This document defines how the **Surface Raspberry Pi 5**, **Onboard Teensy 4.1**, **VFDs**, and **TBC Competition Server** talk to each other. All machine states (`ABORTED`, `STOPPED`, `IDLE`, `EXECUTE`, etc.) match [Theory of Operations](../theory-of-operations.md).

---

## 1. System Overview

```mermaid
flowchart LR
    PI["Surface Pi 5\n(Monitor GUI + Logs)"] -->|"HTTPS POST (every 5 s)"| TBC["TBC Server"]
    PI <-->|"Shielded Ethernet\nTCP + JSON (10 Hz)"| TEENSY["Teensy 4.1\n(Onboard Control)"]
    TEENSY <-->|"RS-485 Modbus\n+ 24V Enable/Fault"| VFDS["Digging & Thrust VFDs"]
    SENS["Sensors & Safety Relay"] <-->|"24V / Analog / Digital"| TEENSY
    SENS -.->|"Hardwired STO (No SW)"| VFDS
```

| Connection | Cable / Link | How They Talk | Speed |
| :--- | :--- | :--- | :--- |
| **Pi 5 ↔ Teensy 4.1** | One shielded Ethernet cable | TCP + simple JSON text | `10 Hz` (10×/sec) |
| **Teensy 4.1 ↔ VFDs** | Shielded RS-485 cable + 24 V wires | Modbus + Enable/Fault | `10 Hz` |
| **Safety Relay → VFDs** | Hardwired 24 V safety loop | Safe Torque Off (STO) | Instant (hardware) |
| **Pi 5 → TBC Server** | Site internet | HTTPS `POST` (JSON) | `0.2 Hz` (every `5 s`) |

---

## 2. Raspberry Pi 5 ↔ Teensy 4.1

* **How they connect:** One direct shielded Ethernet cable with static IP addresses. Teensy waits for the connection (TCP server); the Surface Pi 5 connects to it (TCP client).
* **Message format:** One plain-text JSON message per line. Every message includes a message type, a sequence number, and a timestamp.

### Commands (Pi 5 → Teensy 4.1)

| Message | When Sent | What It Carries | Teensy Rules |
| :--- | :--- | :--- | :--- |
| **Heartbeat** | `10 Hz` | Pi software status | Tells Teensy the Pi is still alive. |
| **State Command** | On button click | `CLEAR`, `RESET`, `START`, `STOP`, `ABORT` | Teensy only allows valid PackML transitions (e.g., `CLEAR` only after E-stop is released). |
| **Mode Switch** | On button click | `PRODUCTION`, `MAINTENANCE`, or `MANUAL` | Only allowed while stopped (`STOPPED` or `IDLE`). |
| **Manual Speeds** | `10 Hz` in `MANUAL` | Digging speed (`0–100%`, fwd/rev) & Thrust speed (`-100%` to `+100%`) | Only used in `MANUAL`/`MAINTENANCE`. Stops motors if updates pause for `> 1 s`. |
| **Interlock Override** | With TBC approval | Sensor name, enable/disable, TBC approval code | Can only bypass software sensor interlocks. **Never** bypasses E-stop, STO, or comm-loss abort. |

### Telemetry & Replies (Teensy 4.1 → Pi 5)

| Message | When Sent | What It Carries |
| :--- | :--- | :--- |
| **Live Telemetry** | `10 Hz` | Current PackML state & mode; safety status (E-stop, safety relay, STO, faults, active interlocks/overrides); power voltages & total kW; digging & thrust motor RPM, current, temp, and VFD faults; bore depth, feed speed, and inclination. |
| **Command Reply** | After each command | Whether the Teensy accepted or rejected the command (and why). |
| **Event Alert** | When something trips | State changes, interlock trips, or VFD faults with timestamp. |

*(Warn/alarm limits for each sensor live in [architecture.md](../architecture.md#master-io).)*

### Link Health & Comm-Loss Rules

Both controllers constantly watch for messages from the other side:

* **`> 3 seconds` silent (Stale Data):** The Pi GUI flags all critical sensor readings as **STALE**, locks out normal control buttons, warns the operator, and tries to reconnect automatically.
* **`> 10 seconds` silent (Comm-Loss Abort):**
  * **Teensy (Local Abort):** Immediately stops both motors, drops its safety enable signal (cutting 480 V / engaging STO), and latches into `ABORTED`.
  * **Pi 5 (Global Abort):** Enters `SW_COMM_STALE`, keeps controls locked, logs the outage, and sets `mining: false` in TBC updates.
* **Machine Power Loss & Recovery:** Because the Pi 5 is powered on the surface, it stays on if the machine loses power, alerts the operator, and auto-reconnects when the Teensy boots back up. Reconnecting never auto-starts the machine — the operator must do the two-step recovery (`Clear`, then `Reset`) and confirm bore depth before digging again.
* **Sensor Timeout:** If any critical sensor stops responding for `> 10 seconds`, the Teensy trips an interlock.

---

## 3. Teensy 4.1 ↔ Digging & Thrust VFDs

* **Hardwired Safety (no software):** The Safety Relay cuts Switched 24 V to both VFDs' **Safe Torque Off (STO)** inputs whenever E-stop is pressed or a safety fault occurs.
* **24 V Enable & Fault Wires:** Opto-isolated 24 V signals let the Teensy enable/reset each VFD and verify each VFD's Ready/Fault and STO status.
* **RS-485 (Modbus):** One shielded cable connects the Teensy to both VFDs (`10 Hz` updates) to send speed/direction and read back motor current, RPM, voltage, and fault codes. Both VFDs are set to **stop automatically if Modbus stops for `1 s`**.

---

## 4. TBC Server & Off-Machine Logging

### TBC Competition Server (`≥ 0.1 Hz` HTTP POST)
Per **NABC 2027 Rules §9.c**, the Pi 5 posts a JSON update to TBC's server every **5 seconds (`0.2 Hz`)** using the URL and credentials provided at competition:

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
    "total_power_kw": 14.8,
    "dig_rpm": 28.4,
    "dig_current_a": 18.6,
    "dig_motor_temp_c": 46.2
  }
}
```
* `mining` is `true` only while actively digging in `EXECUTE` + `PRODUCTION`.

### Off-Machine Logging (NABC §10.d)
Because the Pi 5 sits on the surface, it saves all Master I/O List data off-machine into **SQLite / CSV files** (easy to open or plot for debugging and TBC review):
* **`telemetry`** (`10 Hz`): Timestamp + all live sensor and motor readings + stale flag.
* **`events`**: Every state change, warning, interlock trip, and comm-loss event.
* **`commands`**: Every operator command, Teensy reply, and TBC interlock override code.

---

## 5. Hardware & Cabling to Add to BOM

| Item | Qty | Owner | Purpose |
| :--- | :---: | :--- | :--- |
| Teensy 4.1 Native Ethernet Kit | 1 | Control | Adds isolated Ethernet port to Teensy 4.1 |
| Shielded Ethernet Cable + Enclosure Pass-Through | 1 | Software | Connects Surface Pi 5 to onboard Teensy 4.1 |
| Isolated RS-485 Module + Shielded RS-485 Cable | 1 | Control | Connects Teensy 4.1 to both VFDs (Modbus) |
| 24 V Opto-Isolated Digital I/O Modules | 2 | Control | Isolates 3.3 V Teensy from 24 V VFD & safety signals |
| Surface Monitor, Keyboard & Mouse | 1 set | Software | Operator GUI plugged directly into Surface Pi 5 |
| USB-A to Micro-USB Cable | 1 | Control | Bench-only Teensy programming & debugging |
