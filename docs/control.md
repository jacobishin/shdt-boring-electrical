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

*   Control specifies the safety relay logic, E-stop state monitoring, and two-action reset behavior.
*   Control and Power jointly own the interface between the safety relay outputs, 24 VDC contactor/relay coils, and VFD Safe Torque Off (STO) / motor-inhibit inputs.

## M2 Design Work

*   define the machine state diagrams and Theory of Operations
*   finalize the I/O List (critical flags, warning bounds, alarm/interlock bounds)
*   select sensors and design signal-conditioning circuits
*   implement initial low-level controller firmware structure on the Teensy 4.1
*   co-define the serial/network Interface Control Document (ICD) and heartbeat watchdog with Software
*   define local abort behavior upon communication loss or sensor timeout (>10 seconds)
*   define reboot and encoder/position homing behavior so I/O reflects physical reality after power loss
*   co-design the hardwired E-stop and motor-inhibit schematic with Power

## Open Questions

- What low-level controller should be used?
- What sensors are required?
- What IO count and signal types are required?
- What machine states are needed?
- What conditions should prevent motion?
- What faults should stop the machine?
- What should happen if communication is lost?
- What safety relay or safety hardware should be used?
- How should the safety circuit inhibit the motor?
- How should the system be reset after an E-stop or fault?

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

    Closed loop vector control
        -
-Across the Line Starting (ATL/DOL)
    -direct connection to full line voltage using contactors and relays
    -Extremely High in rush current to motors
    - Better for small motors and not very large AC motors

    -Likely not a good option for controlling the motor in the TBM

### Motor control interfacing

    



*   What specific signal conditioning and protection circuits are needed for each sensor?
*   What control signals are required by the selected VFD or soft starter?
*   How will relative encoders or depth measurements be restored/homed after a power cycle?
*   How is the safety relay wired to guarantee motor inhibition while keeping <50 V control power active for telemetry?


## Sensor selection and mapping

### Measurement Ranges

![measurementrangestable]("C:\Users\maxro\Downloads\Screenshot 2026-12-05 154156.png")

measurements that must be recorded by sensors:

- rail voltages (480 VAC, 120 VAC, 24 VDC)

Sensor: HoneyWell GLACO1C limit switch

-Drill RPM
    measure drilling progress, current depth and motor current. Must detect motor temperature. detect overheating and over-inclination.
    measure deviation from initial inclination.

    Method 1: Read motor speed using frequency from VFD. doesnt actually directly measure RPM, it is calculated. Can also be read through vector control (Open(no encoder)/Closed)

    Method 2: use encoder: higher resolution, greater accuracy, can be more expensive (low cost). 
    -Rotary Encoder: provides exact RPM and rotor position to the VFD for closed loop vector control.
    maintains high torque at low speeds. 

    Sensor 1: ifm RUP500 incremental encoder with a magnetic sensing core and IP67 housing for most accurate as possible RPM and direction tracking. Expensive (300-500)

    Sesnor 2: Omron E2B proximity sensor. detects metals in proximity to sensor. Can measure RPM by sending a pulse each time metal passes in front of it. The MCU would count the pulses to then calculate RPM. Make sure target RPM doesnt exceed max E2B response frequency (typically 400 Hz - 1.5 kHz).

    Sensor 3 (torque): use Split core hall effect current transducer. clamped on conductor wire, captures magnetic field emmiting from wire and produces a small voltage from a hall element to measure the current in the conductor. In an electric motor (especially AC motors controlled by a VFD), torque-producing current is directly proportional to motor shaft torque :

                                                T= K x I    T: torque, K: motors torque constant, I: measured current
    Cheapest way to measure torque



    
-Machine inclination
    
    Sensor 1: WitMotion HWT905-RS485 9-axis inertial measurement unit and digital inclinometer, combines accelerometer and magnometer
    0.05 degree accuracy

    Sensor 2: dual axis tilt sensor/2-axis inclinometer, simultaneously measures inclination angle along two perpendicular planes relative to gravity. best type for project; MEMS tilt sensor, uses silicon structures to detect changes in capacitance caused by gravity


-Machine Depth
    measure depth of the TBM underground.

    Sensor 1: Staiysm MSR500 magnetic linear encoder reading head, linear measuring over 100 meters, IP67 housing, 
    comes with 3 meter cable; would require a cable reel or junction box on the moving machine to trasmit back to the HLC.

    Sensor 2: Banner LE550I laser sensor, mounted on upper frame aimed down at a clean slate on the machine. measure distance of laser origin to conatact point on the machine

    **rotary encoder

-Machine temperature

    Sensor 1: Omega RTD-809 coin-style temperature sensor 100 ohm class A DIN platinum element, measures -60 to 230 degrees celsius

-Thrust force
    measure force in newtons on machine from thrust mechansism

    Sensor 1: Load cell placed in vertical load path, measure pushing force along on axis. When force is applied to cell, strain gauges compress and change internal resistance. resistance change throws wheatstone bridge off balance and produces a voltage signal proportional to the load, readout converts the signal.

-E-stop status

    implement a safety relay auxiliary contact, wire e stop buttons to dedicated 24 VDC safety relay.

### Sensor Mapping


![SensorMapping]("C:\Users\maxro\Downloads\IMG_0213.jpeg")

