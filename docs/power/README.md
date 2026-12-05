# Power

## Scope

Power is responsible for:

*   480 VAC 3-phase main power intake and distribution
*   120 VAC support power distribution
*   24 VDC and lower-voltage DC conversion and distribution
*   branch circuit protection, grounding, and residual current monitoring
*   motor-control power hardware (VFDs, soft starters, contactors)
*   hardwired E-stop power interruption, LOTO disconnects, and 480 VAC energized status indication (stacklight)

## Current Architecture

Power receives site power (480 VAC 3-phase and two 120 VAC 20 A circuits) and distributes protected supply rails to all motors, actuators, control electronics, and computing hardware.

```text
480 VAC, 3-Phase Supply (100 kW max)
   |
   +---- Main Disconnect (LOTO) & RCM
            |
            +---- Energized Indicator (Stacklight)
            |
            +---- Main E-Stop Contactor
                     |
                     +---- 3-Phase Distribution
                              |
                              +---- Branch Protection --> Digging VFD --> Digging Motor
                              |
                              +---- Branch Protection --> Thrust Micro-VFD --> Thrust Motor


120 VAC Supply (Circuit #1 — 20 A)
   |
   +---- Mean Well EDR-120-24 (120 W) --> Unswitched 24 VDC Bus (Teensy, Sensors, Safety Relay, RCM)
   |                                         |
   |                                      5 VDC Buck (5 V / 3 A) --> Teensy 4.1 & 5 V Sensors
   |
   +---- Mean Well NDR-240-24 (240 W) --> Safety Relay NO Contacts --> Switched 24 VDC Bus (Contactor Coil, VFD DI, Bleed Relay)
   |
   +---- Enclosure Cooling Fans (2× 120 VAC)

120 VAC Supply (Circuit #2 — 20 A, External Operator Station)
   |
   +---- Raspberry Pi 5 (Official USB-C PSU) + External HDMI Monitor + Network Comms
```

### High-Power & Motor Control Hardware

*   480 VAC 3-phase intake, locking connectors, and parallel branch distribution for the digging and thrust drives
*   Lock Out Tag Out (LOTO) main disconnect and residual current monitoring (e.g., Bender RCM420)
*   480 VAC stacklight wired downstream of the LOTO disconnect to indicate when the machine is energized
*   Shared main E-stop contactor feeding separate branch protection and VFDs for the digging motor and thrust motor

### Low-Voltage Distribution

*   120 VAC Circuit #1 feeds two isolated 24 VDC supplies — existing **`Mean Well EDR-120-24`** (120 W) for **Unswitched 24 VDC** and **`Mean Well NDR-240-24`** (240 W) for **Switched 24 VDC** — plus 2× 120 VAC enclosure cooling fans
*   Switched 24 VDC routes through the Safety Relay's Normally Open contacts so contactor coils and VFD inhibit inputs are physically de-energized on E-stop while Unswitched telemetry stays alive
*   Single 24 V → 5 V / 3 A buck converter on Unswitched 24 VDC for Teensy 4.1 and 5 V sensors
*   120 VAC Circuit #2 powers the external Operator Station (Raspberry Pi 5 via official USB-C adapter, external HDMI monitor, and network comms)

### Safety & E-Stop Power Interruption

*   Design the physical E-stop circuit, safety relay wiring, and motor-inhibit/contactor coil connections so hazardous power is interrupted near the source while maintaining safe low-voltage telemetry.

## Power Budget & Stored Energy

*   **Power Budget ([power-budget.xlsx](power-budget.xlsx)):** 4-tab live spreadsheet (`Summary & Margins`, `480 VAC`, `120 VAC`, `24V & 5V DC`) covering 20 HP digging + 3 HP thrust (+25% margin), Option 1 480→120 V stacklight transformer, cooling fans, dual 24 VDC PSUs, and 5 VDC logic.
    *   **NABC 100 kW Cap:** **PASS** (~37.5 kW simultaneous peak @ 150% VFD overload + 25% margin; <48 kW extreme 200% breakaway).
    *   **120 VAC 20 A Breakers:** **PASS** (Circuit #1 ~4.2 A cont / ~5.2 A peak; Circuit #2 ~2.3 A cont / ~2.7 A peak vs. 16 A NEC continuous limit).
    *   **24 VDC Thermal Derating (60 °C):** Unswitched `EDR-120-24` (90 W @ 60 °C) carries ~80.6 W cont / ~85.0 W peak (**PASS**); Switched `NDR-240-24` (180 W @ 60 °C) carries ~52.8 W cont / ~100.8 W peak (**PASS**).
*   **Stored Energy ([stored-energy.md](stored-energy.md)):** FDP Section 6 analysis of VFD DC-bus energy (~617 J nominal / ~901 J worst-case at 750 VDC), fail-safe NC 1000 VDC bleed relays + pulse-rated resistors (`2.0 kΩ` / `10.0 kΩ`) proving `<50 V` in **≤16 s** (vs. 30 s limit), door-mounted safe-voltage indicator, and full mechanical/non-electrical inventory.

## Open Questions

*   What are the final motor/VFD nameplate specs (HP, FLA, efficiency, DC-bus capacitance) once Mechanical/Power lock hardware?
*   What are the final Control sensor/relay datasheet currents to replace the worst-case allowances in [power-budget.xlsx](power-budget.xlsx)?