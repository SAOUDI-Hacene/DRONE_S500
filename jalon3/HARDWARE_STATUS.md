# Hardware Status and Verification Record

This file separates user-confirmed specifications from items found in earlier repository records that still require physical inspection.

## Confirmed by the user

| Item | Current information |
|---|---|
| Frame | S500 |
| Flight controller | Pixhawk 2.4.8 |
| Battery chemistry | LiPo |
| Battery configuration | 3S |
| Battery nominal voltage | 11.1 V |
| Battery capacity | 3300 mAh |
| Battery connection as described | Connected to the power distribution board |
| Motors | 4 × 1000 KV |
| ESCs | 4 × 30 A |
| Computer | Windows 11 |

## Listed in earlier repository records — verify on the hardware

| Item | Existing record | Verification needed |
|---|---|---|
| Power board | PM07 | Read exact model/label and inspect all connections |
| Pixhawk power | Earlier journal says PM07-to-POWER port | Resolve against latest description and photograph actual wiring |
| GPS | M8N | Confirm module label and cable connections |
| Radio | FlySky FS-i6X + FS-iA6B | Confirm receiver model, channel mapping and failsafe |
| Propellers | 1045 | Confirm exact size/type and motor compatibility before flight |

## Mandatory power-path checks

Before connecting or powering the Pixhawk:

1. Identify whether a dedicated power module or regulated BEC is present.
2. Confirm its output voltage and current capability against the Pixhawk 2.4.8 documentation.
3. Verify connector pinout, polarity and continuity.
4. Confirm the Pixhawk POWER port is not being fed raw 3S battery voltage.
5. Measure the regulated output with a multimeter before connecting it to the flight controller.
6. Record clear photographs and measured values in the technical journal.

Do not infer a safe power connection from the name PM07 alone. The exact board revision, output and wiring must be verified.

## Wiring design\n\nSee [proposed wiring plan](../hardware/WIRING.md) and [system architecture](../docs/SYSTEM_ARCHITECTURE.md). The PM07 is a plausible combined PDB/power-module choice for a 3S pack, but the exact board revision, connector pinout, current path and receiver supply remain verification gates. Do not power up based on the diagram alone.\n\n## Evidence log

| Date | Item inspected | Observation / measurement | Evidence file | Verified by |
|---|---|---|---|---|
| Pending | Battery label | | | |
| Pending | PDB / PM07 label | | | |
| Pending | Regulated output | | | |
| Pending | Pixhawk POWER wiring | | | |
