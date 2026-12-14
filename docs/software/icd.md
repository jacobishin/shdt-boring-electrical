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
    TEENSY <-->|"Isolated RS-485 Modbus\n(10 Hz + 1 s VFD Watchdog)"| VFDS["Digging & Thrust VFDs"]
    TEENSY -->|"24V Watchdog Relay\n(Trips Safety Loop)"| SAFE["Safety Relay\n(E-Stop + RCM + EDM)"]
    SAFE -->|"24V Opto Status\n(E-Stop / STO / EDM FB)"| TEENSY
    SAFE -.->|"Switched 24V: Hardwired STO\n& Main 480V Contactor"| VFDS
    SENS["Field & Power Sensors"] -->|"24V / Analog / Bus"| TEENSY
```

| Connection | Cable / Link | How They Talk | Speed |
| :--- | :--- | :--- | :--- |
| **Pi 5 ↔ Teensy 4.1** | One shielded Ethernet cable | TCP + simple JSON text | `10 Hz` (10×/sec) |
| **Teensy 4.1 ↔ VFDs** | Shielded RS-485 cable | Isolated Modbus RTU (1 s VFD watchdog) | `10 Hz` |
| **Teensy → Safety Relay** | Hardwired 24 V Watchdog Relay NO contact | Series trip into Safety Relay input loop | Instant (hardware) |
| **Safety Relay → VFDs & Contactor** | Hardwired Switched 24 V safety loop | Dual-Channel STO & Main 480 V Contactor | Instant (hardware) |
| **Pi 5 → TBC Server** | Site internet | HTTPS `POST` (JSON) | `0.2 Hz` (every `5 s`) |

---

## 2. Raspberry Pi 5 ↔ Teensy 4.1

* **How they connect:** One direct shielded Ethernet cable with static IP addresses. Teensy waits for the connection (TCP server); the Surface Pi 5 connects to it (TCP client).
* **Message format:** One plain-text JSON message per line. Every message includes a message type, a sequence number, and a timestamp.

### Commands (Pi 5 → Teensy 4.1)

| Message | When Sent | What It Carries | Teensy Rules |
| :--- | :--- | :--- | :--- |
| **Heartbeat** | `10 Hz` | Pi software status | Tells Teensy the Pi is still alive. |
| **State Command** | On button click | `RESET`, `START`, `STOP`, `ABORT`, `SHUTDOWN` | Teensy only allows valid PackML transitions (e.g., `RESET` only from `STOPPED` after Hardware Safety Reset). |
| **Mode Switch** | On button click | `PRODUCTION`, `MAINTENANCE`, or `MANUAL` | Only allowed while stopped (`STOPPED` or `IDLE`). |
| **Manual Speeds** | `10 Hz` in `MANUAL` | Digging speed (`0–100%`, fwd/rev) & Thrust speed (`-100%` to `+100%`) | Only used in `MANUAL`/`MAINTENANCE`. Stops motors if updates pause for `> 1 s`. |
| **Interlock Override** | With TBC approval | Sensor name, enable/disable, TBC approval code | Can only bypass software sensor interlocks. **Never** bypasses E-stop, RCM, STO, or comm-loss abort. |

### Telemetry & Replies (Teensy 4.1 → Pi 5)

| Message | When Sent | What It Carries |
| :--- | :--- | :--- |
| **Live Telemetry** | `10 Hz` | Current PackML state & mode; safety status (E-stop, safety relay, STO, contactor EDM, RCM, faults, active interlocks/overrides); power voltages & total kW; digging & thrust motor RPM, current, temp, and VFD Modbus fault codes; bore depth, feed speed, and inclination. |
| **Command Reply** | After each command | Whether the Teensy accepted or rejected the command (and why). |
| **Event Alert** | When something trips | State changes, interlock trips, or VFD faults with timestamp. |

*(Warn/alarm limits for each sensor live in [io-list.md](../io-list.md).)*

### Link Health & Comm-Loss Rules

Both controllers constantly watch for messages from the other side:

* **`> 3 seconds` silent (Stale Data):** The Pi GUI enters `SW_DISCONNECTED`, flags all critical sensor readings as **STALE**, locks out all motion/control buttons, warns the operator, and tries to reconnect automatically.
* **`> 10 seconds` silent (Comm-Loss Abort):**
  * **Teensy (Local Abort):** Immediately stops both VFDs over Modbus, opens its **Watchdog Relay** into the Safety Relay loop (opening the Main 480 VAC Contactor, engaging Dual-Channel STO, and bleeding VFD caps), and latches into `ABORTED`.
  * **Pi 5 (Global Abort):** Stays in `SW_DISCONNECTED`, keeps controls locked, logs the outage, and sets `mining: false` in TBC updates.
* **Machine Power Loss & Recovery:** Because the Pi 5 is powered on Surface 120 VAC Circuit #2, it stays on if the machine loses power, alerts the operator, and auto-reconnects when the Teensy boots back up. Reconnecting never auto-starts the machine — the operator must perform the two-action recovery (Hardware Safety Reset `Clear` → `STOPPED`, then GUI `Reset` → `IDLE`) and confirm bore depth before digging again.
* **Sensor Timeout:** If any critical sensor stops responding for `> 10 seconds`, the Teensy trips an interlock.

---

## 3. Teensy 4.1 ↔ Digging & Thrust VFDs

* **Hardwired Safety (no software):** The Safety Relay cuts Switched 24 VDC to the Main 480 VAC Contactor and both VFDs' **Dual-Channel Safe Torque Off (`STO1/STO2`)** inputs whenever physical E-stop, RCM ground fault, or the Teensy Watchdog Relay trips.
* **Isolated RS-485 (Modbus RTU):** One shielded RS-485 cable connects the Teensy to both VFDs (`10 Hz` updates) for Run/Stop, speed/direction commands, fault reset, and reading back Ready/Fault status, motor current, RPM, and bus voltage. Both VFDs are configured to **stop automatically if Modbus stops for `1 s`**.
* **No Redundant Discrete Enable/Reset Wires:** Separate discrete 24 V `RUN_ENABLE`, `FAULT_RESET`, and `VFD_READY` wires are intentionally omitted because hardwired STO + Main 480 V Contactor handle safety and Modbus (+ 1 s VFD watchdog) handles control and fault reporting.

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
| Isolated RS-485 Module + Shielded RS-485 Cable | 1 | Control | Connects Teensy 4.1 to both VFDs (Modbus RTU) |
| 24 V Opto-Isolated DI Module + Watchdog Relay Module | 1 set | Control | Reads 24 V safety/sensor status (E-stop, STO, EDM, RCM, prox limits, RPM) and drives Teensy Watchdog Relay into Safety Relay loop |
| Surface Monitor, Keyboard & Mouse | 1 set | Software | Operator GUI plugged directly into Surface Pi 5 |
| USB-A to Micro-USB Cable | 1 | Control | Bench-only Teensy programming & debugging |
