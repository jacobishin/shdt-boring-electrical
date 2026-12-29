# Stored Energy Analysis & Safing Plan (FDP Section 6)

This document quantifies all electrical and non-electrical stored energy sources on the SHDT Boring Machine, specifies the **DC-bus discharge (bleed) requirements** and **safe-voltage indicator hardware** required to meet **NABC 2027 `PWR-02`** (**<50 V within ≤30 s**), and documents how every stored-energy hazard is safed and verified prior to human approach or maintenance.

> **Procurement Status (VFDs Not Yet Selected):** Neither the Digging VFD nor the Thrust Micro-VFD has been procured yet. Capacitance and resistor values below are preliminary estimates. **Before purchasing external 1000 VDC bleed relays/resistors**, Power must verify on the selected VFD datasheets:
> 1. Whether each VFD actually exposes `+DC` / `-DC` bus terminals (many 3 HP micro-VFDs do not expose external DC-bus terminals, or only expose dynamic braking terminals `B1/B2`).
> 2. Each VFD's native internal bleed time to `<50 V` (and whether built-in dynamic braking / discharge options meet ≤30 s natively).

---

## 1. High-Voltage Electrical Stored Energy

Both the **Digging VFD (20–25 HP)** and the **Thrust Micro-VFD (3 HP)** will be mounted **inside the grounded, locked metal HV electrical enclosure** (NEMA 12 / NEMA 4 / IP54+). Inside each VFD, a 6-pulse rectifier converts 480 VAC 3-phase into a high-voltage DC bus stored across internal electrolytic capacitors:

- **Nominal DC-Bus Voltage:** $V_{\text{nom}} = \sqrt{2} \times 480\text{ VAC} \approx \mathbf{680\text{ VDC}}$
- **Worst-Case DC-Bus Voltage (+10% high line / light regen):** $V_{\max} = \sqrt{2} \times 528\text{ VAC} \approx \mathbf{750\text{ VDC}}$

Because standard VFD internal bleed resistors typically require **3–5 minutes** to drain below 50 V, external discharge circuitry is planned unless the selected VFDs natively discharge to `<50 V` in `≤30 s`.

### 1.1 Stored Energy Calculation ($E = \frac{1}{2}CV^2$)

Capacitance estimates (~100–120 µF/kW for 480 V drives) are used until exact VFDs are procured.

| VFD / Source | Est. Nominal $C$ | Worst-Case $C$ (+20%) | Nominal Energy (@ 680 VDC) | Worst-Case Energy (@ 750 VDC, +20% $C$) |
| :--- | :---: | :---: | :---: | :---: |
| **Digging VFD** (20–25 HP class) | 2,200 µF | 2,640 µF | **508.6 J** | **742.5 J** |
| **Thrust Micro-VFD** (3 HP class) | 470 µF | 564 µF | **108.7 J** | **158.6 J** |
| **Total HV Capacitive Energy** | **2,670 µF** | **3,204 µF** | **617.3 J** | **901.1 J** |

---

## 2. Active Bleed / Discharge Circuit & RC Timing Proof

### 2.1 Architecture & Welded-Contactor Safety Interlock

If external discharge is required by the selected VFDs, each VFD with exposed `+DC` / `-DC` terminals uses a **1000 VDC-rated bleed relay/contactor** in series with a pulse-rated wirewound discharge resistor and a high-voltage DC fuse (avoiding ~185 W of continuous resistor heat inside the enclosure during digging):

```text
VFD (+DC) ──[HV DC Fuse]──[HV DC Bleed Relay Contact]──[Bleed Resistor R]──► VFD (-DC)
                                     ▲
                     Triggered only when 480 V Contactor is OPEN
                (Main Contactor NC aux wired into Safety Relay EDM loop)
```

- **During Normal Operation & Normal `Stop`/Pauses (`HV_ENERGIZED`):** The Main 480 VAC Contactor stays **closed** and the bleed path stays **open** → **0 W** wasted heat and zero unnecessary discharge/pre-charge cycling on pauses.
- **On E-Stop, RCM Trip, Critical Abort, Controlled Shutdown, or Power Loss (`CAP_DISCHARGING`):** Switched 24 VDC drops to 0 V, the Main 480 VAC Contactor opens, and the bleed path closes across the VFD DC bus to dump capacitor energy into the resistor.
- **Welded-Contactor Failure-Mode Mitigation:**
  - A standard 600 VAC auxiliary contact on the Main 480 VAC Contactor is **not** rated to switch/isolate 750 VDC, and simply de-energizing a spring-return NC bleed relay coil would allow the bleed contact to close across a live 680 VDC bus if the Main 480 VAC Contactor ever welded shut.
  - **Mitigation:** Wire the Main 480 VAC Contactor's mechanically linked NC auxiliary contact into the **Safety Relay EDM (External Device Monitoring)** input so a welded contactor is immediately detected and blocks re-arming. During detailed VFD design, ensure the bleed circuit either (a) uses a **mechanically interlocked / HV-DC-rated discharge contactor** with an upstream HV DC fuse sized to clear safely if a fault ever occurs, or (b) uses an approved VFD dynamic-braking/bleed architecture that cannot connect the resistor continuously across live 480 VAC.

### 2.2 Resistor Sizing & Proof of Discharge (`<50 V` in `≤30 s`)

For an RC circuit discharging from $V_0$ to $V_{\text{safe}} = 50\text{ V}$:

$$V(t) = V_0 \, e^{-t/(RC)} \quad \Longrightarrow \quad t_{50} = R C \ln\!\left(\frac{V_0}{50}\right)$$

where $\ln(680/50) = 2.610$ (nominal) and $\ln(750/50) = 2.708$ (worst-case). Including **+5% resistor tolerance** ($R_{\max}$) and **+20% capacitor tolerance** ($C_{\max}$):

| VFD Bus | Selected Resistor $R$ (Spec) | Nominal $\tau = RC$ | Nominal $t_{50}$ (680 V → 50 V) | Worst-Case $\tau_{\max}$ (+5% $R$, +20% $C$) | Worst-Case $t_{50,\max}$ (750 V → 50 V) | Peak Current (@ 750 V, -5% $R$) | Peak Power / Pulse Energy | Margin vs. 30 s Limit |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Digging VFD** | **2.0 kΩ**, 100 W, 2.845 kV (`Ohmite L100J2K0`) | 4.40 s | **11.5 s** | 5.54 s | **15.0 s** | 0.395 A | 296 W peak / 743 J | **+50.0% (PASS)** |
| **Thrust Micro-VFD** | **10.0 kΩ**, 50 W, 1.25 kV (`Ohmite HS50-10K-J`) | 4.70 s | **12.3 s** | 5.92 s | **16.0 s** | 0.079 A | 59 W peak / 159 J | **+46.7% (PASS)** |

- **Relay Contact Rating (if external bleed is used):** Minimum **1000 VDC** SPST-NC, 24 VDC coil, ≥1 A DC rating (peak bleed current ≤0.4 A; e.g., `Gigavac G81B` / `TE Kilovac K41B` class), protected by `Littelfuse LPHV0001Z` holders with `SPF002` (2 A, 1000 VDC, 20 kA IR) fuses. See [motor-drive-and-switching.md](motor-drive-and-switching.md).
- **Thermal / Pulse Margin:** Standard 100 W and 50 W aluminum-housed wirewound resistors comfortably absorb single-shot pulses of 2–5 kJ (over 3× our worst-case 743 J and 159 J pulses).

---

## 3. Safe-Voltage Indicator Hardware

Before any team member or TBC inspector opens the HV enclosure, safe voltage (`<50 V`) is verified through **two independent layers**:

1. **Primary Hardware Indicator (Enclosure Door — Self-Powered):**
   - A **door-mounted, UL-listed HV DC voltage indicator** (`GracePESDs R-3W` / `R-3W-SR`, NEMA 4X, self-powered **30–1000 VDC**) wired via current-limiting HV fuses (`SPF002`) across the VFD DC buses.
   - Remains illuminated whenever DC-bus voltage is **≥30 VDC** and extinguishes once safely discharged (`<30 VDC`, well below the 50 V limit)—completely independent of 120 VAC, 24 VDC, or software.
2. **Secondary Verification (Procedure & Telemetry):**
   - Each VFD's built-in **DC-Bus Charge LED** (visible through enclosure viewing window or after primary door indicator confirms `<50 V`).
   - Optional isolated DC-bus voltage feedback to Teensy 4.1 (`CONTROL_24V_ONLY` transition in [theory-of-operations.md](../theory-of-operations.md)) for GUI status display.
   - **Lock-Out / Tag-Out (LOTO) Live-Dead-Live Check:** Before touching any internal 480 VAC or DC-bus conductors, operators must still confirm 0 V with a **CAT III 1000 V rated multimeter** (Live-Dead-Live verification).

---

## 4. Complete Machine Stored-Energy Inventory

| Energy Domain | Source on Machine | Present? | Magnitude / Hazard | Safing Method | Verification Before Approach / Maintenance |
| :--- | :--- | :---: | :--- | :--- | :--- |
| **Electrical — Capacitive** | Digging VFD + Thrust Micro-VFD DC buses (~680 VDC) | **Yes** | ~617 J nom / ~901 J max | Bleed circuit (or VFD native bleed, TBD on VFD selection) drains to `<50 V` in **≤16 s** (≤30 s limit) | Door-mounted 1000 VDC safe-voltage indicator shows `<50 V` + CAT III 1000 V multimeter check |
| **Electrical — Batteries / UPS** | Onboard batteries, Li-ion packs, or UPS | **None** | N/A | N/A — all controls powered from TBC 120 VAC → 24 VDC | Visual inspection (no battery hardware installed) |
| **Mechanical — Rotational Kinetic** | Spinning cutterhead, ~150:1 gearbox, and digging motor rotor | **Yes** | Rotational inertia at ~12 RPM cutterhead / ~1800 RPM motor | E-stop removes drive torque (STO / main contactor open); mechanical drag & gearbox bring cutterhead to rest | Telemetry RPM = `0 RPM` + visual confirmation of zero motion before entering exclusion zone |
| **Mechanical — Gravitational Potential** | Elevated thrust carriage / drill string mass | **Yes** | Potential downward drop under gravity | Non-back-drivable thrust drive assumed (no holding brake required); **physical mechanical lock pin / chock** inserted prior to maintenance | Confirm thrust drive is at home/supported position and mechanical lock pin is visibly engaged |
| **Mechanical — Springs / Brakes** | Spring-applied holding brakes or high-energy springs | **None** | N/A | N/A — no spring-applied holding brake in current baseline *(re-evaluate if Mechanical switches to a back-drivable thrust drive)* | Mechanical design sign-off |
| **Pneumatic** | Compressed air tanks / lines | **None** | N/A | N/A — all-electric machine | Visual inspection |
| **Hydraulic** | Hydraulic accumulators / pressurized hoses | **None** | N/A | N/A — all-electric machine | Visual inspection |
