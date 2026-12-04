# Inter-Controller & Field Communications Decision

## Decision

* **Surface Station:** Put the **Raspberry Pi 5 at the surface** with a directly plugged-in monitor, keyboard, and mouse (powered by the spare surface 120 VAC circuit). No separate operator laptop or Ethernet switch is needed.
* **Pi 5 ↔ Teensy 4.1:** Connect directly with one **shielded Ethernet cable** using **TCP** and **plain JSON text messages** (10 times per second). USB is only used on the bench for flashing code.
* **Teensy 4.1 ↔ VFDs:** Use **RS-485 (Modbus)** for speed commands and motor telemetry, plus **24 V enable/fault wires** and **hardwired Safe Torque Off (STO)** from the safety relay.
* **Off-Machine Logging:** Save all sensor and event logs to **SQLite / CSV files on the Surface Pi 5**.

## Why

* **Surface Pi 5 + Monitor:** Removes a second computer and an Ethernet switch. Because the Pi runs on surface power, it stays on if the machine loses power, so the GUI can warn the operator and reconnect on reboot (NABC §10.i). Logs saved on the Pi are already off-machine.
* **Ethernet + TCP (over USB, UDP, RS-485, or CAN):** Both controllers support Ethernet natively, Ethernet has built-in electrical isolation against 480 V motor noise, uses latching connectors, and TCP guarantees commands arrive in order.
* **JSON text (over custom binary):** Easy to read and debug, matches last year's code (`main.c` / `gui.py`), and is plenty fast over Ethernet.
* **Modbus RS-485 for VFDs (over analog 0–10 V):** One shielded cable runs to both VFDs and gives us speed control plus motor current and fault codes without needing extra analog converter boards.
* **SQLite / CSV logs (over a full database server):** Simple to set up, zero extra servers to maintain on Dig Day, and easy to open or plot for debugging.

## Notes

* Full message list, timeouts, TBC JSON format, and BOM parts are in [icd.md](../software/icd.md).
* Exact VFD Modbus register numbers will be filled in once the VFD models are finalized.
