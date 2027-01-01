# External Datastore Logging

## Decision
+ Collect all telemetry with the Raspberry Pi, which will forward all telemetry to the external datastore.
+ Store the datastore externally on a Operator Station laptop, using a time series database.
+ InfluxDB as the choice of time series database for the storage of data.
+ Grafana for visualization of data.
+ Each individual run will have its own ID.

## Why?
+ Data logging should be independent of the control functions the Teensy handles, so that database failure does not affect the ability for the machine to operate safely.
+ Storing datastore on Operator Station laptop allows for the required physical separation, permanent data storage, and telemetry retention if communication is interrupted.
+ InfluxDB is particularly suitable for sensible telemetry as it is designed for time-series data.
+ Grafana and Influx is a fairly reliable combination for timestamped measurements and long-term history.
+ Specific run IDs allow for the filtering of data for later analysis when exporting for testing and debugging. 

## Data Transmission
+ The LLC (Teensy) will collect sensor measurements, actuator feedback, and controller states before sending them to the HLC (Pi)
+ The HLC will aggregate the telemetry received from LLC, as well as HLC measurements, system states, and operator commands
+ Telemetry will be formatted into InfluxDB Line Protocol using a dedicated logging service ran on the Pi.
+ Using InfluxDB HTTP Write API, telemetry is then sent over Ethernet.
+ Note that to prevent communication overhead, measurements are batched and sent every 100 ms. (Interval time is subject to change)
+ Also note that database writes will occur asynchronously in order to prevent logging operations blocking machine control functions.

## Fault Handling
To prevent data loss that may occur during temporary communication interruptions and datastore failures, the Pi will maintain a persistent temporary local telemetry buffer.
| Failure Condition    | System Response     | 
|---------|----------|
| Communication with Operator Station is lost  | Continue to buffer locally |
| InfluxDB becomes unavailable  | Buffer telemetry while retrying connection periodically |
| Communication is restored  | Upload buffered telemetry using original timestamps |
| Local buffer full  | Overwrite oldest data records, flag data loss |
| Invalid sensor measurement  | Record measurement, highlight invalid status with reasoning |
| LLC communication loss  | Record loss of communication, mark all signals affected as unavailable |
| Logging service failure  | Report fault without blocking control execution |
| Raspberry Pi is restarted | Recover buffered record from persistent storage |
+ Buffer capacity TBD
+ Buffered records are to be removed after successful database acknowledgement
+ Logging faults to be displayed on the Operator Station GUI
+ All logging operates independent of machine safety and control logic. Existing communication-loss interlocks take priority.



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
| signal_id   | string | Unique Master I/O identifier | MD_001 |
| signal_name   | string  | Readable signal name | Cutterhead RPM |
| description   | string  | Describes signal's purpose | Measured cutterhead rotational speed |
| subsystem   | string  | Associated machine subsystem | main_drive |
| data_source   | string  | Originating controller | 	LLC |
| signal_type   | string  | Signal classification | Analog Input |
| data_type   | string  | 	Expected measurement type | float |
| unit   | string  | 	Engineering unit | RPM |
| logging_mode   | string  | 	Recording method | Periodic |
| logging_rate_hz   | float  | Recording frequency | 10 |
| minimum_value   | float  | Minimum valid measurement | 0 |
| maximum_value   | float  | Maximum valid measurement | TBD |
| safety_critical   | boolean  | 	Identifies safety-critical signals | true |




## Data Schema  
Each telemetric entry of data should include the following fields

| Field   | Data Type  | Example |
|---------|----------|----------|
| timestamp   | DateTime | 2027-03-17T13:58:00.000Z (may change later) |
| signal_id*   | string | XX_001 |
| run_id | string | TEST_004|
| data_source   | string | LLC |
| subsystem    | string | Main Drive  |
| value | dependent on value | 120.5 |  
| valid | boolean | true |
| validity_reason | string | OK |
| time_received | DateTime | 2027-03-17T13:58:00.000Z |
| sequence_number | integer | 10532 |

*derived from Master I/O list.

Example of a single entry:
| Timestamp    | Signal ID     | Run ID | Source  | Subsystem | Value (+unit) | Validity | Validity Reason | Time received | Sequence number |
|---------|----------|----------|----------|----------|----------|----------|----------|----------|----------|
| 2027-03-17 13:58:00.000 | XX_001 | TEST_004 | LLC | main_drive | 0 RPM | Valid | OK | 13:58:00.100 | 10532 |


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
| TBD | Commanded cutterhead RPM | float | RPM | 10 Hz |
| TBD | Commanded thrust/feed speed | float | mm/s | 10 Hz |
| TBD | Actual thrust/feed speed | float | mm/s | 10 Hz |
| TBD | Thrust motor current | float | A | 20 Hz |
| TBD | Thrust motor temperature | float | ∘C | 1 Hz |
| TBD | Drive enable status | boolean | n/a | Hybrid* |
| TBD | Drive fault codes | int | n/a | Event** |
| TBD | Active safety interlocks | boolean (per interlock) | n/a | Hybrid* |
| TBD | Operator commands | enum | n/a | Event** |
| TBD | Reset requests | boolean | n/a | Event** |
| TBD | Communication latency | float | ms | 1 Hz |
| TBD | Logging buffer utilization | float | % | 1 Hz|


*Hybrid means that changes are logged when they occur, then periodically at 1 Hz afterwards 

**Event logs changes as they occur, and never anytime else

## Data Visualization
As noted earlier, Grafana will be used for data visualization to be run locally on the Operator Station laptop. Grafana will use InfluxDB as its data source. Telemetry can be accessed through a web browser and will not require any internet connection.

Below describes the individual Grafana dashboards and their respective information.
| Dashboard    | Displayed Information     | 
|---------|----------|
| Main Drive | Commanded RPM, actual RPM, motor current, temperature and estimated power |
| Thrust System | Drill depth, feed speed, rate of penetration, travel limits |
| Machine Orientation | X-axis and Y-axis inclination |
| Safety and Interlocks | E-stop feedback, active interlocks, alarms, fault history |
| System Health | Controller connectivity, communication latency and logging status |
| Operator Activity | Operator commands, mode changes and reset requests |

## Data Exportation

+ Data shall be exportable for testing and competition debugging
+ Telemetry will be exportable in a CSV format using either Grafana's panel inspection menu or an InfluxDB query, filtered by the specific run_id
+ Data can be analyzed using MATLAB, Excel or Python
+ Exported file name convention is defined below:

`<run_id>_<date>_<subsystem>.csv`









  
