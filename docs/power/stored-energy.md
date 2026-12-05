# Stored Energy Analysis & Safing Plan (FDP Section 6)

This document quantifies all electrical and non-electrical stored energy sources on the SHDT Boring Machine, specifies the **active DC-bus discharge (bleed) circuit** and **safe-voltage indicator hardware** required to meet **NABC 2027 `PWR-02`** (**<50 V within ≤30 s**), and documents how every stored-energy hazard is safed and verified prior to human approach or maintenance.

---

## 1. High-Voltage Electrical Stored Energy (VFD DC-Bus Capacitors)

Both the **Digging VFD (20–25 HP)** and the **Thrust Micro-VFD (3 HP)** are mounted **inside the grounded, locked metal HV electrical enclosure** (NEMA 12 / NEMA 4 / IP54+). Inside each VFD, a 6-pulse rectifier converts 480 VAC 3-phase into a high-voltage DC bus stored across internal electrolytic capacitors:

- **Nominal DC-Bus Voltage:** $V_{\text{nom}} = \sqrt{2} \times 480\text{ VAC} \approx \mathbf{680\text{ VDC}}$
- **Worst-Case DC-Bus Voltage (+10% high line / light regen):** $V_{\max} = \sqrt{2} \times 528\text{ VAC} \approx \mathbf{750\text{ VDC}}$

Because standard VFD internal bleed resistors typically require **3–5 minutes** to drain below 50 V, external discharge circuitry is required to guarantee **<50 V in ≤30 s**.

### 1.1 Stored Energy Calculation ($E = \frac{1}{2}CV^2$)

Conservative capacitance estimates (~100–120 µF/kW for 480 V drives) are used until exact VFD datasheets are locked in, with **+20% electrolytic capacitance tolerance** included for worst-case sizing:

| VFD / Source | Est. Nominal $C$ | Worst-Case $C$ (+20%) | Nominal Energy (@ 680 VDC) | Worst-Case Energy (@ 750 VDC, +20% $C$) |
| :--- | :---: | :---: | :---: | :---: |
| **Digging VFD** (20–25 HP class) | 2,200 µF | 2,640 µF | **508.6 J** | **742.5 J** |
| **Thrust Micro-VFD** (3 HP class) | 470 µF | 564 µF | **108.7 J** | **158.6 J** |
| **Total HV Capacitive Energy** | **2,670 µF** | **3,204 µF** | **617.3 J** | **901.1 J** |

*(Update $C$ values once exact Digging VFD and Thrust Micro-VFD models are finalized.)*

---

## 2. Active Bleed / Discharge Circuit & RC Timing Proof

### 2.1 Architecture (Option A — Fail-Safe NC Bleed Relay)

To avoid ~185 W of continuous resistor heat inside the enclosure during digging, each VFD uses a **Normally Closed (NC) 1000 VDC-rated bleed relay/contactor** wired across its `+DC` / `-DC` bus terminals in series with a pulse-rated wirewound discharge resistor and a high-voltage DC fuse:

```text
VFD (+DC) ──[HV DC Fuse]──[NC Bleed Relay Contact]──[Bleed Resistor R]──► VFD (-DC)
                                   ▲
                 Coil driven by Switched 24 VDC (open when armed)
                 + Interlocked with Main 480 V Contactor NC aux contact
```

- **During Normal Operation (`HV_ENERGIZED`):** Switched 24 VDC energizes the bleed relay coil, holding the NC contact **open** → **0 W** wasted heat.
- **On E-Stop, RCM Trip, Shutdown, or Power Loss (`CAP_DISCHARGING`):** Switched 24 VDC drops to 0 V and the Main 480 VAC Contactor opens. Its NC auxiliary contact closes (preventing the bleed resistor from ever seeing live 480 VAC), and the spring-return NC bleed relay closes across the VFD DC bus, dumping the capacitor energy into the resistor.
- **Fail-Safe:** A broken wire, blown 24 V fuse, or 120 VAC power loss automatically closes the NC bleed path.

### 2.2 Resistor Sizing & Proof of Discharge (`<50 V` in `≤30 s`)

For an RC circuit discharging from $V_0$ to $V_{\text{safe}} = 50\text{ V}$:

$$V(t) = V_0 \, e^{-t/(RC)} \quad \Longrightarrow \quad t_{50} = R C \ln\!\left(\frac{V_0}{50}\right)$$

where $\ln(680/50) = 2.610$ (nominal) and $\ln(750/50) = 2.708$ (worst-case). Including **+5% resistor tolerance** ($R_{\max}$) and **+20% capacitor tolerance** ($C_{\max}$):

| VFD Bus | Selected Resistor $R$ (Spec) | Nominal $\tau = RC$ | Nominal $t_{50}$ (680 V → 50 V) | Worst-Case $\tau_{\max}$ (+5% $R$, +20% $C$) | Worst-Case $t_{50,\max}$ (750 V → 50 V) | Peak Current (@ 750 V, -5% $R$) | Peak Power / Pulse Energy | Margin vs. 30 s Limit |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Digging VFD** | **2.0 kΩ**, 100 W pulse-rated, ≥1000 V wirewound | 4.40 s | **11.5 s** | 5.54 s | **15.0 s** | 0.395 A | 296 W peak / 743 J | **+50.0% (PASS)** |
| **Thrust Micro-VFD** | **10.0 kΩ**, 50 W pulse-rated, ≥1000 V wirewound | 4.70 s | **12.3 s** | 5.92 s | **16.0 s** | 0.079 A | 59 W peak / 159 J | **+46.7% (PASS)** |

- **Relay Contact Rating:** Minimum **1000 VDC** switching/isolation rating, ≥5 A DC contact current (e.g., sealed HV DC relay/contactor such as TE Connectivity Kilovac / Gigavac / Omron G9EC-class or equivalent 1000 VDC NC relay).
- **Thermal / Pulse Margin:** Standard 100 W and 50 W aluminum-housed wirewound resistors comfortably absorb single-shot pulses of 2–5 kJ (over 3× our worst-case 743 J and 159 J pulses).

---

## 3. Safe-Voltage Indicator Hardware

Before any team member or TBC inspector opens the HV enclosure, safe voltage (`<50 V`) is verified through **two independent layers**:

1. **Primary Hardware Indicator (Enclosure Door — Self-Powered):**
   - A **door-mounted, UL-listed HV DC voltage indicator / 1000 VDC digital panel meter** (wired via current-limiting HV fuses directly across the Digging and Thrust VFD DC buses, or dedicated GracePESDs / Panduit VeriSafe-style DC voltage presence indicator).
   - Remains illuminated whenever DC-bus voltage is **≥30–50 VDC** and extinguishes (or reads `<50 V`) once discharged—completely independent of 120 VAC, 24 VDC, or software.
2. **Secondary Verification (Procedure & Telemetry):**
   - Each VFD's built-in **DC-Bus Charge LED** (visible through enclosure viewing window or after primary door indicator confirms `<50 V`).
   - Optional isolated DC-bus voltage feedback to Teensy 4.1 (`CONTROL_24V_ONLY` transition in [theory-of-operations.md](../theory-of-operations.md)) for GUI status display.
   - **Lock-Out / Tag-Out (LOTO) Live-Dead-Live Check:** Before touching any internal 480 VAC or DC-bus conductors, operators must still confirm 0 V with a **CAT III 1000 V rated multimeter** (Live-Dead-Live verification).

---

## 4. Complete Machine Stored-Energy Inventory (FDP Section 6)

| Energy Domain | Source on Machine | Present? | Magnitude / Hazard | Safing Method | Verification Before Approach / Maintenance |
| :--- | :--- | :---: | :--- | :--- | :--- |
| **Electrical — Capacitive** | Digging VFD + Thrust Micro-VFD DC buses (~680 VDC) | **Yes** | ~617 J nom / ~901 J max | Fail-safe NC bleed relays + 2.0 kΩ / 10.0 kΩ resistors bleed to `<50 V` in **≤16 s** | Door-mounted 1000 VDC safe-voltage indicator shows `<50 V` + CAT III 1000 V multimeter check |
| **Electrical — Batteries / UPS** | Onboard batteries, Li-ion packs, or UPS | **None** | N/A | N/A — all controls powered from TBC 120 VAC → 24 VDC | Visual inspection (no battery hardware installed) |
| **Mechanical — Rotational Kinetic** | Spinning cutterhead, ~150:1 gearbox, and digging motor rotor | **Yes** | Rotational inertia at ~12 RPM cutterhead / ~1800 RPM motor | E-stop removes drive torque (STO / main contactor open); mechanical drag & gearbox bring cutterhead to rest | Telemetry RPM = `0 RPM` + visual confirmation of zero motion before entering exclusion zone |
| **Mechanical — Gravitational Potential** | Elevated thrust carriage / drill string mass | **Yes** | Potential downward drop under gravity | Non-back-drivable thrust drive assumed (no holding brake required); **physical mechanical lock pin / chock** inserted prior to maintenance | Confirm thrust drive is at home/supported position and mechanical lock pin is visibly engaged |
| **Mechanical — Springs / Brakes** | Spring-applied holding brakes or high-energy springs | **None** | N/A | N/A — no spring-applied holding brake in current baseline *(re-evaluate if Mechanical switches to a back-drivable thrust drive)* | Mechanical design sign-off |
| **Pneumatic** | Compressed air tanks / lines | **None** | N/A | N/A — all-electric machine | Visual inspection |
| **Hydraulic** | Hydraulic accumulators / pressurized hoses | **None** | N/A | N/A — all-electric machine | Visual inspection |

---

## 5. Verification Test Plan (Pre-Competition / MRR)
- [ ] **Timed Discharge Test:** Energize both VFDs at 480 VAC, trigger physical E-stop, and record DC-bus voltage vs. time using an isolated HV differential probe / CAT III 1000 V meter to verify `<50 V` in **≤30 s** (target ≤16 s).
- [ ] **Power-Loss Fail-Safe Test:** Disconnect 120 VAC control power while 480 VAC is live and confirm Main Contactor opens and NC bleed relays discharge both buses to `<50 V` in **≤30 s**.
- [ ] **Indicator Verification:** Confirm door-mounted safe-voltage indicator accurately tracks DC-bus voltage and turns off/safe below 50 V with 120 VAC unplugged.
- [ ] **Update Capacitance Values:** Plug in exact datasheet DC-bus capacitance once Digging VFD and Thrust Micro-VFD models are procured.
