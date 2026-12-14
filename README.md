# Queen's Hyperloop Boring Electrical

Electrical and software system development for the Queen's Hyperloop Boring Team.

## Current Status

Current milestone: **M3 - FDP**

The current focus is defining the high-level electrical architecture and identifying the main design work for M2.

See GitHub Issues and Milestones for active work.

## System Architecture

The current design uses:

- 480 VAC for the main high-power motor path
- 120 VAC for control and support power
- a 24 VDC control and instrumentation bus
- separate high-level and low-level control layers
- a hardware safety path independent of normal control software

The design is split into 3 primary subsystems: power, control, and software. Safety is a consideration across all three. 

See [Electrical Architecture](docs/architecture.md).

## Repository Structure

```text
boring-electrical/
├── README.md
├── CONTRIBUTING.md
│
├── docs/
│   ├── requirements.md
│   ├── architecture.md
│   ├── power.md
│   ├── control.md
│   ├── software.md
│   └── decisions/
│       ├── power-distribution.md
│       └── ...
│
├── hardware/
│
├── firmware/
│
├── software/
│
└── .github/
    ├── ISSUE_TEMPLATE/
    │   └── task.md
    └── pull_request_template.md
```

## Key Documents

- [Electrical Requirements](docs/requirements.md)
- [Electrical Architecture](docs/architecture.md)
- [Power](docs/power.md)
- [Control](docs/control.md)
- [Software](docs/software.md)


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
