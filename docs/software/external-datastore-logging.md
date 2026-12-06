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


# Format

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


## Master I/O Registry Schema
Refers to the metadata associated with each signal, stored separate from the telemetric measurements.

| Field   | Data Type  | Description | Example |
|---------|----------|----------|----------|


## Data Schema
Each telemetric entry of data should include the following fields

| Field   | Data Type  | Example |
|---------|----------|----------|
| timestamp   | DateTime | 2027-03-17 13:58:00.000 (may change later) |
| signal_id*   | string | XX_001 |
| run_id | string | TEST_004|
| data_source   | string | LLC |
| subsystem    | string | Main Drive  |
| value | dependent on value | 120.5 |
| unit | string | RPM |
| valid | string | Yes |
| validity_reason | string | Range check |
| time_received | DateTime | 13:58:00.100 |
*derived from Master I/O list.

Example of a single entry:
| Timestamp    | Signal ID     | Run ID | Source  | Subsystem | Value (+unit) | Validity | Validity Reason | Time received |
|---------|----------|----------|----------|----------|----------|----------|----------|----------|
| 2027-03-17 13:58:00.000 | XX_001 | TEST_004 | LLC | main_drive | 0 RPM | Valid | Range check | 13:58:00.100 |


## Logging Rate

Subject to change when Master I/O is completed.
| Signal ID   | Signal name  | Type | Unit | Logging Rate |
|---------|----------|----------|----------|----------|
| TBD | Cutterhead RPM| float | RPM | 10 Hz |
| TBD | Drill Depth | float | mm | 10 Hz |
| TBD | Main drive current | float | A | 10 Hz |
| TBD | Main drive temperature | float | ∘C | 1 Hz |
| TBD | X-axis inclination | float | ∘ | 5 Hz |
| TBD | Y-axis inclination | float | ∘ | 5 Hz |
| TBD | Upper limit status | boolean | n/a | Hybrid* |
| TBD | Lower limit status | boolean | n/a | Hybrid* |
| TBD | Rate of penetration | float | mm/s | 10 Hz |
| TBD | Electrical power estimate | Float | W | 10 Hz |
| TBD | LLC communication status | boolean | n/a | Hybrid* |
| TBD | E-stop status feedback | boolean | n/a | Hybrid* |
| TBD | Machine state | string | n/a | Hybrid* |
| TBD | Operating mode | string | n/a | Hybrid* |
| TBD | Datastore connection | boolean | n/a | Hybrid* |

*Hybrid means that changes are logged when they occur rather than periodically. 









  
