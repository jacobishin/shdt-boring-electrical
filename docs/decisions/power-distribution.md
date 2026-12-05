# Power Distribution

## Decision

Use the competition-provided power sources as follows:

- **480 VAC, 3-phase** for both the main digging motor and the thrust motor via parallel protected branches downstream of a shared LOTO disconnect, RCM, and main E-stop contactor.
- **120 VAC (Circuit #1, 20 A)** for machine control (`24 VDC` supplies) and enclosure cooling fans. **Circuit #2 (20 A)** powers the external Operator Station (Raspberry Pi 5 via official USB-C adapter, external HDMI monitor, and network comms).
- **24 VDC** uses two isolated supplies: the team's existing **`Mean Well EDR-120-24`** (120 W) for the **Unswitched** bus (Teensy 4.1, sensors, safety relay, ground-fault monitor) and a **`Mean Well NDR-240-24`** (240 W) routed through the Safety Relay NO contacts for the **Switched** bus (E-stop-gated contactor coil, VFD control/inhibit inputs, and bleed relay).

Current high-level architecture:
```text
480 VAC, 3-Phase
  |
  +--> LOTO / RCM / Main E-Stop Contactor
         |
         +--> Digging VFD --> Digging Motor
         +--> Thrust Micro-VFD --> Thrust Motor

120 VAC (Circuit #1 — 20 A)
  |
  +--> EDR-120-24 (120 W) --> Unswitched 24 VDC (Teensy, Sensors, Safety Relay, RCM, 5V Buck)
  +--> NDR-240-24 (240 W) --> Safety Relay NO --> Switched 24 VDC (Contactor Coil, VFD DI, Bleed Relay)
  +--> Enclosure Cooling Fans (2x 120 VAC)

120 VAC (Circuit #2 — 20 A, External Operator Station)
  |
  +--> Raspberry Pi 5 (USB-C PSU) + External HDMI Monitor + Network Comms
```

## Why

- Keeps both VFDs on the 480 VAC 3-phase bus (well within the 100 kW limit) and avoids running a VFD on TBC's GFCI-protected 120 VAC circuits, reducing nuisance-trip risk.
- Shares one upstream LOTO disconnect, RCM, and main E-stop contactor across all high-power hazardous motion.
- Pairing the existing `EDR-120-24` (Unswitched, ~85 W peak vs. 90 W @ 60 °C) with an `NDR-240-24` (Switched, ~101 W peak vs. 180 W @ 60 °C) reuses on-hand hardware, meets 60 °C thermal derating on both rails, and isolates control logic from main contactor pull-in transients.
- Powering the external Raspberry Pi 5 from 120 VAC Circuit #2 next to the monitor removes ~29 W from Unswitched 24 VDC and eliminates a separate 5 V / 5 A buck converter.

## Notes
- Exact VFD models, branch breaker ratings, and 24 V branch protection are still TBD.
- Detailed safety-circuit timing and capacitor discharge implementation will be defined during detailed design.