# Control

## Scope

Control is responsible for:

*   low-level controller hardware and firmware (Teensy 4.1)
*   sensor interfacing and signal conditioning
*   actuator and motor-control command signals
*   machine state machine, safety interlocks, and fault handling
*   hardwired E-stop safety relay logic and motor-inhibit signals (co-designed with Power)



## Current Architecture

The Control subsystem centers around a Teensy 4.1 microcontroller that interfaces directly with the machine's sensors, actuators, and motor-control hardware, while communicating with the high-level computer (Software).

```text
High-Level Computer (Software)
              |
              v
   Teensy 4.1 (Control Hardware & Firmware)
      |               |               |
      v               v               v
   Sensors      Motor Control     Actuators
```

### Low-Level Controller Hardware & Firmware

Control owns both the physical electrical interfacing and the embedded C/C++ firmware running on the Teensy 4.1. Expected responsibilities include:

*   reading and conditioning sensor inputs (RPM, depth, motor current, motor temperature, inclination, travel limits)
*   maintaining the authoritative machine state machine
*   enforcing critical I/O bounds and safety interlocks
*   executing local abort and safe-stop sequences upon fault or communication loss
*   generating low-level control outputs for motor drives and actuators
*   exchanging telemetry and high-level commands with the Raspberry Pi

### Safety & Motor Inhibit Interface (Joint with Power)

*   Control specifies the safety relay logic, E-stop state monitoring, and two-action reset behavior (`Clear` + `Reset` per [Theory of Operations](../theory-of-operations.md)).
*   Control and Power jointly own the interface between the safety relay outputs, 24 VDC contactor/relay coils, and VFD Dual-Channel Safe Torque Off (`STO1/STO2`) motor-inhibit inputs.

### Inter-Controller & VFD Communications

*   **Teensy 4.1 ↔ Surface Raspberry Pi 5:** Direct **shielded Ethernet** (Teensy Native Ethernet kit, TCP Server) using **newline-delimited JSON** (`10 Hz` bidirectional heartbeat/telemetry, `> 10.0 s` autonomous Local Abort). See [Interface Control Document (ICD)](../software/icd.md) and [Communications Decision](../decisions/inter-controller-comms.md).
*   **Teensy 4.1 ↔ Digging & Thrust VFDs:** **Modbus RTU over Isolated RS-485** (`10 Hz` poll, `1.0 s` VFD internal comm-loss stop watchdog) combined with **24 V opto-isolated discrete DI/DO** (`RUN_ENABLE`, `FAULT_RESET`, `VFD_READY / FAULT`, `STO_FB`) and hardwired Switched 24 V STO.

## Active Design Work

*   finalize the remaining Master I/O List thresholds (motor current and temperature alarm/warn bounds)
*   select final sensors and design signal-conditioning/protection circuits
*   implement the Teensy 4.1 PackML state machine, `QNEthernet` TCP ICD server, Modbus RTU VFD master, and `> 10.0 s` comm/sensor watchdogs
*   define physical encoder/depth homing procedure to pair with the ICD `HOMING_SYNC` command after power loss
*   co-design the detailed hardwired E-stop and motor-inhibit schematic with Power

## Sensor Requirements
Competition Requirements:

Telemetry >= 0.1 Hz
Critical I/O must be monitored and interlocked
Measured values:

Drill RPM: Monitors cutterhead’s rotational speed
Drill Depth: Measure digging progress and current depth
Motor Current: Monitors current drawn from the motor
Motor Temperature: Detects temperature and overheating
Machine Inclination: Measure deviation from initial inclination
Travel Limits: Detects end of travel position
Feed speed can be derived from drill depth rather than directly measured.

Preliminary Decisions

Drill RPM:

Rotary encoder: Tracking RPM using an encoder. Can have high resolution, better for greater accuracy, can be more expensive.
Hall effect sensor: Tracks a permanent magnet to track RPM. Requires protection, cannot be exposed. Won't be able to tell exact degree of rotation, though that might not be required. less expensive
note: Hall effect sensor can also measure angular position.
Drill Depth Sensor:

Magnetic linear encoder: Provides direct non contact measurements. Needs to be aligned and mounted.
Motor Current:

Hall-effect current transducer: Measures current through a magnetic field, can measure AC/DC current.
Motor-drive current telemetry: if cutterhead used a VFD, separate transducer may not be required at all.
Motor Temperature:

PT100/PT1000 RTD: High accuracy, stable. Nearly linear responsive curve. More expensive option (relative to NTC thermistors).
NTC thermistors: Fits temperature range, Non linear responsive curve. More affordable.
Machine Inclination:

Industrial 2-axis inclinometer: Preferred. High accuracy, however less reliable when exposed to vibration. (though dynamic options slightly mitigate that by using acceleration and angular-rate measurements for movement.) More expensive.
6-axis IMU: measures 3-axis acceleration and 3-axis angular velocity. Less appropriate for a directionally static machine, therefore would require more calibration, but less expensive.
Travel Limit:

Inductive proximity sensor: Non contact, detects a metal target, resistant to debris and vibration. Short sensing range, however.
Mechanical limit switch: Activates a switch once a particular position is reached. Could potentially be implemented for e-stop safety instead.


## Open Questions

*   What exact I/O pin allocation, signal conditioning, and protection circuits are needed for each selected sensor?
*   What exact safety relay model and wiring schematic will be used for the E-stop / RCM / STO safety loop?
*   What are the final motor current and temperature alarm/warn bounds once the Digging and Thrust VFD/motor models are locked in?
*   What exact Modbus register map applies to the selected Digging VFD and Thrust Micro-VFD models?
*   How will relative encoders or depth measurements be restored/homed physically after a power cycle (to feed `HOMING_SYNC`)?

## Issue: Motor Control Aprroach maxrobertson

    Research assuming 15 HP AC motor

-Variable Frequency Drive (VFD)
    changes AC supply frequency and voltage sent to the motor to adjust the speed of an electric motor
    different frequencies are sent to the motor, changing how quicly the shaft is spun

    -Contains AC to DC converter comprimised of diodes. Most VFD's will have phase voltages (A,B,C) with a 
    diode on the positive and negative end of each phase. ex: When the A-phase voltage is more positive than B- or C-phase voltage, that diode opens. When B-phase becomes more positive than A-phase, that diode will open and the A-phase diode closes. This same thing happens on the negative side. This means that we get six current “pulses” as each diode opens and closes. This called a “six-pulse VFD.” 
    -VFD utilizes Pulse-Width Modulation (PWM)

    Benefits of VFD:
    -Adjusts speed of motor to digging environment (more rough->higher speeds, smoother digging->slower speeds)
    -Because speed is adjusted appropriately it can extend equipment lifespan by making them not run as hard

    Potential Drawbacks
    -VFD's are subject to Harmonic distortion, if VFD is affected, harmonic filter's and VFD topologies that produce less
    harmonics can be implemented
    -Long cables between VFD's and motors can cause reflective wave phenomena

### Motor control methods within VFD's

    Open Loop Vector Control
        -regulates AC motor speed and torque individually without an encoder or resolver
        -calculates flux slip and speed through real time currents and voltages
        -Method with low wiring complexity
        -Relies on intitial drive autotuning
        -delivers 200% rated torque
        -cannot hold zero speed reliably 
        -cost effective method -> less precision
        -relies on pre-defined settings rather than the feedback from the motor
        -closed loop control allows for more precision continously adjusting the motors parameters


-Across the Line Starting (ATL/DOL)
    -direct connection to full line voltage using contactors and relays
    -Extremely High in rush current to motors
    - Better for small motors and not very large AC motors

    -Likely not a good option for controlling the motor in the TBM

### Motor Control Interfacing

Both the Digging 480 VAC VFD (open-loop vector control) and Thrust 480 VAC Micro-VFD interface with the Teensy 4.1 via **Modbus RTU over Isolated RS-485** plus **24 VDC opto-isolated discrete DI/DO** and hardwired **Switched 24 VDC Dual-Channel STO**. See [Interface Control Document (ICD) §3](../software/icd.md#3-teensy-41--digging--thrust-vfd-interface) for bus parameters and safety watchdogs.
