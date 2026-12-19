# DRONE_S500 — Intelligent Autonomous Quadcopter

Design, integration and validation of an S500 quadcopter using a Pixhawk 2.4.8 flight controller and ArduPilot (ArduCopter), configured with Mission Planner.

> **Project status:** Milestone 3 — hardware realization and subsystem validation. Test results are recorded only after they have been performed and supported by evidence.

## 1. Project objectives

- Assemble and validate the S500 quadcopter platform.
- Verify the power, radio, propulsion, GPS and compass subsystems.
- Validate the basic ArduPilot flight modes and failsafes.
- Develop autonomous navigation capabilities in a later, separately documented stage.


## 3. Milestone 3 — Physical realisation

The project owner confirms that the S500 was physically assembled and completed a successful flight. The assembly photograph is included in the standalone milestone report supplied for academic review. The repository report records the owner-confirmed result and clearly distinguishes it from tests for which logs or measurements are not yet available.

- [Physical realisation and flight validation report](jalon3/REALISATION_REPORT.md)
- [Subsystem test record](jalon3/TESTS.md)
- [Hardware wiring plan](hardware/WIRING.md)
- [System architecture](docs/SYSTEM_ARCHITECTURE.md)

> Evidence status: the photograph and formatted PDF have not yet been committed as binary assets in this repository. The report above documents the evidence and reported outcome without presenting an unavailable repository attachment as uploaded.

## 2. Hardware inventory

| Function | Component | Status / note |
|---|---|---|
| Frame | S500 (500 mm class) | Project configuration |
| Flight controller | Pixhawk 2.4.8 | Project configuration |
| Firmware | ArduPilot / ArduCopter | Project configuration |
| Ground station | Mission Planner | USB connection documented; no telemetry radio documented |
| Motors | 4 × brushless motors, 1000 KV | User-confirmed |
| ESCs | 4 × 30 A ESCs | User-confirmed |
| Battery | LiPo 3S, 11.1 V nominal, 3300 mAh | Latest user-confirmed specification |
| GPS | GPS module (M8N listed in project records) | Exact module label to verify |
| Power distribution | PDB; PM07 is referenced in earlier project records | Exact wiring and Pixhawk power path require photo/inspection |
| Radio | FlySky FS-i6X + FS-iA6B receiver | Listed in existing project records; reconfirm during inspection |

**Battery note:** A 3S LiPo is nominally 11.1 V and reaches 12.6 V when fully charged. Confirm the battery label and manufacturer limits before use.

**Power note:** Do not connect raw battery voltage directly to the Pixhawk POWER input. Verify the actual power module/regulator, output voltage, polarity and wiring against the Pixhawk documentation before energizing the flight controller.

## 3. Engineering documentation\n\n- [System architecture](docs/SYSTEM_ARCHITECTURE.md)\n- [Proposed hardware wiring plan](hardware/WIRING.md) — proposed only; electrical verification required before power-up.\n- [Original vector system illustration](media/illustrations/s500_system_overview.svg) — conceptual artwork, not a real prototype photograph.\n- [Media policy](media/README.md) — distinguishes illustrative artwork from test evidence.\n\n## 4. Repository structure

- `jalon2/` — Milestone 2 design and architecture dossier.
- `jalon3/JOURNAL.md` — dated technical observations, decisions and issues.
- `jalon3/TESTS.md` — subsystem test plan and evidence tracking.
- `jalon3/NOTE_AVANCEMENT.md` — Milestone 3 progress report.
- `jalon3/HARDWARE_STATUS.md` — confirmed hardware facts and items requiring verification.
- `jalon3/photos/` — inspection and test photographs.
- `jalon3/params/` — parameter backups (`.param`).
- `jalon3/logs/` — flight and dataflash logs.

The PDF files at the repository root are retained as originally uploaded. The Milestone 2 dossier is also retained under `jalon2/`.

## 5. Milestone 3 workflow

1. Inspect the power path and verify voltage safely.
2. Calibrate and verify the radio system.
3. Verify motor numbering, rotation and ESC operation with propellers removed.
4. Verify GPS and compass operation.
5. Conduct controlled flight tests only after all ground checks pass.
6. Validate flight modes, failsafes and (if the platform and conditions permit) an automatic mission and RTL.

**Safety:** Propellers must be removed for bench tests 1–4. Flight tests require a suitable legal test area, a pre-flight checklist, a reliable failsafe configuration and an experienced pilot able to take over. Never treat a planned test as passed until evidence has been recorded.

## 6. Documentation rules

- Use `To do`, `In progress`, `Passed` or `Failed` in the test log.
- A test may be marked `Passed` only when its acceptance criterion is met and evidence is referenced.
- Record configuration changes and parameter backups before and after relevant tests.
- Do not publish battery serial numbers, personal data or private access tokens.
