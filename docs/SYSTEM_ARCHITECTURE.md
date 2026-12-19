# System Architecture — DRONE_S500

## Current system boundary

The present prototype is an ArduPilot-controlled S500 quadcopter. Pixhawk 2.4.8 is the real-time flight controller. Mission Planner on Windows 11 is used for ground configuration and monitoring over USB. The GPS/compass provides navigation/heading inputs when correctly installed and calibrated. The FlySky radio provides manual pilot commands.

```mermaid
flowchart LR
  PILOT["Pilot"] --> TX["FlySky FS-i6X"]
  TX --> RX["FS-iA6B receiver"]
  RX --> FC["Pixhawk 2.4.8\nArduCopter"]
  GPS["GPS / compass\nM8N listed"] --> FC
  FC --> ESC["4 × 30 A ESCs"]
  ESC --> MOT["4 × 1000 KV motors"]
  BAT["3S 3300 mAh LiPo"] --> PM["PM07 power module / PDB"]
  PM --> ESC
  PM --> FC
  PC["Windows 11\nMission Planner"] <-->|"USB · ground only"| FC
```

## Functional responsibilities

| Subsystem | Responsibility | Current status |
|---|---|---|
| Flight controller | Stabilization, mixing, arming checks, flight modes and failsafes | Hardware listed; tests pending |
| Power | Battery distribution, regulated FC supply and battery monitoring | PM07 listed; exact wiring/rating verification pending |
| Propulsion | Convert ESC commands into motor thrust | Hardware listed; motor tests pending |
| Radio control | Pilot command input | FS-i6X/FS-iA6B listed; receiver power and calibration pending |
| Navigation | GPS position and compass heading | M8N listed; exact module and calibration pending |
| Ground station | Setup, telemetry over USB while on ground, mission planning and logs | Mission Planner/Windows 11 confirmed |
| Obstacle avoidance | Detect obstacles and plan safe avoidance | Not available in confirmed hardware inventory |

## Control and safety hierarchy

The Pixhawk running ArduCopter remains responsible for the stabilization loop and flight-critical failsafes. Mission Planner is a ground station, not the onboard flight controller. A future companion computer or obstacle sensor, if added, must provide bounded high-level guidance and must not bypass ArduPilot's arming checks, attitude control or failsafe behavior.

## Development stages

1. Verify power and electrical interfaces.
2. Calibrate and verify radio, ESCs, GPS and compass on the bench.
3. Validate Stabilize and other flight modes in a controlled test area.
4. Verify radio failsafe and RTL.
5. Only after the baseline aircraft is safe, design a separate obstacle-detection subsystem.
