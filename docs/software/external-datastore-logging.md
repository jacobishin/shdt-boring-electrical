# External Datastore Logging

## Decision
+ Collect all telemetry with the Raspberry Pi, which will forward all telemetry to the external datastore.
+ Store the datastore externally on a Operator Station laptop, using a time series database.
+ InfluxDB as the choice of time series database for the storage of data.
+ Grafana for visualization of data.

## Why?
+ Data logging should be independent of the control functions the Teensy handles, so that database failure does not affect the ability for the machine to operate safely.
+ Storing datastore on Operator Station laptop allows for the required physical separation, permanent data storage, and telemetry retention if communication is interrupted.
+ InfluxDB is particularly suitable for sensible telemetry as it is designed for time-series data.
+ Grafana and Influx is a fairly reliable combination for timestamped measurements and long-term history.

## Information to be Recorded 
| Category    | Example     | 
|---------|----------|
| Sensor Input   | RPM, depth, temperature, current, inclination |
| Digital Inputs     | Travel limits, E-stop feedback, | 
| Commanded Outputs | Requested speed, actuator commands  | 
| Feedback | 	Measured speed, drive status |
| Measurements (derived)    | Rate of penetration, feed speed, estimated power | 
| System states | IDLE, STOPPED, ABORTING  | 
| Safety Events   | Interlock activation, alarms, fault clearance |
| Communication status  | Heartbeat, connection status | 
| Operator inputs | Mode changes, commands and reset requests   | 

## Format
Each telemetric entry of data should include the following fields
+ Timestamp: When measurement was taken
+ I/O ID: Refers to the Master I/O list
+ Signal Name: Name of the measurement taken (Drill RPM, etc)
+ Value: Value recorded
+ Unit: Unit of measurement
+ Source of data
+ Validity: Whether the measurement of data is accurate

Example of a single entry:
| Elapsed Time    | I/O     | Source | Signal | Value (+unit) | Validity | 
|---------|----------|----------|----------|----------|----------|
| 0.23   | XX_001 | LLC |RPM | 0 | Valid |



  
