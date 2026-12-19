# Subsystem Tests — Milestone 3

## General safety rules

- **Remove all propellers for bench tests.**
- Secure the airframe before bench checks.
- Do not connect raw 3S battery voltage directly to the Pixhawk POWER input.
- Verify the regulated supply, polarity and connector pinout before powering the flight controller.
- Flight tests must be conducted in a suitable legal area, with a competent pilot and a verified failsafe.
- Keep supporting evidence (photos, Mission Planner screenshots, parameter files and logs) in the relevant evidence folders.

## Test record

| # | Subsystem | Objective / acceptance criterion | Result / measurement | Date | Evidence | Status |
|---|---|---|---|---|---|---|
| 1 | Power system | Verify battery condition, battery-path current rating, PM07 revision, regulated Pixhawk supply and compare Mission Planner voltage with a multimeter | Not documented in this repository | — | — | To do |
| 2 | Radio (FS-i6X + FS-iA6B listed) | Verify safe receiver/servo-rail 5 V supply; calibrate roll, pitch, yaw, throttle, mode switch and failsafe | Not documented in this repository | — | — | To do |
| 3 | Motors and ESCs | With propellers removed: verify motor numbering, rotation direction against selected ArduPilot frame, ESC response and calibration | Not documented in this repository | — | — | To do |
| 4 | GPS and compass | Verify GPS detection, satellite reception, compass calibration and orientation | Not documented in this repository | — | — | To do |
| 5 | Flight test | Demonstrate controlled flight and stable pilot control | **Reported successful by the project owner; quantitative flight data not supplied** | — | Owner confirmation; assembly photo is documented separately | Reported successful |
| 6 | AltHold / Loiter | Verify altitude hold and position hold under suitable conditions | Not separately documented | — | — | To do |
| 7 | Failsafe | Verify configured radio-loss and low-battery failsafe behavior in controlled tests | Not documented | — | — | To do |
| 8 | Auto mission / RTL | Verify waypoint mission and Return-to-Launch after prior safety checks | Not documented | — | — | To do |

## Interpretation

The project owner confirms that the assembled S500 completed a successful flight. This report records that result as an owner-reported outcome. It does not invent measurements or claim that separate modes, failsafes, endurance or autonomous missions were tested.

For the complete physical realisation summary, see [REALISATION_REPORT.md](REALISATION_REPORT.md). Record future measurements and supporting files here and in [JOURNAL.md](JOURNAL.md).
