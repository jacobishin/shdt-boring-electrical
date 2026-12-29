# Power

## Scope

Power is responsible for:

*   480 VAC 3-phase main power intake and distribution
*   120 VAC support power distribution
*   24 VDC and lower-voltage DC conversion and distribution
*   branch circuit protection, grounding, and residual current monitoring
*   motor-control power hardware (VFDs and main E-stop contactor)
*   hardwired E-stop power interruption, LOTO disconnects, and 480 VAC energized status indication (stacklight)

## Current Architecture

Power receives site power (480 VAC 3-phase and two 120 VAC 20 A circuits) and distributes protected supply rails to all motors, actuators, control electronics, and computing hardware.

```text
480 VAC, 3-Phase Supply (100 kW max)
   |
   +---- Main Disconnect (LOTO) & RCM
            |
            +---- Energized Indicator (480 VAC Stacklight)
            |
            +---- Main 480 VAC E-Stop Contactor
                     |
                     +---- 3-Phase Distribution
                              |
                              +---- Branch Protection --> Digging VFD --> Digging Motor
                              |
                              +---- Branch Protection --> Thrust Micro-VFD --> Thrust Motor


120 VAC Supply (Circuit #1 — 20 A, Onboard Enclosure)
   |
   +---- Mean Well NDR-240-24 (240 W)
   |        |
   |        +---- [Fused] Unswitched 24 VDC Bus (Sensors, Safety Relay Supply, RCM, Bus Monitors)
   |        |        |
   |        |     5 VDC Buck (5 V / 3 A) --> Teensy 4.1 & 5 V Sensors
   |        |
   |        +---- [Fused] Safety Relay NO Contacts --> Switched 24 VDC Bus (Main Contactor Coil, VFD Dual-Channel STO, Bleed Coil*)
   |
   +---- Enclosure Cooling Fans (2× 120 VAC)

120 VAC Supply (Circuit #2 — 20 A, Surface Operator Station)
   |
   +---- Raspberry Pi 5 (Official USB-C PSU) + External HDMI Monitor + Network Comms
```
*\*Bleed relay coil applies if external active discharge is required after VFD models are selected (see [stored-energy.md](stored-energy.md)).*

### High-Power & Motor Control Hardware

*   480 VAC 3-phase intake, locking connectors, and parallel branch distribution for the digging and thrust drives
*   Lock-Out/Tag-Out (LOTO) main disconnect and residual current monitoring (e.g., Bender RCM420)
*   480 VAC stacklight wired directly downstream of the LOTO disconnect (upstream of the main contactor) to indicate whenever hazardous 480 VAC is energized inside the enclosure
*   Shared Main 480 VAC E-Stop Contactor feeding separate branch protection and VFDs for the digging motor and thrust motor; kept **closed** during normal pauses/mode switches and opened on E-stop, RCM trip, Critical Abort, or Controlled Shutdown

### Low-Voltage Distribution

*   120 VAC Circuit #1 feeds a **single `Mean Well NDR-240-24` (240 W; 180 W usable @ 60 °C)** split at a fused distribution terminal block into **Unswitched 24 VDC** and **Switched (Safety-Gated) 24 VDC**, plus 2× 120 VAC enclosure cooling fans
*   Switched 24 VDC routes through the Safety Relay's Normally Open contacts so the Main 480 VAC Contactor coil (fitted with a flyback diode/RC snubber) and VFD Dual-Channel STO inputs are physically de-energized on E-stop, RCM fault, or Teensy Watchdog trip while Unswitched telemetry stays alive
*   Single 24 V → 5 V / 3 A buck converter on Unswitched 24 VDC for Teensy 4.1 and 5 V sensors
*   120 VAC Circuit #2 powers the external Surface Operator Station (Raspberry Pi 5 via official USB-C adapter, external HDMI monitor, and network comms)

### Safety & E-Stop Power Interruption

*   Co-design the hardwired safety loop (`[E-Stop NC + RCM NC + Teensy Watchdog Relay NO] → Safety Relay with Hardware Reset & Contactor EDM`) so hazardous power is interrupted near the source while maintaining safe low-voltage telemetry.

## Power Budget, Motor Drives & Stored Energy

*   **Motor Drive & HV Switching ([motor-drive-and-switching.md](motor-drive-and-switching.md)):** High-level sponsorship requirements for Digging (20 HP nominal) and Thrust (1–3 HP) motors/VFDs, 480 VAC switching & hardwired STO/contactor inhibit architecture, and HV capacitor discharge summary.
*   **Power Budget ([power-budget.xlsx](power-budget.xlsx)):** 4-tab live spreadsheet (`Summary & Margins`, `480 VAC`, `120 VAC`, `24V & 5V DC`) covering 20 HP digging + 3 HP thrust (+25% margin), Option 1 480→120 V stacklight transformer, cooling fans, 24 VDC PSU, and 5 VDC logic.
    *   **NABC 100 kW Cap:** **PASS** (~37.5 kW simultaneous peak @ 150% VFD overload + 25% margin; <48 kW extreme 200% breakaway).
    *   **120 VAC 20 A Breakers:** **PASS** (Circuit #1 ~4.2 A cont / ~5.2 A peak; Circuit #2 ~2.3 A cont / ~2.7 A peak vs. 16 A NEC continuous limit).
    *   **24 VDC Thermal Derating (60 °C):** Consolidating onto a single **`NDR-240-24` (180 W usable @ 60 °C)** easily covers the ~50–65 W realistic total continuous load (~133 W even with unpruned worst-case spreadsheet allowances). *(Update `power-budget.xlsx` 24 V tab to reflect single `NDR-240-24` and remove deleted Ethernet switch / discrete VFD relay allowances.)*
*   **Stored Energy ([stored-energy.md](stored-energy.md)):** FDP Section 6 analysis of VFD DC-bus energy (~617 J nominal / ~901 J worst-case at 750 VDC), pre-procurement VFD terminal/bleed checklist, active discharge sizing (`2.0 kΩ` / `10.0 kΩ` proving `<50 V` in **≤16 s** vs. 30 s limit), contactor EDM welded-contact protection, door-mounted safe-voltage indicator, and full mechanical/non-electrical inventory.

## Open Questions

*   What are the final motor/VFD nameplate specs (HP, FLA, efficiency, DC-bus capacitance, `+DC`/`-DC` terminal availability, and native discharge time) once Mechanical/Power lock hardware?
*   What are the final Control sensor/relay datasheet currents to replace the worst-case allowances in [power-budget.xlsx](power-budget.xlsx)?
