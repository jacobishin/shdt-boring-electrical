
# Safety Interlocks
Below are the corresponding system responses that occur when the appropriate Critical I/O limit is reached or becomes unresponsive for >10 seconds. Subject to change when Master I/O list is completed.

### Control

| Critical I/O | Critical I/O Meaning |System Response |
| ------------ | ------------- | ------------- |
| TBD | Emergency stop is activated | Immediately cut the power to the motor and cutterhead by breaking the hardwired safety relay loop, and apply power-off brakes to cutterhead through a Safe Torque Off function. Reset then required. |
| TBD | Motor exceeds appropriate temperature level | Cease cutterhead operation, trip motor, send alert and require a manual reset/acknowledgement before system can be reused.  |
| TBD | Temperature sensor stops sending feedback (> 10 seconds). | See above  |
| TBD | Drill RPM exceeds appropriate amount | Cease cutterhead operation |
| TBD | Drill RPM feedback lost (>10 seconds) | Cease cutterhead operation | 
| TBD | Current levels are outside of set range | trip motor, send alert and require a manual reset/acknowledgement before system can be reused.  |
| TBD | Current sensors stop sending feedback (> 10 seconds). | See above  |
| TBD | Machine position feedback lost (>10 seconds) | Cease cutterhead operation and prevent automatic travel |
| TBD | Travel limit exceeded | Prevent movement in particular direction, send alert |
| TBD | Travel limit sensor stops sending feedback (> 10 Seconds) | Prevent movement in particular direction, send alert |
| TBD | Main power lost | Enter Lockout state until system is manually reset.  |
| TBD | Machine inclination exceeds limit | Prevent movement in particular direction, send alert  |
| TBD | Machine inclination feedback lost (>10 seconds) | Cease cutterhead operation and prevent automatic travel, alert user. |
| TBD | Communication loss | Emergency stop triggers to prevent blind drilling  |
| TBD | Pressure feedback exceeds safe values | Trip thrust system  |
| TBD | Pressure feedback lost | Prevent automatic thrusting |







