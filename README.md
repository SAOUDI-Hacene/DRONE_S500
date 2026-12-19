# DRONE_S500
# S500 Quadcopter — Pixhawk 2.4.8

## Project Overview

This project focuses on the assembly, configuration, and validation of an S500 quadcopter using a Pixhawk 2.4.8 flight controller and ArduPilot.

## Hardware Components

- S500 quadcopter frame
- Pixhawk 2.4.8 flight controller
- FlySky FS-i6X transmitter
- FlySky FS-iA6B receiver
- 4 × 1000KV brushless motors
- 4 × 30A ESCs
- 3S LiPo battery — 11.1V, 3300mAh, 35C

## Project Objectives

- Assemble and inspect the quadcopter.
- Configure the flight controller using Mission Planner.
- Calibrate the available sensors and radio controls.
- Verify motor operation and flight stability.
- Document safety constraints and validation procedures.

## Documentation

The project specifications, hardware inventory, constraints, validation criteria, and preliminary schedule are available in:

`Project_Specifications_S500_Pixhawk.pdf`

## Current Limitations

The current hardware inventory does not establish autonomous obstacle detection or avoidance capabilities. These functions are outside the validated scope of this document.

## Safety

All configuration and motor tests must follow appropriate safety procedures. Propellers must be removed during ground configuration and motor testing.

## Author

Hacene Saoudi  
Robotics and Intelligent Systems  
USTHB — Algeria
## Drone S500 — avancement

- `jalon2/` : dossier de conception et architecture (Jalon 2, échéance 20/12/2026)
- `jalon3/` : réalisation du prototype (Jalon 3, échéance 28/02/2027)
  - `JOURNAL.md` : journal technique (problèmes, solutions, décisions)
  - `TESTS.md` : tests par sous-ensemble
  - `NOTE_AVANCEMENT.md` : note d'avancement
  - `photos/`, `params/`, `logs/` : preuves (photos, fichiers `.param`, journaux de vol)

Matériel : cadre S500, Pixhawk 2.4.8 (ArduPilot / ArduCopter), 4 moteurs 1000 KV, ESC 30 A, hélices 1045, LiPo 3S 2500 mAh, FlySky FS-i6X + FS-iA6B, power board PM07, GPS M8N. Station sol : Mission Planner (liaison USB).
