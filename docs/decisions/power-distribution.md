# Power Distribution

## Decision

Use the competition-provided power sources as follows:

- **480 VAC, 3-phase** for both the main digging motor and the thrust motor via parallel protected branches downstream of a shared LOTO disconnect, RCM, and main E-stop contactor.
- **120 VAC (one 20 A circuit)** for machine control power (`24 VDC` conversion). The second TBC 120 VAC circuit is left spare for external convenience loads (e.g., Operator Station laptop).
- **24 VDC** is generated from 120 VAC using a 240–480 W supply (upgraded from `EDR-120-24`) and split into an **Unswitched** bus (control/telemetry) and a **Switched** bus (E-stop-gated coils, VFD STO permits, and actuators).

Current high-level architecture:
```text
480 VAC, 3-Phase
  |
  +--> LOTO / RCM / Main E-Stop Contactor
         |
         +--> Digging VFD --> Digging Motor
         +--> Thrust Micro-VFD --> Thrust Motor

120 VAC (Single 20 A Circuit)
  |
  +--> 24 VDC PSU (240-480 W)
         |
         +--> Unswitched 24 VDC (Control, Sensors, Telemetry, 5V Logic)
         +--> Switched 24 VDC (E-Stop Gated Coils, STO, Actuators)
```

## Why

- Keeps both VFDs on the 480 VAC 3-phase bus (well within the 100 kW limit) and avoids running a VFD on TBC's GFCI-protected 120 VAC circuits, reducing nuisance-trip risk.
- Shares one upstream LOTO disconnect, RCM, and main E-stop contactor across all high-power hazardous motion.
- Upgrading the 24 VDC supply from 120 W to 240–480 W provides headroom for high-ambient thermal derating and main contactor coil pull-in without browning out control logic.
- Splitting 24 VDC into unswitched and switched rails keeps telemetry alive during an E-stop while guaranteeing actuators and contactor coils are physically de-energized.

## Notes
- Exact VFD models, branch breaker ratings, and 24 V branch protection are still TBD.
- Detailed safety-circuit timing and capacitor discharge implementation will be defined during detailed design.