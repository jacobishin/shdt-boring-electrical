(Very likely to be moved to control.md later.) 
# Safety Interlocks
Below are the corresponding system responses that occur when the appropriate Critical I/O limit is reached or becomes unresponsive for >10 seconds. Subject to change when Master I/O list is completed.

### Control

| Critical I/O | Critical I/O Meaning |System Response |
| ------------ | ------------- | ------------- |
| TBD | Emergency stop is activated | Immediately cut the power to the motor and cutterhead by breaking the hardwired safety relay loop, and apply power-off brakes to cutterhead through a Safe Torque Off function. Reset then required. |
| TBD | Motor exceeds appropriate temperature level | Cease cutterhead operation, trip motor, send alert and require a manual reset/acknowledgement before system can be reused.  |
| TBD | Temperature sensor stops sending feedback (> 10 seconds). | See above  |
| TBD | Drill RPM exceeds appropriate amount | Stop cutter. |
| TBD | Drill RPM feedback lost (>10 seconds) | Safely stop the cutterhead. | 
| TBD | Current levels are outside of set range | trip motor, send alert and require a manual reset/acknowledgement before system can be reused.  |
| TBD | Current sensors stop sending feedback (> 10 seconds). | See above  |
| TBD | Machine position feedback lost (>10 seconds) | Stop cutterhead operation and prevent automatic travel |
| TBD | Travel limit exceeded | Prevent movement in particular direction, send alert |
| TBD | Travel limit sensor stops sending feedback (> 10 Seconds) | Prevent movement in particular direction, send alert |
| TBD | Main power lost | Enter Lockout state until system is manually reset.  |
| TBD | Machine inclination exceeds limit | Pause movement in particular direction, send alert  |
| TBD | Machine inclination feedback lost (>10 seconds) | Stop cutterhead operation and prevent automatic travel, alert user. |
| TBD | Communication loss | Emergency stop triggers to prevent blind drilling  |
| TBD | Pressure feedback exceeds safe values | Trip thrust system  |
| TBD | Pressure feedback lost | Prevent automatic thrusting |



# Manual Fallbacks Definition 

Manual fallback allows the user to manually control a system, and is useful for when a sensor experiences a fault or invalid data. 
+ Feedback data validity can be detected through either monitoring sensor current, setting appropriate value range limits, or a communication watchdog. 
+ If the relevant sensor feedback fails, certain systems, such as the main drive or the thrust system can remain operational under a controlled manual open-loop mode.
+ In this mode, a user/operator will be able to send limited control commands to these systems without automatic feedback regulation, and automatic commands will be paused/overridden by the manual mode.

This mode can be accessed from the GUI. Entering this mode will require deliberate action from the user rather than a spontaneous switch to the mode when feedback failure occurs. Systems that cannot remain operational after feedback failure because of the safety risks that may occur will follow their respective safety response protocol. Safety interlocks also take precedence over manual fallback mode. 

| System | Acceptable Failed Feedback | Unacceptable Feedback (Cannot run fallback system if lost) | Manual Fallback Operations (via GUI) | 
| ------------ | ------------- |------------- |------------- |
| Main Drive (Cutterhead, Motor) | Machine Inclination, Drill RPM, Machine Position, Can also be used if automatic drilling fails. | Temperature Sensor, Current Sensor, LLC-MCU communication, GUI failure,  E-Stopped activated.  | Stop/Start, Drill Speed, Drill Direction.  |
| Thrust System* | Inclination. Can also be used If automatic thrust operation fails. | Pressure Feedback, Temperature Sensor, Current Sensor, Position Feedback  | Thrust rate (speed), thrust force, differential steering (changing pressure for individual hydraulic zones) only if position sensors are intact. |

*Thrust system is in early stages, subject to change.

If accurate feedback returns, the user will be able to return to the standard automated mode. This switch must be deliberate, and requires acknowledgement from the user before resumption. 

Systems suitable for this mode remain subject to change at this time.

# Fault Recovery Logic Definition

The system transitions to an E-STOPPED state after power loss. To do this, power is cut off from machine, and cannot be returned until two inputs are given.

### Input 1: Safety reset
Reset once the power is returned. Occurs after user releases the E-Stop button, where the machine remains in a LOCKOUT state. After reset, motors remain turned off.

### Input 2: Reenable system/ Safe Idle
The system is initialized by the user through the GUI. Once remaining interlocks are satisfied and sensor feedback returns, system can be manually returned into a READY state.

### Recovering Sensor States
During recovery after power loss, sensors will need to recover and reflect the state of the current machine as per NaBC Rules. This means restoring sensor data prior to the loss of power alone is not sufficient for all sensors, as conditions can change in between power loss and power recovery, and some sensors cannot reflect that change.
+ Absolute sensors, specifically sensors that relay current conditions will not have this problem, as they report exact physical conditions.
+ Incremental sensors will not be able to use previous values even when power returns to sensors, in case conditions change between power loss and recovery. 
+ Using a battery backed UPS allows for some sensors to keep power even after power loss of the motor. this would prevent incremental sensors from having gaps of context during power loss, worth exploring.
+ Using Non-Volatile Memory can allow for some sensors to keep their calibration settings even during power loss.
+ Faults and safety interlock states should be saved prior to power loss.

If recovery fails, maintain interlocks.



