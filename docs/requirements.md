# Electrical Requirements Traceability Matrix (RTM)

Consolidated electrical, safety, control, and software requirements from the **NABC 2027 Full Rules (Rev B)** and the **SHDT Boring Machine design**.

**Status:** `Defined` (specified in docs) · `In Progress` (active work) · `Open` (not yet designed)

---

## 1. Safety & State Machine (`SAF`)

| ID | Requirement | Artifact | Verification | Status |
| :--- | :--- | :--- | :--- | :--- |
| `SAF-01` | Latching, clearly labeled NC physical E-stop near Operator Station interrupting hazardous power near source (wire break = safe), with ≥2-action recovery (`Clear` + `Reset`) after E-stop or power loss. | [power/README.md](power/README.md), [theory-of-operations.md](theory-of-operations.md) | Inspection / Test | `Defined` |
| `SAF-02` | Provide a 480 VAC energized stacklight (readable by an untrained observer) and a Lock-Out / Tag-Out (LOTO) main disconnect with LOTO procedures. | [power/README.md](power/README.md), [power-distribution.md](decisions/power-distribution.md) | Inspection | `In Progress` |
| `SAF-03` | Maintain full-machine and subsystem (`Power`, `Control`, `Software`) state diagrams ensuring every system is always in a defined state. | [state-machine.pdf](diagrams/state-machine.pdf), [theory-of-operations.md](theory-of-operations.md) | Inspection | `Defined` |

---

## 2. Power Systems (`PWR`)

| ID | Requirement | Artifact | Verification | Status |
| :--- | :--- | :--- | :--- | :--- |
| `PWR-01` | Use only TBC-provided 480 VAC 3-phase (bare wire to `SCM4100P7W`) and 120 VAC 20 A circuits (≤100 kW total incl. inrush; AC ≤700 V, DC ≤1000 V) feeding Digging & Thrust VFDs plus split Unswitched (<50 V telemetry) / Switched (E-stop gated STO/coils) 24 VDC buses. | [power-distribution.md](decisions/power-distribution.md), [power/power-budget.xlsx](power/power-budget.xlsx), [power/README.md](power/README.md) | Analysis / Test | `Defined` |
| `PWR-02` | Protect HV circuits with breakers/fuses, ground fault monitoring (e.g., generic RCM / GF relay tripping main contactor), and HV capacitor discharge to <50 V in ≤30 s with a safe indicator. | [power/stored-energy.md](power/stored-energy.md), [power/power-budget.xlsx](power/power-budget.xlsx), [power/README.md](power/README.md), [power-distribution.md](decisions/power-distribution.md) | Inspection / Test | `In Progress` |
| `PWR-03` | Enforce cable color-coding (voltage/phase/function), locking HV connectors, spec-compliant crimp/solder, grounded EMI shielding on signal wires, and rated enclosure cooling. | [power/README.md](power/README.md) *(specs TBD)* | Inspection | `Open` |

---

## 3. Control & Instrumentation (`CTL`)

| ID | Requirement | Artifact | Verification | Status |
| :--- | :--- | :--- | :--- | :--- |
| `CTL-01` | Maintain a Master I/O List (`Criticality`, `Low/High Warn`, `Low/High Alarm`, `Units`) covering properly ranged, filtered, environmentally rated machine & power sensors (RPM, depth, current, temp, inclination, travel limits, voltage rails). | [architecture.md](architecture.md#L193-L232), [control/README.md](control/README.md) | Inspection / Test | `In Progress` |
| `CTL-02` | Teensy 4.1 shall actively monitor all Critical I/O and trigger an interlock if any channel exceeds alarm bounds or is unresponsive for >10 s. | [theory-of-operations.md](theory-of-operations.md), [control/README.md](control/README.md) | Test | `In Progress` |
| `CTL-03` | >10 s comm loss shall trigger autonomous local abort on Teensy and global abort in Software; power-loss reboot must land in `ABORTED` and restore live physical I/O state (absolute sensors or homing). | [theory-of-operations.md](theory-of-operations.md) | Test | `Defined` |
| `CTL-04` | Support deliberate open-loop `MANUAL` fallback for non-critical sensor failures (RPM/inclination) while keeping mandatory safety interlocks active. | [theory-of-operations.md](theory-of-operations.md) | Demonstration | `Defined` |

---

## 4. Software, Telemetry & GUI (`SW`)

| ID | Requirement | Artifact | Verification | Status |
| :--- | :--- | :--- | :--- | :--- |
| `SW-01` | Support remote surface control matching Minimal PackML states, report ≥0.1 Hz telemetry to GUI and TBC server (HTTP POST JSON), and log all I/O List data to an external datastore. | [software/README.md](software/README.md), [theory-of-operations.md](theory-of-operations.md) | Test / Demo | `In Progress` |
| `SW-02` | Provide an Operator / Telemetry GUI displaying all Critical I/O, warn/alarm bounds, interlock status, machine state, and a TBC-approved mechanism to disable software interlocks. | [software/gui/GUI requirements](software/gui/GUI%20requirements) | Demonstration | `In Progress` |
| `SW-03` | On network or machine power loss, GUI shall warn the operator, flag stale Critical I/O data, lock normal controls, and auto-reconnect once restored. | [theory-of-operations.md](theory-of-operations.md), [software/README.md](software/README.md) | Test | `In Progress` |
