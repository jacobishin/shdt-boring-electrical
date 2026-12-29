# Motor Drive & High-Voltage Switching

High-level requirements for sponsored **Digging** and **Thrust** motors/VFDs, the **480 VAC switching & safety-inhibit** approach, and **HV stored-energy discharge**. Exact part numbers and wiring details will be finalized once motors and VFDs are locked in.

---

## 1. Motor & VFD Requirements (Sponsorship Spec)

Derived from [power-budget.xlsx](power-budget.xlsx) and [icd.md](../software/icd.md):

| Requirement | Digging (Main) | Thrust |
| :--- | :--- | :--- |
| **Input Power** | 480 VAC, 3-phase, 60 Hz | 480 VAC, 3-phase, 60 Hz |
| **Power / Current** | **20 HP** nominal (adaptable 15–25 HP), ≥ 27 A cont. (≥ 34 A if 25 HP) | **1–3 HP** (sized to final thrust motor FLA) |
| **Overload** | ≥ 150% for 60 s (~200% short breakaway torque) | ≥ 150% for 60 s, bidirectional (fwd/rev) |
| **Control** | Open-loop vector control; RS-485 **Modbus RTU** with **1 s** comm-loss stop | RS-485 **Modbus RTU** with **1 s** comm-loss stop |
| **Safety Inhibit** | Built-in **Dual-Channel STO** (24 VDC) | Built-in **Dual-Channel STO** (24 VDC) |
| **Stored Energy** | Exposed `+DC`/`-DC` terminals **or** native bleed to `<50 V` in `≤30 s` | Exposed `+DC`/`-DC` terminals **or** native bleed to `<50 V` in `≤30 s` |

Total 480 VAC peak draw stays well under the **100 kW** NABC cap (~37.5 kW simultaneous peak @ 150% + 25% margin).

---

## 2. HV Switching & Hardwired Safety Inhibit

Both drives share one upstream 480 VAC safety cutoff so any hardwired trip removes all hazardous motion with no software in the loop:

```text
480 VAC Intake ─► LOTO Disconnect ─► RCM ─► Main 480V E-Stop Contactor ─► Branch Protection ─► Digging & Thrust VFDs
```

- **Hardwired Safety Loop:** Latching E-Stop (NC), RCM ground-fault contact (NC), and Teensy Watchdog Relay (NO) feed a 24 VDC **Safety Relay** (manual reset + contactor EDM monitoring).
- **On Any Trip:** The Safety Relay cuts Switched 24 VDC, simultaneously opening the **Main 480 V Contactor** and triggering **Dual-Channel STO** on both VFDs.
- **Preliminary Hardware Class** *(to finalize with VFDs)*: 63 A 600 V LOTO disconnect, VFD-compatible ground-fault RCM, 50 A 480 V 3-pole 24 VDC contactor (with NC aux for EDM), manual-reset 24 VDC safety relay (`PSR-MC20` class), and UL 489 breakers/fuses sized per VFD manuals.

---

## 3. Stored HV Energy Discharge (`<50 V` in `≤30 s`)

Full calculations and non-electrical energy inventory are in [stored-energy.md](stored-energy.md).

- **Plan:** Standard VFDs typically take 3–5 minutes to self-discharge. Once VFDs are confirmed, check native bleed time and `+DC`/`-DC` terminal availability.
- **If External Bleed Is Needed:** Each VFD DC bus uses a **1000 VDC NC bleed relay** (de-energizes closed on power loss) in series with a **1000 VDC fuse** and **pulse-rated bleed resistor** (preliminary sizing: `2.0 kΩ / 100 W` digging, `10.0 kΩ / 50 W` thrust → `<50 V` in **≤16 s** worst-case).
- **Safe-Voltage Verification:** Self-powered, UL-listed door-mounted **1000 VDC indicator** (e.g., `GracePESDs R-3W` class, off below 50 V) plus LOTO multimeter check before opening the enclosure.
