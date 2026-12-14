# Master I/O List

Authoritative list of machine inputs, outputs, telemetry parameters, and warn/alarm thresholds for the SHDT Boring Machine.

**Type Legend:** `DI` = Digital Input · `DO` = Digital Output · `AI` = Analog Input · `Modbus` = Modbus RTU over Isolated RS-485 · `Bus` = Digital Sensor/Meter Bus (e.g., I2C, SPI, RS-485) · `SW` = Software / Internal Metric

| I/O Channel | Type | Criticality | Units | Low Alarm | Low Warn | High Warn | High Alarm | Source / Interface |
| :--- | :---: | :---: | :--- | :---: | :---: | :---: | :---: | :--- |
| **Safety & Interlocks** | | | | | | | | |
| E-stop Status | DI | Yes | Bool | `0` (Tripped) | N/A | N/A | N/A | Safety Relay → 24 V Opto DI (Teensy) |
| Safety Relay / STO Feedback | DI | Yes | Bool | Mismatch | N/A | N/A | Mismatch | Safety Relay & VFD `STO_FB` → 24 V Opto DI (Teensy) |
| Main Contactor Aux Feedback (EDM) | DI | Yes | Bool | Mismatch | N/A | N/A | Mismatch | Main 480 V Contactor Aux → 24 V Opto DI (Teensy) & Safety Relay EDM |
| RCM / Ground Fault Status | DI | Yes | Bool | `0` (Fault) | N/A | N/A | N/A | RCM Aux Contact → 24 V Opto DI (Teensy) |
| Teensy Watchdog / Interlock Relay | DO | Yes | Bool | N/A | N/A | N/A | N/A | Teensy → 24 V Relay NO contact in series with Safety Relay input loop |
| **Power & Rail Monitoring** | | | | | | | | |
| 480 VAC 3-Phase Bus Voltage | AI / Bus | Yes | V AC | 430 | 455 | 505 | 530 | Power Meter / VFD Modbus *(TBD)* |
| 480 VAC 3-Phase Current | AI / Bus | Yes | A | N/A | N/A | TBD (motor) | TBD (motor) | Power Meter / CT *(TBD)* |
| Total Active Power (480 VAC) | AI / Bus | Yes | kW | N/A | N/A | 85 | 100 | Power Meter / Derived (100 kW NABC cap) |
| 120 VAC Circuit Voltage | AI | No | V AC | 105 | 112 | 128 | 135 | Optional / Deferred (120 V→6 V Isolation Transformer → Teensy ADC) |
| Unswitched 24 VDC Bus Voltage | AI | Yes | V DC | 21.0 | 22.5 | 25.5 | 27.0 | Voltage Divider → Teensy ADC |
| Switched 24 VDC Bus Voltage | AI | Yes | V DC | 21.0 | 22.5 | 25.5 | 27.0 | Voltage Divider → Teensy ADC *(checked when Safety Relay closed / HV energized)* |
| 5 VDC Logic Rail Voltage | AI | No | V DC | 4.50 | 4.75 | 5.25 | 5.50 | Voltage Divider → Teensy ADC |
| **Motors & Drives** | | | | | | | | |
| Digging Motor Command (Run / Stop / Speed / Dir / Reset) | Modbus | Yes | % / Bool | 0 | N/A | N/A | 100 | Teensy → Digging VFD (Isolated RS-485 Modbus, 1 s VFD watchdog) |
| Thrust Motor Command (Run / Stop / Velocity / Reset) | Modbus | Yes | % / Bool | -100 | N/A | N/A | 100 | Teensy → Thrust Micro-VFD (Isolated RS-485 Modbus, 1 s VFD watchdog) |
| VFD Ready / Fault Status (Digging & Thrust) | Modbus | Yes | Code | Fault | N/A | N/A | Fault | Digging & Thrust VFD Status Registers (Isolated RS-485 Modbus) |
| Cutterhead / Digging Speed | DI / Modbus | Yes* | RPM | 2 *(in `EXECUTE`)* | 8 | 45 | 55 | IP67 24 V Inductive Prox Sensor → 24 V Opto DI *(or VFD Modbus)* |
| Thrust / Feed Speed | SW / Bus | No | mm/s | TBD | TBD | TBD | TBD | Derived from Bore Depth / Thrust VFD Modbus |
| Digging Motor Current | Modbus | Yes | A | N/A | N/A | TBD (motor) | TBD (motor) | Digging VFD Modbus (Isolated RS-485) |
| Thrust Motor Current | Modbus | Yes | A | N/A | N/A | TBD (motor) | TBD (motor) | Thrust Micro-VFD Modbus (Isolated RS-485) |
| Digging Motor Temperature | AI | Yes | °C | N/A | N/A | TBD (motor) | TBD (motor) | PT1000 RTD → Teensy |
| Thrust Motor Temperature | AI | Yes | °C | N/A | N/A | TBD (motor) | TBD (motor) | PT1000 RTD → Teensy |
| **Position, Orientation & Limits** | | | | | | | | |
| Drill / Bore Depth | AI | Yes | m | 0.0 | N/A | TBD | TBD | Draw-Wire (String Pot) Encoder (4–20 mA / 0–10 V) → Teensy ADC |
| Travel Limit — Forward | DI | Yes | Bool | N/A | N/A | N/A | `1` (Triggered) | IP67 24 V NC Inductive Proximity Sensor → 24 V Opto DI (Teensy) |
| Travel Limit — Reverse | DI | Yes | Bool | N/A | N/A | N/A | `1` (Triggered) | IP67 24 V NC Inductive Proximity Sensor → 24 V Opto DI (Teensy) |
| Machine Inclination (Roll & Pitch) | Bus | Yes* | deg | -3.0 | -1.5 | 1.5 | 3.0 | Adafruit BNO085 IMU (inside enclosure) → Teensy |
| **Communications & Telemetry** | | | | | | | | |
| HLC–Teensy Comms Timeout | SW | Yes | s | N/A | N/A | 3.0 (Stale) | 10.0 (Abort) | Teensy ↔ Pi 5 Ethernet Heartbeat (`10 Hz`) |
| Teensy–VFD Modbus Timeout | SW | Yes | s | N/A | N/A | 0.5 | 1.0 | Teensy RS-485 Modbus Master (`10 Hz`, VFD internal `1 s` stop watchdog) |
| TBC Telemetry Post Interval | SW | No | s | N/A | N/A | 8.0 | 10.0 | Surface Pi 5 → TBC Server (HTTPS POST, `0.2 Hz`) |

## Notes

* **`Yes*` Criticality:** Interlocked in `PRODUCTION` mode, but eligible for deliberate open-loop `MANUAL` fallback per `CTL-04` and [Theory of Operations](theory-of-operations.md) as long as all mandatory safety channels (E-stop, motor temperature, motor current, comms, GUI) remain healthy.
* **No Discrete VFD Enable/Reset/Fault Wires:** Motor Run/Stop, Fault Reset, and Ready/Fault telemetry are handled over Isolated RS-485 Modbus RTU (backed by each VFD's `1 s` internal comm-loss stop watchdog). Hardwired safety is enforced independently via Switched 24 VDC Dual-Channel STO and the Main 480 VAC Contactor.
* **`TBD (motor)` Thresholds:** Motor current, motor temperature, and 480 VAC current limits will be finalized once the Digging and Thrust motors/VFDs are selected.
* **Unresponsive Sensor Timeout:** Per `CTL-02`, any Critical I/O channel unresponsive for `> 10 s` triggers a safety interlock.
* **Hydraulic Pressure Omitted:** Thrust uses an electric Micro-VFD rather than an earlier hydraulic concept (re-add if a thrust load cell is introduced).
