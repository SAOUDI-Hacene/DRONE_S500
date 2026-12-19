# Technical Journal — S500 Drone

Format: date - issue / observation - solution - decision.

## 2026-12-19

- **Decision**: no simulation for Milestone 3; the assembled hardware prototype is the deliverable presented.
- **Confirmed configuration**: ArduPilot (ArduCopter), 30 A ESCs, LiPo 3S 2500 mAh battery, FlySky FS-i6X + FS-iA6B radio.
- **Observation**: no telemetry radio; the link to Mission Planner is by USB cable, ground only.
- **Observation**: the PM07 power board (sold for Pixhawk 4 / 5X / 6X) is wired directly to the Pixhawk 2.4.8 POWER port and the system starts correctly.
  - To do: compare the voltage shown in Mission Planner with a multimeter reading; adjust `BATT_VOLT_MULT` (and `BATT_AMP_PERVLT`) if the gap is significant.

<!-- Copy the template below for each new entry -->

## YYYY-MM-DD

- **Observation / issue**:
- **Solution**:
- **Decision**:
- **Evidence** (photo, log, .param file):
