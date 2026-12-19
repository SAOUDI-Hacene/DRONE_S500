# DRONE_S500

Design, build and test of an S500-frame quadcopter with a Pixhawk 2.4.8 flight controller, running ArduPilot (ArduCopter) and configured with Mission Planner.

## Hardware

| Function | Component |
|---|---|
| Frame | S500 (500 mm class) |
| Flight controller | Pixhawk 2.4.8 (combo with GPS M8N, buzzer, safety switch) |
| Power distribution | PM07 power board |
| Propulsion | 4 brushless motors, 1000 KV, 1045 propellers |
| ESCs | 4 ESCs, 30 A |
| Battery | LiPo 3S, 2500 mAh |
| Radio | FlySky FS-i6X + FS-iA6B receiver |
| Ground station | Mission Planner (USB link, no telemetry radio) |

## Repository contents

- `jalon2/` : Milestone 2 deliverable &mdash; design and architecture dossier (due 20 Dec 2026)
  - `Design_and_Architecture_Dossier_S500_Drone.pdf`
- `jalon3/` : Milestone 3 deliverable &mdash; hardware prototype (due 28 Feb 2027), no simulation
  - `JOURNAL.md` &mdash; technical journal (issues, solutions, decisions)
  - `TESTS.md` &mdash; subsystem test log
  - `NOTE_AVANCEMENT.md` &mdash; progress note
  - `photos/`, `params/`, `logs/` &mdash; evidence (photos, `.param` files, flight logs)
