# Progress Note — Milestone 3

Project: S500 quadcopter — Pixhawk 2.4.8 / ArduPilot  
Academic context: PPP RSI, 4th year, USTHB  
Author: SAOUDI Hacene  
Repository: https://github.com/SAOUDI-Hacene/DRONE_S500  
Target date currently recorded in the project plan: 28 February 2027

## 1. Hardware configuration

The latest user-confirmed configuration is:
- S500 frame and Pixhawk 2.4.8 flight controller.
- 4 brushless motors, 1000 KV each.
- 4 ESCs, 30 A each.
- LiPo battery, 3S, 11.1 V nominal, 3300 mAh.
- Battery currently described by the user as connected to the power distribution board.
- Windows 11 and Mission Planner development/ground-station environment.

The project records also list a GPS M8N, FlySky FS-i6X transmitter and FS-iA6B receiver, and a PM07 board. Their exact installed wiring and labels must be checked against the physical hardware before being treated as verified.

## 2. Test status

No subsystem test is marked as passed in this report until the test has actually been performed and evidence has been saved. See [TESTS.md](TESTS.md).

## 3. Known issue / discrepancy

Older repository text listed a 2500 mAh battery; this has been updated to the latest user-confirmed 3300 mAh specification. The power-path description also needs physical verification: the earlier journal described a PM07-to-Pixhawk POWER connection, while the latest user description says the battery is connected to the PDB only.

## 4. Current technical limitations\n\nThe confirmed inventory does not yet include an obstacle sensor (lidar/rangefinder/depth camera) or an onboard companion computer. Obstacle detection and avoidance are therefore not implemented and must not be claimed as demonstrated. The PM07-to-Pixhawk connector/pinout, battery lead current rating and receiver power source also remain verification gates. See [WIRING.md](../hardware/WIRING.md).\n\n## 5. Remaining work

1. Photograph and identify the battery, PDB/PM07 and Pixhawk power wiring.
2. Verify regulated Pixhawk supply voltage and polarity before connecting power.
3. Complete ground tests 1–4 with propellers removed.
4. Record evidence and results in TESTS.md, JOURNAL.md, photos/, params/ and logs/.
5. Proceed to controlled flight tests only after the ground checks and safety review pass.

## 6. Evidence

- Photos: [photos/](photos/)
- Parameter backups: [params/](params/)
- Flight logs: [logs/](logs/)

**Current state:** preparation and documentation update. Physical test results are pending.
