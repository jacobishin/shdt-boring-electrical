# Sensors & Signal Conditioning

Sensor requirements, candidate technologies, and selection notes for the Control subsystem.

**Related:** [Master I/O List](../io-list.md) · [Control Subsystem](README.md) · [Requirements (CTL-01 / CTL-02)](../requirements.md) · [Safety Interlocks](../decisions/safety-interlocks.md)

---

## Competition Requirements

* Telemetry reporting rate: `>= 0.1 Hz`
* All Critical I/O must be actively monitored and interlocked (`> 10 s` unresponsive timeout per `CTL-02`)

### Measured Values

* **Drill RPM:** Monitors cutterhead rotational speed
* **Drill Depth:** Measures digging progress and current depth *(feed speed can be derived from drill depth rather than directly measured)*
* **Motor Current (Digging & Thrust):** Monitors current drawn by both motors
* **Motor Temperature (Digging & Thrust):** Detects motor temperature and overheating on both motors
* **Machine Inclination & Orientation:** Measures deviation from initial inclination (`roll` & `pitch`); TBC telemetry also includes `heading` *(TBD whether fixed from launch alignment or actively measured)*
* **Travel Limits:** Detects forward and reverse end-of-travel positions
* **Power & Voltage Rails:** Monitors 480 VAC 3-phase voltage/current/active power (100 kW cap), 120 VAC circuit voltage, and Unswitched 24 VDC / Switched 24 VDC / 5 VDC bus voltages

## Preliminary Sensor Decisions

### Drill RPM
* **IP67 24 V inductive proximity sensor *(Selected)*:** Non-contact counting of shaft bolts or gear teeth; rugged in mud/vibration, cheaper than a shaft encoder, and shares the same sensor family as the travel limits.
* **Rotary encoder:** Tracks RPM directly with high resolution and accuracy; more expensive.
* **Hall effect sensor:** Tracks a permanent magnet to measure RPM (can also measure angular position). Requires mechanical protection and cannot be left exposed. Won't provide exact degree of rotation, though that may not be required; less expensive.

### Drill Depth
* **Draw-wire (string pot) encoder (IP65/IP67, absolute) *(Selected)*:** Rugged, easy to mount without tight air-gap alignment, unaffected by ferrous debris, and retains absolute position across power loss (`CTL-03`). *(Output: 4–20 mA or 0–10 V into conditioned Teensy ADC; confirm stroke length with Mechanical.)*

### Motor Current
* **Motor-drive current telemetry (VFD Modbus) *(Selected)*:** Since the cutterhead and thrust motors use VFDs, a separate current transducer may not be required.
* **Hall-effect current transducer:** Measures AC/DC current via magnetic field if independent measurement is desired.

### Motor Temperature
* **PT100 / PT1000 RTD *(Selected — PT1000)*:** High accuracy, stable, and nearly linear response curve; more expensive than NTC thermistors.
* **NTC thermistor:** Fits the temperature range and is more affordable, but has a non-linear response curve.

### Machine Inclination
* **6-axis / 9-DOF Sensor-Fusion IMU — `Adafruit BNO085` *(Selected)*:** Hardware sensor-fusion dynamic IMU mounted inside the main electrical enclosure on vibration-isolating grommets (avoids long I2C runs near 480 V wiring while keeping cost low; inclination is eligible for `MANUAL` fallback per `CTL-04`).
* **Dynamic industrial 2-axis inclinometer:** High accuracy and IP67 external mounting, but significantly more expensive.

### Travel Limits
* **Inductive proximity sensor (IP67, 24 V NC) *(Selected)*:** Non-contact metal target detection; resistant to debris and vibration, but short sensing range. *(Specify Normally Closed / NC so a wire break fails safe.)*
* **Mechanical limit switch:** Activates when a physical position is reached; could potentially be used for hardwired E-stop safety instead.

### Power & Voltage Rails
* **480 VAC 3-Phase Voltage / Current / Active Power *(Selected)*:** Dedicated DIN-rail 3-phase Modbus power meter + CTs *(captures total machine intake against the 100 kW NABC cap; Order 2 once 480 V branch sizing is finalized)*.
* **120 VAC Circuit Voltage *(Optional / Deferred)*:** Miniature UL-recognized 120 VAC → 6 VAC PCB isolation transformer + rectifier/divider *(keeps galvanic isolation at low cost; currently `Required Qty = 0` on BOM because `EDR-120-24`/`NDR-240-24` regulate down to 85 VAC and a 120 VAC loss immediately drops the machine to `POWER_OFF`, flagged by the Surface Pi 5)*.
* **24 VDC (Unswitched & Switched) & 5 VDC Rails *(Selected)*:** Precision resistor voltage dividers with RC filtering and TVS/clamp protection into Teensy 4.1 ADC pins.

---

## Sensor Summary

| Reading | Sensor / Method | Extra Sensor or Built-In |
| :--- | :--- | :--- |
| Drill RPM | IP67 24 V inductive proximity sensor | Extra sensor |
| Drill Depth | Draw-wire encoder | Extra sensor |
| Feed / Thrust Speed | Derived from Drill Depth | Derived |
| Motor Current | VFD Modbus telemetry | Built into VFDs |
| Motor Temperature | PT1000 RTD | Extra sensor |
| Machine Inclination | Adafruit BNO085 9-DOF IMU | Extra sensor |
| Travel Limits | IP67 24 V NC inductive proximity sensors | Extra sensors |
| 480 VAC Voltage, Current & Active Power | DIN-rail 3-phase Modbus power meter + CTs | Extra meter |
| 120 VAC Circuit Voltage | Miniature 120 VAC to 6 VAC isolation transformer | Optional / Deferred |
| 24 VDC & 5 VDC Rails | Resistor voltage dividers + RC/TVS protection | Passive circuit |

---

## Open Sensor Work

* Lock in final sensor part numbers (for Order 1 vs. Order 2)
* Define Teensy 4.1 I/O pin allocation, signal-conditioning, and protection circuits for each sensor
* Define physical encoder/depth homing procedure after power loss (to feed `HOMING_SYNC`)
