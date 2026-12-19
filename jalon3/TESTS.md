# Subsystem Tests — Milestone 3

## General safety rules

- **Remove all propellers for tests 1–4.**
- Secure the airframe before bench checks.
- Do not connect raw 3S battery voltage directly to the Pixhawk POWER input.
- Verify the regulated supply, polarity and connector pinout before powering the flight controller.
- Perform flight tests only after ground checks pass, in a suitable legal area, with a competent pilot and a verified failsafe.
- Attach evidence (photo, Mission Planner screenshot, parameter file or log) in `photos/`, `params/` or `logs/`.

## Test record

| # | Subsystem | Objective / acceptance criterion | Result / measurement | Date | Evidence | Status |
|---|---|---|---|---|---|---|
| 1 | Power system | Verify battery condition, battery-path current rating, PM07 revision, regulated Pixhawk supply and compare Mission Planner voltage with multimeter after safe wiring is confirmed | | | | To do |
| 2 | Radio (FS-i6X + FS-iA6B listed) | First verify a safe receiver/servo-rail 5 V supply and avoid parallel BECs; then calibrate roll, pitch, yaw, throttle, mode switch and failsafe | | | | To do |
| 3 | Motors and ESCs | With propellers removed: verify motor numbering, rotation direction against the selected ArduPilot Quad X frame, ESC response and calibration procedure | | | | To do |
| 4 | GPS and compass | Verify GPS detection, satellite reception and compass calibration; check orientation and interference | | | | To do |
| 5 | Stabilize flight | Controlled low-altitude test; verify stable attitude and pilot control | | | | To do |
| 6 | AltHold / Loiter | Verify altitude hold, then position hold under suitable GPS and environmental conditions | | | | To do |
| 7 | Failsafe | Verify configured radio-loss behavior in a controlled test; document low-battery failsafe only if safely tested | | | | To do |
| 8 | Auto mission / RTL | Verify a conservative waypoint mission and Return-to-Launch behavior only after prior tests pass | | | | To do |

Allowed status values: `To do`, `In progress`, `Passed`, `Failed`.

A test is **Passed** only when the acceptance criterion is met and the evidence field references the corresponding file. Record failures and corrective actions in [JOURNAL.md](JOURNAL.md).
