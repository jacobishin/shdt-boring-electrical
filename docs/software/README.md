# Software

## Scope

Software is responsible for:

*   high-level computer software (on Raspberry Pi)
*   communication link with the low-level controller (co-defined with Control)
*   operator interface (Operator GUI and Telemetry GUI)
*   competition server telemetry reporting (0.1 Hz HTTP POST JSON payload)
*   external datastore logging
*   networking and link monitoring

## Current Architecture

The machine uses two control layers, with the Raspberry Pi 5 located at the **Surface Operator Station** (connected directly to a monitor, keyboard, and mouse) and wired to the onboard Teensy 4.1 over a single shielded Ethernet cable.

```text
Surface Monitor / Keyboard (GUI)
              |
              v
High-Level Computer (Software - Surface Raspberry Pi 5)
              |  (Shielded Ethernet — TCP + JSON)
              v
Low-Level Controller (Control - Onboard Teensy 4.1)
              |
              v
           Machine
```

### High-Level Computer

The high-level computer is a **Raspberry Pi 5** at the Surface Operator Station (powered from the spare surface 120 VAC circuit so it remains online during machine power loss). Responsibilities include:

*   running the Operator & Telemetry GUI directly on the surface monitor (`10 Hz` display refresh), tracking link/lifecycle state (`SW_OFFLINE`, `SW_DISCONNECTED`, `SW_CONNECTED`, `SW_SHUTTING_DOWN`) and dynamically enabling/disabling controls directly from the Teensy's reported PackML state
*   monitoring the Ethernet link to the Teensy 4.1 (`SW_DISCONNECTED` stale-data flag `> 3 s`, Global Abort `> 10 s`)
*   sending `0.2 Hz` nominal (`≥ 0.1 Hz` required) JSON HTTPS POST telemetry to the TBC competition server
*   logging all Master I/O List parameters off-machine to **SQLite / CSV files** on the Surface Pi 5
*   sending PackML state commands, Unit Mode switches, manual setpoints, and TBC-approved interlock-override requests to the low-level controller

### Interface with Low-Level Controller & Network Architecture

Control implements the firmware on the onboard low-level controller (**Teensy 4.1**). The design rationale and full interface specification are documented in:

*   [Inter-Controller & Field Communications Decision](../decisions/inter-controller-comms.md) — trade-offs and rationale for Surface Pi 5 + Monitor, Ethernet + TCP + JSON, Modbus RTU VFDs, and SQLite/CSV logging.
*   [Interface Control Document (ICD)](icd.md) — direct shielded Ethernet (TCP + newline-delimited JSON), `10 Hz` bidirectional heartbeat/telemetry, `> 10.0 s` Local/Global Abort, TBC JSON schema, and comms BOM.

## Active Design Work

*   implement the Pi 5 TCP client, link watchdog, and newline-delimited JSON parser per [icd.md](icd.md)
*   implement the Operator & Telemetry GUI (Critical I/O displays, alarm/warn indicators, interlock status, TBC-approved interlock disable mechanism, manual fallback controls, stale-data and power-loss banners)
*   implement the `0.2 Hz` TBC server HTTP POST JSON forwarder and SQLite/CSV logger
*   validate reconnect, stale-data flagging (`> 3.0 s`), and Global Abort (`> 10.0 s`) behavior with Control

## Open Questions

*   What information should the operator see on the primary GUI tab vs. specialized diagnostic tabs?
*   What exact visual layout and alert hierarchy should the GUI use for stale-data, surface network loss, and machine power-loss notifications?
*   What exact TBC server endpoint URL, authentication header format, and Stateplane coordinate transform parameters will be provided for Competition Week?

## Extra Note

Control owns the low-level controller hardware and firmware, enforcing real-time state transitions and hardware interlocks. Software owns the high-level computer, operator GUI, data logging, and external networking.

So for example:

*   Control detects a sensor failure on the Teensy 4.1, triggers a local interlock/safe state in firmware, and reports the fault status over the serial/network link.
*   Software receives the fault report on the Raspberry Pi, logs the event to the external datastore, highlights the alarm/interlock on the Operator GUI, and provides the interface for operator recovery or TBC-approved override.