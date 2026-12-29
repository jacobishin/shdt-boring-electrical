# Power Distribution

## Decision

Use the competition-provided power sources as follows:

- **480 VAC, 3-phase** for both the main digging motor and the thrust motor via parallel protected branches downstream of a shared LOTO disconnect, RCM, and main E-stop contactor.
- **120 VAC (Circuit #1, 20 A)** for machine control (`24 VDC` supply) and enclosure cooling fans. **Circuit #2 (20 A)** powers the external Operator Station (Raspberry Pi 5 via official USB-C adapter, external HDMI monitor, and network comms).
- **24 VDC** uses a **single `Mean Well NDR-240-24`** (240 W; 180 W usable @ 60 °C) split after 24 VDC via separate fused terminal blocks (`WSI 6` + bridged `WDU 2.5`) into:
  - **Unswitched 24 VDC** (Teensy 4.1 via 5 V buck, sensors, Safety Relay supply, bus monitors) — stays live during E-stop.
  - **Switched 24 VDC** routed through the Safety Relay NO contacts (Main 480 V Contactor coil, VFD Dual-Channel STO, and bleed relay coil) — physically cut on E-stop, RCM trip, or Teensy Watchdog trip.
  - The team's existing `Mean Well EDR-120-24` is kept as a bench-testing / spare PSU.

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
  +--> Mean Well NDR-240-24 (240 W)
  |      +--> [Fused] Unswitched 24 VDC (Teensy/5V Buck, Sensors, Safety Relay Supply)
  |      +--> [Fused] Safety Relay NO --> Switched 24 VDC (Contactor Coil, VFD STO, Bleed Coil)
  +--> Enclosure Cooling Fans (2x 120 VAC)

120 VAC (Circuit #2 — 20 A, External Operator Station)
  |
  +--> Raspberry Pi 5 (USB-C PSU) + External HDMI Monitor + Network Comms
```

## Why

- Keeps both VFDs on the 480 VAC 3-phase bus (well within the 100 kW limit) and avoids running a VFD on TBC's GFCI-protected 120 VAC circuits, reducing nuisance-trip risk.
- Shares one upstream LOTO disconnect, RCM, and main E-stop contactor across all high-power hazardous motion.
- Consolidating onto a single `NDR-240-24` (180 W usable @ 60 °C) simplifies 120 VAC wiring, saves DIN-rail space, shares a single 0 V reference for sensors and safety feedback, comfortably covers both branches with thermal margin, and leaves the on-hand `EDR-120-24` free as a bench/spare PSU.
- Powering the external Raspberry Pi 5 from 120 VAC Circuit #2 next to the monitor removes ~29 W from Unswitched 24 VDC and eliminates a separate 5 V / 5 A buck converter.

## Notes
- Exact VFD models, branch breaker ratings, and 24 V branch fuse ratings will be finalized once motors and VFDs are locked in.
- Detailed safety-circuit timing and capacitor discharge implementation are documented in [stored-energy.md](../power/stored-energy.md) and [motor-drive-and-switching.md](../power/motor-drive-and-switching.md).