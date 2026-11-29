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


120 VAC Supply (1 of 2 TBC 20 A Circuits)
   |
24 VDC Power Supply (240-480 W)
   |
   +---- Unswitched 24 VDC Bus (Control, Sensors & Telemetry Electronics)
   |        |
   |     5 VDC Conversion (Low-Voltage Logic)
   |
   +---- Switched 24 VDC Bus (E-Stop Gated Contactor Coils, VFD STO & Actuators)
```

### High-Power & Motor Control Hardware

*   480 VAC 3-phase intake, locking connectors, and parallel branch distribution for the digging and thrust drives
*   Lock Out Tag Out (LOTO) main disconnect and residual current monitoring (e.g., Bender RCM420)
*   480 VAC stacklight wired downstream of the LOTO disconnect to indicate when the machine is energized
*   Shared main E-stop contactor feeding separate branch protection and VFDs for the digging motor and thrust motor

### Low-Voltage Distribution

*   120 VAC (single 20 A circuit) to 24 VDC power supply (240–480 W class, e.g., NDR-240-24 / NDR-480-24) and distribution
*   Separation of unswitched 24 VDC control/telemetry bus (remains active during E-stop) and switched 24 VDC coil/actuator bus (physically interrupted during E-stop)
*   DC/DC conversion (5 VDC) for low-level and high-level logic hardware
*   Second TBC 120 VAC circuit left spare for external convenience loads (e.g., Operator Station laptop)

### Safety & E-Stop Power Interruption (Joint with Control)

*   Power and Control co-design the physical E-stop circuit, safety relay wiring, and motor-inhibit/contactor coil connections so hazardous power is interrupted near the source while maintaining safe low-voltage telemetry.

## Open Questions

*   What is the peak and continuous current draw of the main drive motor under load?
*   Will the main motor use a VFD, soft starter, or across-the-line contactor?
*   What enclosure cooling is required to keep power electronics below maximum operating temperatures?
*   How are the separate 24 VDC control and peripheral buses isolated during an E-stop event?