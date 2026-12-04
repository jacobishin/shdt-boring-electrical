# Inter-Controller & Field Communications Decision

## Decision

1. **Surface Station:** Place the **Raspberry Pi 5 at the Surface Operator Station** with a directly connected monitor, keyboard, and mouse (powered by the spare surface 120 VAC circuit). No separate operator laptop or onboard Ethernet switch is needed.
2. **Raspberry Pi 5 ↔ Teensy 4.1:** Connect directly over a **shielded Ethernet cable (TCP + newline-delimited JSON)** using the Teensy 4.1's native Ethernet port. Micro-USB is kept strictly for bench flashing and debugging.
3. **Teensy 4.1 ↔ Digging & Thrust VFDs:** Use **Modbus RTU over Isolated RS-485** for speed/direction commands and drive telemetry, paired with **24 V opto-isolated discrete Enable/Fault** signals and **hardwired Switched 24 V STO** from the safety relay.
4. **External Datastore (NABC §10.d):** Log all Master I/O List channels to **SQLite / CSV files on the Surface Pi 5** (off-machine storage, easy to view and plot for debugging).

## Why

### Surface Pi 5 + Monitor vs. Onboard Pi 5 + Operator Laptop
* Eliminates a second computer, the WebSocket/HTTPS server layer, and an onboard Ethernet switch — only one shielded Ethernet cable runs between the surface and the machine.
* Because the Pi 5 runs on surface power, it **stays on if the machine loses power**, allowing the GUI to immediately warn the operator and auto-reconnect when the Teensy reboots (NABC §10.i).
* Telemetry logs saved on the Pi are already stored off-machine on the surface.

### Ethernet + TCP + JSON vs. Alternatives (Pi 5 ↔ Teensy 4.1)
* **Ethernet + TCP (Selected):** Native on both controllers, galvanically isolated via Ethernet magnetics (resistant to 480 VAC VFD EMI), uses latching RJ45 connectors, and guarantees ordered delivery for state commands.
* **Newline-Delimited JSON (Selected):** Human-readable, easy to debug, matches existing repo code (`main.c` / `gui.py`), and uses minimal bandwidth at 10 Hz over Ethernet.
* **UDP (Rejected):** Requires custom retry logic for critical state commands.
* **USB Serial (Rejected):** No galvanic isolation, fragile Micro-USB connector under vibration, and port re-enumeration risk on brownouts.
* **RS-485 / CAN (Rejected):** Needs extra adapter hardware on the Pi 5 and adds protocol complexity compared to native Ethernet.

### Modbus RTU (RS-485) vs. Analog for VFDs
* **Modbus RTU over Isolated RS-485 (Selected):** One shielded cable reaches both VFDs and provides speed/direction control plus rich drive telemetry (motor current, frequency/RPM, DC bus voltage, fault codes) and an internal VFD comm-loss stop watchdog.
* **Pure Analog 0–10 V / 4–20 mA (Rejected):** Requires extra 3.3 V-to-analog conditioning boards per VFD and only returns a basic fault bit.

### SQLite / CSV vs. Full Database Stack
* **SQLite / CSV (Selected):** Simplest setup with no extra database server to maintain on Dig Day, while remaining easy to open, filter, and plot for debugging or TBC inspection.

## Notes

* Full message definitions, comm-loss timeouts, TBC JSON schema, and communication BOM items are in [Interface Control Document (ICD)](../software/icd.md).
* Exact VFD Modbus register addresses will be added once the Digging VFD and Thrust Micro-VFD models are finalized.
