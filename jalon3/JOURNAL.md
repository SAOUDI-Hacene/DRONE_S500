# Technical Journal — S500 Drone

Format: date — observation / issue — action or solution — decision — evidence.

## 2026-12-19

- **Project decision:** Milestone 3 is focused on the physical hardware prototype and subsystem validation. The existing project plan states that simulation is not the Milestone 3 deliverable.
- **Updated battery specification:** the user confirmed a LiPo 3S battery, 11.1 V nominal, 3300 mAh. This supersedes the older 2500 mAh value in the repository.
- **Propulsion configuration:** 4 × 1000 KV motors and 4 × 30 A ESCs (user-confirmed).
- **Ground-station link:** Mission Planner over USB is documented in the project records; no telemetry radio is currently documented.
- **Power-path discrepancy to resolve:** an earlier journal entry stated that the PM07 was wired directly to the Pixhawk POWER port and that the system started. The user's latest description says the battery is connected to the power distribution board only. These descriptions do not establish the complete regulated power path. Do not energize the Pixhawk until the actual board, regulator/power-module output, connector and wiring have been inspected and verified.
- **Next action:** inspect and photograph the battery, PDB/PM07 labels, power module/regulator and Pixhawk POWER connection; then compare a multimeter voltage reading with Mission Planner only after the power path is confirmed safe.
- **Safety:** remove all propellers for bench tests 1–4. Do not perform motor tests with propellers installed.

## YYYY-MM-DD

- **Observation / issue:**
- **Action / solution:**
- **Decision:**
- **Evidence** (photo, log, .param file):
