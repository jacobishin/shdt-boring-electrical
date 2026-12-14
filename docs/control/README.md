# Control

## Scope

Control is responsible for:

*   low-level controller hardware and firmware (Teensy 4.1)
*   sensor interfacing and signal conditioning
*   motor-control command signals (Isolated RS-485 Modbus RTU)
*   machine state machine, safety interlocks, and fault handling
*   hardwired E-stop safety relay logic, Teensy Watchdog Relay, and motor-inhibit signals (co-designed with Power)

## Current Architecture

The Control subsystem centers around a Teensy 4.1 microcontroller that interfaces directly with the machine's sensors, safety loop, and motor drives, while communicating with the high-level computer (Software).

```text
High-Level Computer (Software — Surface Pi 5)
              |  (Shielded Ethernet — TCP + JSON)
              v
   Teensy 4.1 (Control Hardware & Firmware)
      |               |               |
      v               v               v
   Sensors      VFDs (Modbus)    Safety Loop (Watchdog Relay & Opto FB)
```

### Low-Level Controller Hardware & Firmware

Control owns both the physical electrical interfacing and the embedded C/C++ firmware running on the Teensy 4.1. Expected responsibilities include:

*   reading and conditioning sensor inputs (RPM, depth, motor temperature, inclination, travel limits, voltage rails)
*   maintaining the authoritative PackML machine state machine
*   enforcing critical I/O bounds and safety interlocks
*   executing local abort by opening the Teensy Watchdog Relay (tripping the hardwired Safety Relay) upon critical fault or >10 s comm loss
*   generating VFD Run/Stop, speed, direction, and fault-reset commands over Isolated RS-485 Modbus RTU
*   exchanging telemetry and high-level commands with the Surface Raspberry Pi 5

### Safety & Motor Inhibit Interface (Joint with Power)

*   Control specifies the safety relay logic, E-stop/RCM/EDM state monitoring, Teensy Watchdog Relay trip path, and two-action reset behavior (`Clear` via Hardware Safety Reset + `Reset` in GUI per [Theory of Operations](../theory-of-operations.md)).
*   Control and Power jointly own the interface between the safety loop (`E-Stop NC + RCM NC + Teensy Watchdog Relay NO`), the Safety Relay outputs (Switched 24 VDC), the Main 480 VAC Contactor coil/EDM, and VFD Dual-Channel Safe Torque Off (`STO1/STO2`).

### Inter-Controller & VFD Communications

*   **Teensy 4.1 ↔ Surface Raspberry Pi 5:** Direct **shielded Ethernet** (Teensy Native Ethernet kit, TCP Server) using **newline-delimited JSON** (`10 Hz` bidirectional heartbeat/telemetry, `> 10.0 s` autonomous Local Abort via Watchdog Relay). See [Interface Control Document (ICD)](../software/icd.md) and [Communications Decision](../decisions/inter-controller-comms.md).
*   **Teensy 4.1 ↔ Digging & Thrust VFDs:** **Modbus RTU over Isolated RS-485** (`10 Hz` poll, `1.0 s` VFD internal comm-loss auto-stop watchdog) for Run/Stop, speed/direction, fault reset, and motor current/fault readout, paired with hardwired **Switched 24 VDC Dual-Channel STO** from the Safety Relay (no redundant discrete 24 V `RUN_ENABLE` / `FAULT_RESET` / `VFD_READY` wires).

## Active Design Work

*   finalize the remaining Master I/O List thresholds (motor current and temperature alarm/warn bounds once VFDs/motors are selected)
*   select final sensors and design signal-conditioning/protection circuits
*   implement the Teensy 4.1 PackML state machine, `QNEthernet` TCP ICD server, Modbus RTU VFD master, Watchdog Relay control, and `> 10.0 s` comm/sensor watchdogs
*   define physical encoder/depth homing procedure to pair with the ICD `HOMING_SYNC` command after power loss
*   co-design the detailed hardwired E-stop, Watchdog Relay, and EDM schematic with Power
*   sensor information is in [Master I/O List](../io-list.md) and [Sensors & Signal Conditioning](sensors.md)

## Open Questions

*   What exact I/O pin allocation, signal conditioning, and protection circuits are needed for each selected sensor?
*   What exact safety relay model and wiring schematic will be used for the E-stop / RCM / Teensy Watchdog / EDM / STO safety loop?
*   What are the final motor current and temperature alarm/warn bounds once the Digging and Thrust VFD/motor models are locked in?
*   What exact Modbus register map applies to the selected Digging VFD and Thrust Micro-VFD models?
*   How will relative encoders or depth measurements be restored/homed physically after a power cycle (to feed `HOMING_SYNC`)?

## Issue: Motor Control Approach (maxrobertson)

Research assuming 15 HP AC motor:

- **Variable Frequency Drive (VFD)**
  - Changes AC supply frequency and voltage sent to the motor to adjust the speed of an electric motor.
  - Different frequencies are sent to the motor, changing how quickly the shaft is spun.
  - Contains an AC-to-DC converter comprised of diodes. Most VFDs have phase voltages (A, B, C) with a diode on the positive and negative end of each phase (e.g., when A-phase voltage is more positive than B- or C-phase voltage, that diode conducts; when B-phase becomes more positive than A-phase, that diode conducts and the A-phase diode turns off; same on the negative side). This produces six current pulses per cycle, called a "six-pulse VFD."
  - VFD utilizes Pulse-Width Modulation (PWM).
  - **Benefits of VFD:**
    - Adjusts speed of motor to digging environment (rougher ground → adjusted speeds, smoother digging → higher efficiency).
    - Extends equipment lifespan by avoiding unnecessary full-load operation.
  - **Potential Drawbacks:**
    - VFDs produce harmonic distortion; harmonic filters or appropriate drive topologies can mitigate this if required.
    - Long cables between VFDs and motors can cause reflected-wave phenomena.

### Motor Control Methods Within VFDs

- **Open-Loop Vector Control:**
  - Regulates AC motor speed and torque independently without an encoder or resolver.
  - Calculates flux slip and speed through real-time currents and voltages.
  - Low wiring complexity; relies on initial drive autotuning.
  - Delivers up to ~200% rated torque; cannot hold zero speed as reliably as closed-loop vector control.
  - Cost-effective method with slightly lower precision than closed-loop control (which continuously adjusts parameters from shaft encoder feedback).
- **Across-the-Line Starting (ATL/DOL):**
  - Direct connection to full line voltage using contactors and relays.
  - Extremely high inrush current; suitable for small motors, not large AC motors—not a good fit for the TBM.

### Motor Control Interfacing

Both the Digging 480 VAC VFD (open-loop vector control) and Thrust 480 VAC Micro-VFD interface with the Teensy 4.1 via **Modbus RTU over Isolated RS-485** (10 Hz poll, 1 s VFD watchdog) plus hardwired **Switched 24 VDC Dual-Channel STO** from the Safety Relay. See [Interface Control Document (ICD) §3](../software/icd.md#3-teensy-41--digging--thrust-vfd-interface) for bus parameters and safety watchdogs.
