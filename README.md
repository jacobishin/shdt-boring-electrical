# Queen's Hyperloop Boring Electrical

Electrical and software system development for the Smith Hyperloop Design Team (SHDT) Boring Machine.

## Current Status

Current milestone: **M3 - FDP**

The current focus is finalizing the electrical architecture, safety circuits, power budget, sensor interfaces, and software ICD for the Final Design Package (FDP).

See GitHub Issues and Milestones for active work.

## System Architecture

The current design uses:

- 480 VAC 3-phase for the main high-power motor path (Digging & Thrust VFDs)
- 120 VAC for control/cooling power (Circuit #1) and the Surface Operator Station (Circuit #2)
- a single 24 VDC supply (`Mean Well NDR-240-24`) split into fused Unswitched and Safety-Relay-Switched branches
- separate high-level (Surface Raspberry Pi 5) and low-level (Onboard Teensy 4.1) control layers over shielded Ethernet
- a hardwired safety loop (`E-Stop NC + RCM NC + Teensy Watchdog Relay NO → Safety Relay → Main 480 V Contactor & VFD STO`) independent of normal control software

The design is split into 3 primary subsystems: Power, Control, and Software. Safety is a shared responsibility across all three.

See [Electrical Architecture](docs/architecture.md) and [Theory of Operations](docs/theory-of-operations.md).

## Repository Structure

```text
SHDT-Boring-Electrical/
├── README.md
├── docs/
│   ├── theory-of-operations.md
│   ├── requirements.md
│   ├── architecture.md
│   ├── io-list.md
│   ├── power/
│   ├── control/
│   ├── software/
│   ├── diagrams/
│   └── decisions/
├── firmware/
└── software/
```

## Key Documents

- [Theory of Operations](docs/theory-of-operations.md)
- [Electrical Requirements](docs/requirements.md)
- [Electrical Architecture](docs/architecture.md)
- [Master I/O List](docs/io-list.md)
- [Power Subsystem](docs/power/README.md)
- [Control Subsystem](docs/control/README.md)
- [Software Subsystem](docs/software/README.md)
- [Interface Control Document (ICD)](docs/software/icd.md)

## Workflow

1. Pick an assigned GitHub Issue.
2. Create a branch from `main`.
3. Make your changes.
4. Commit and push your branch.
5. Open a Pull Request.
6. Ask another electrical member/manager for review.
7. Merge after review.

## Questions

If you're not sure about something, feel free to ask.
