# Electrical System Architecture

## 1. Purpose

This document describes the high-level electrical architecture of the boring machine design. It defines the three main electrical subsystems and their areas of responsibility. Detailed work is in subsystem documents.

## 2. System Overview

The electrical system is divided into three subsystems:

* **Control** manages the machine's physical inputs and outputs, processes sensor information, implements low-level controller firmware, and coordinates machine operation.
* **Power** supplies and distributes electrical energy to the machine's equipment and electrical systems, and provides hardwired power-disconnect and motor-inhibit switching.
* **Software** provides the high-level computer software, operator interface, communication, monitoring, data logging, and external telemetry functions.

```text
             Operator Interface
                     |
                 Software
                     |
              High-Level Commands
                     |
                  Control
                     |
          Machine Inputs and Outputs
                     |
                   Power
                     |
             Motors and Equipment
```

## 3. Power Architecture

The machine uses multiple voltage levels to supply its electrical equipment. The current plan for power architecture is:

| Voltage | Primary Purpose |
| ------ | ------ |
| 480 VAC, 3-phase | Main high-power motor supply |
| 120 VAC | Supporting electrical, control, and surface station power |
| 24 VDC | Main control, safety-loop, and instrumentation supply |
| 5 VDC | Low-voltage logic electronics (Teensy 4.1 & 5 V sensors) |

The general power distribution structure is:

```text
480 VAC, 3-Phase
       |
LOTO Disconnect / RCM
       |
       +---- 480 VAC Energized Stacklight
       |
       +---- Main 480 VAC E-Stop Contactor
                |
                +---- Digging VFD ----> Digging Motor
                |
                +---- Thrust Micro-VFD ----> Thrust Motor


120 VAC (Circuit #1 — 20 A, Onboard Enclosure)
   |
   +---- Mean Well NDR-240-24 (240 W)
   |        |
   |        +---- [Fused] Unswitched 24 VDC (Sensors, RCM, Safety Relay Supply)
   |        |        |
   |        |     5 VDC Buck (5 V / 3 A) --> Teensy 4.1 & 5 V Sensors
   |        |
   |        +---- [Fused] Safety Relay NO --> Switched 24 VDC (480V Contactor Coil, VFD STO, Bleed Coil*)
   |
   +---- Enclosure Cooling Fans (2x 120 VAC)

120 VAC (Circuit #2 — 20 A, Surface Operator Station)
   |
   +---- Raspberry Pi 5 (USB-C PSU) + External HDMI Monitor + Network Comms
```

## 4. Subsystem Responsibilities

### 4.1 Control

The Control subsystem manages the machine's physical hardware and coordinates its operation. Essentially, it is responsible for translating high-level commands into machine-level actions. The central processing unit is a Teensy 4.1 microcontroller.

Its responsibilities include:

*   Developing and running the low-level controller firmware on the Teensy 4.1.
*   Defining and executing machine state logic, safety interlocks, and local fault responses (including tripping the hardware safety loop via the Teensy Watchdog Relay).
*   Interfacing with sensors and motor drives (Isolated RS-485 Modbus RTU).
*   Co-designing the hardwired E-stop safety relay and motor-inhibit interface with Power.

More information in [control](control/README.md).

### 4.2 Power

The Power subsystem supplies, converts, and protects electrical power across all machine voltage levels.

Its responsibilities include:

*   Managing 480 VAC 3-phase, 120 VAC, 24 VDC, and lower-voltage DC distribution.
*   Providing branch protection, grounding, and lock-out/tag-out (LOTO) disconnect hardware.
*   Housing and wiring high-power motor-control hardware (VFDs and Main 480 VAC Contactor) and energized status indication (480 VAC stacklight).
*   Co-designing the physical E-stop power-interruption and motor-inhibit circuit with Control.

More information in [power](power/README.md).

### 4.3 Software

The Software subsystem provides the high-level software functions required to operate and monitor the machine. It runs on a Surface Raspberry Pi 5 powered independently from 120 VAC Circuit #2.

Its responsibilities include:

*   Providing the graphical user interface (GUI):
    *   Displaying machine measurements, alarm/warn bounds, and interlock status information.
*   Allowing operators to interact with the machine.
*   Sending high-level operating commands to the Teensy 4.1 over shielded Ethernet.
*   Handling communication between the ECUs and the competition telemetry server.
*   Logging machine data off-machine to SQLite/CSV and reporting faults.
*   Software-based controlled shutdown requests.

More information in [software](software/README.md).

## 5. Safety

Safety is a responsibility and consideration of all three subsystems. The safety responsibilities of each subsystem are documented below:

| Subsystem | Safety Responsibilities |
| ------ | ------ |
| Control | Monitors machine conditions, processes safety inputs, enforces low-level firmware interlocks, and trips the hardware safety loop via its Watchdog Relay on critical fault or >10 s comm loss. |
| Power | Provides electrical protection, energized status indication (480 V stacklight), and hardwired E-stop/RCM interruption of hazardous power via the Safety Relay, Main 480 V Contactor, and VFD STO. |
| Software | Displays warnings, stale data, and faults, monitors communication links, triggers Global Abort on >10 s comm loss, and provides GUI-based shutdown and TBC-approved interlock-override requests. |

The machine has two manual emergency stops: a GUI-based Abort/E-stop command (which trips the Teensy Watchdog Relay into the hardware safety loop) and a large physical latching NC E-stop button at the Operator Station that interrupts hazardous power independently of all software.

## 6. Subsystem Interfaces

The table below documents interfaces between subsystems.

| Interface | Description |
| ------ | ------ |
| Control → Software | Sends machine measurements, PackML state, operating status, and fault information (10 Hz TCP/JSON over shielded Ethernet). |
| Control ↔ Machine Equipment | Interfaces with sensors and commands Digging/Thrust VFDs over Isolated RS-485 Modbus RTU (with 1 s VFD watchdog). |
| Control ↔ Power | Co-manages the hardwired safety loop (`E-Stop NC + RCM NC + Teensy Watchdog Relay NO → Safety Relay → 480V Contactor & VFD Dual-Channel STO`) and reads Safety Relay / Contactor EDM status. |
| Power → Control | Supplies Unswitched 24 VDC (and 5 VDC buck) to control hardware and sensors. |
| Power → Software | Supplies 120 VAC Circuit #2 to the Surface Operator Station (Raspberry Pi 5 & monitor). |
| Power → Machine Equipment | Supplies 480 VAC 3-phase power to VFDs and motors. |
| Software → Control | Sends high-level PackML commands, Unit Mode switches, manual setpoints, heartbeats, and shutdown requests. |

## 7. Open Design Questions

The following items require further investigation and development:

*   Final Digging and Thrust VFD/motor selection (including DC-bus terminal availability and native bleed time).
*   Detailed 480 VAC branch protection and 24 VDC fuse sizing.
*   Sensor pin allocation and signal-conditioning schematics.
*   Detailed Safety Relay (e.g., PSR-MC20) schematic with E-stop, RCM, Teensy Watchdog Relay, and Main Contactor EDM.
*   Verification of subsystem interfaces and system-level operation.

## 8. Related Documentation

*   [Theory of Operations](theory-of-operations.md)
*   [Requirements Documentation](requirements.md)
*   [Architecture Simplification & Audit Decision](decisions/architecture-simplification-audit.md)
*   [Power Distribution Decision](decisions/power-distribution.md)
*   [Control Subsystem Documentation](control/README.md)
*   [Power Subsystem Documentation](power/README.md)
*   [Software Subsystem Documentation](software/README.md)
*   [Interface Control Document (ICD)](software/icd.md)
*   [Master I/O List](io-list.md)

## Controller Architecture

The baseline architecture centers on a Surface Raspberry Pi 5 running the Software subsystem, connected over shielded Ethernet (TCP + JSON) to an onboard Teensy 4.1 microcontroller that manages low-level control firmware, sensors, local interlocks, and VFD Modbus control. Site power consists of 480 VAC 3-phase (60 Hz, 100 kW max) and two 120 VAC 20 A circuits, with JSON telemetry reported to the TBC competition server.

## ECUs

| Role | Hardware | Owner | Responsibilities |
| :--- | :--- | :--- | :--- |
| High-Level Computer | Surface Raspberry Pi 5 | Software | Hosts the GUI, logs all I/O data off-machine (SQLite/CSV), sends JSON telemetry to the TBC server, sends commands, and sends heartbeats. |
| Low-Level Controller | Onboard Teensy 4.1 | Control | Runs PackML firmware, reads/conditions sensors, enforces safety bounds, commands VFDs over Isolated RS-485 Modbus, and drives the Watchdog Relay into the safety loop. |
| Hardwired Safety Relay | 24 VDC Safety Relay Module (e.g., PSR-MC20) | Power & Control | Monitors physical E-stop NC, RCM NC, Teensy Watchdog Relay NO, and Contactor EDM; cuts Switched 24 VDC to Main 480 V Contactor coil and VFD Dual-Channel STO. |
| Digging Motor Drive | 480 VAC VFD | Control & Power | Powers and controls the digging motor via Isolated RS-485 Modbus RTU (1 s comm-loss watchdog) and hardwired Dual-Channel STO. |
| Thrust Motor Drive | 480 VAC Micro-VFD | Control & Power | Powers and controls the thrust motor (variable feed speed, reverse/retraction) via Isolated RS-485 Modbus RTU (1 s watchdog) and hardwired Dual-Channel STO. |

## Key Readings & Control Outputs

- **Power & Rails:** 480 VAC 3-phase voltage/current, total active power draw (capped at 100 kW), Unswitched/Switched 24 VDC rail voltages, and 5 VDC logic rail voltage.
- **Machine & Drives:** Cutterhead RPM, bore depth, motor current & VFD fault codes (Modbus), motor temperature, travel limits, and inclination.
- **Safety Status:** Hardwired E-stop / Safety Relay / STO feedback, Main Contactor aux (EDM) feedback, RCM ground-fault status, and HLC–Teensy communication heartbeat.
- **Control Outputs:** Teensy Watchdog/Interlock Relay (into hardwired Safety Relay loop) and Isolated RS-485 Modbus Run/Stop, Speed, Direction, and Fault Reset commands to both VFDs.

The Master I/O List is here: [Master I/O List](io-list.md).
