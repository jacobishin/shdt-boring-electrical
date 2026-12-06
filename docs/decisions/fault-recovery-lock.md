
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
