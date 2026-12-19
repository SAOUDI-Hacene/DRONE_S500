# S500 Hardware Wiring Plan

**Document type:** proposed engineering wiring architecture, not proof of an assembled or verified installation.  
**Flight controller:** Pixhawk 2.4.8 · **Firmware:** ArduCopter · **Power board:** PM07 (listed in existing project journal)  
**Battery:** LiPo 3S, 11.1 V nominal, 3300 mAh (latest user-confirmed specification).

## 1. Design decision

Use the PM07 as the combined battery power-distribution board and regulated flight-controller power module only if the physical board is confirmed to be a genuine PM07 and its exact connectors, pinout, wiring and ratings are verified.

The PM07 documentation specifies regulated 5.2 V / 3 A flight-controller power and analog battery voltage/current telemetry. The 3S battery is within the published PM07 input range. The Pixhawk POWER input must receive regulated power, never raw battery voltage.

## 2. Proposed power and signal architecture

```mermaid
flowchart TB
    BAT["LiPo 3S · 11.1 V nominal · 3300 mAh"]
    PM["Holybro PM07\nPower module + PDB\n(confirm exact revision)"]
    FC["Pixhawk 2.4.8\nArduCopter"]
    E1["ESC 1 · 30 A"] 
    E2["ESC 2 · 30 A"]
    E3["ESC 3 · 30 A"]
    E4["ESC 4 · 30 A"]
    M1["Motor 1 · 1000 KV"]
    M2["Motor 2 · 1000 KV"]
    M3["Motor 3 · 1000 KV"]
    M4["Motor 4 · 1000 KV"]
    GPS["GPS / compass module\nM8N listed; verify exact model"]
    RX["FlySky FS-iA6B receiver\nFS-i6X transmitter"]
    MP["Mission Planner\nWindows 11 · USB on ground"]

    BAT -->|"XT60 battery input"| PM
    PM -->|"regulated 5.2 V + analog telemetry\nPOWER port; verify connector/pinout"| FC
    PM -->|"battery power distribution"| E1
    PM -->|"battery power distribution"| E2
    PM -->|"battery power distribution"| E3
    PM -->|"battery power distribution"| E4
    E1 --> M1
    E2 --> M2
    E3 --> M3
    E4 --> M4
    FC -->|"MAIN OUT 1 · signal + ground"| E1
    FC -->|"MAIN OUT 2 · signal + ground"| E2
    FC -->|"MAIN OUT 3 · signal + ground"| E3
    FC -->|"MAIN OUT 4 · signal + ground"| E4
    GPS <-->|"GPS port; compass/I2C if present"| FC
    RX -->|"PPM to RC IN, or configured iBUS UART\nreceiver power source must be verified"| FC
    MP <-->|"USB · ground configuration/telemetry"| FC
```

## 3. Connections by subsystem

### A. Battery and PM07

1. Battery XT60 connects to the PM07 battery input only after confirming polarity and the board's BAT/IN markings.
2. PM07 distributes battery positive and negative to the four ESC power inputs using the board's intended ESC outputs/pads.
3. PM07 PWR1 connects to a Pixhawk POWER port only after confirming cable pinout, connector compatibility and regulated output with a multimeter.
4. PWR2 is not required for the first setup. Use it only if a documented redundant-power design is deliberately implemented and both power paths are verified.
5. Never feed raw 3S battery voltage to a Pixhawk POWER port.

**Current-rating gate:** the current PM07 product page states that the preinstalled XT60 lead and 12-AWG wire are rated 30 A continuous (60 A burst under 60 seconds), while the PM07 PCB rating is higher. Four 30 A ESC labels do not mean the aircraft continuously draws 120 A, but they also do not prove the supplied battery lead is adequate. Obtain the exact PM07 revision and motor/propeller current data; do not conduct high-throttle tests until the complete battery path, connector and wire ratings exceed the measured/expected maximum current with suitable margin.

### B. ESCs and motors

- ESC battery +/− wires go to the PM07's intended ESC power outputs.
- Each ESC's three motor phase wires connect to its own motor. If rotation is wrong, power down and swap any two of that motor's three phase wires.
- Each ESC signal lead goes to its corresponding Pixhawk MAIN OUT signal pin.
- Connect ESC signal ground to Pixhawk output ground.
- Do not parallel multiple ESC BEC outputs. If the ESCs have BECs, only one verified BEC may feed the servo rail when that rail is needed; isolate the red +5 V wires from the other ESCs. If ESC type/BEC status is unknown, do not assume the rail is powered.
- The PM07 guide says its board does not power the FMU PWM-OUT servo rail. Receiver/servo-rail power must be checked separately.

### C. Quad X motor assignment

For the standard ArduCopter Quad X frame, confirm the physical order using Mission Planner Motor Test with **all propellers removed**.

| Pixhawk output | Motor position (front = nose) | Standard rotation |
|---|---|---|
| MAIN OUT 1 | Front right | CCW |
| MAIN OUT 2 | Rear left | CCW |
| MAIN OUT 3 | Front left | CW |
| MAIN OUT 4 | Rear right | CW |

This is the ArduCopter Quad X layout, not Betaflight or DJI motor order. Do not install propellers until Mission Planner's motor test confirms each numbered motor and its direction against the selected ArduCopter frame diagram.

### D. GPS and compass

- Connect the GPS module to the Pixhawk GPS port using the module's documented cable/pinout.
- If the M8N assembly includes an external compass, connect its I2C lead to the correct I2C port.
- The project record says M8N, but the exact module/connector layout is not visually verified. Do not infer pin order from wire colours alone.
- Mount the GPS/compass away from high-current battery and ESC wiring, following the module maker's guidance.

### E. FlySky radio

The FS-iA6B supports PWM, PPM, i-BUS and S.BUS outputs. For the simplest legacy Pixhawk 2.4.8 arrangement, use the receiver's documented PPM output to RC IN, then calibrate all channels in Mission Planner. i-BUS is an alternative only if a suitable UART and ArduPilot serial configuration are deliberately selected.

**Receiver power is not yet confirmed.** The PM07 guide says PM07 does not supply the FMU PWM-OUT servo rail. Check whether the exact ESCs have a regulated BEC and whether the Pixhawk receiver rail is powered safely. Do not connect multiple BEC red wires in parallel. If no suitable existing 5 V source is present, stop here; the current inventory does not prove that the receiver can be powered.

### F. Ground station

- Pixhawk USB → Windows 11 computer → Mission Planner.
- This is a ground configuration/logging connection, not an in-flight telemetry link.
- No telemetry radio is confirmed in the inventory.

## 4. Not currently available in the confirmed inventory

The current confirmed hardware list does not include a lidar, rangefinder, depth camera, companion computer (Raspberry Pi/Jetson), or obstacle-avoidance sensor. GPS alone cannot detect nearby obstacles. Therefore:

- Basic ArduPilot stabilization, GPS navigation and RTL can be developed with the current flight stack after safe validation.
- Autonomous obstacle detection/avoidance is **not implemented and cannot be claimed** with the currently confirmed parts.
- Any future obstacle-avoidance subsystem must be added as a separately specified hardware/software extension after choosing and acquiring a suitable sensor and companion interface.

## 5. Mandatory pre-power checklist

- [ ] Propellers removed.
- [ ] Battery undamaged; polarity and voltage checked.
- [ ] PM07 model/revision and battery input markings confirmed.
- [ ] Battery lead, XT60, solder joints and wiring current ratings verified.
- [ ] PM07 regulated output measured before connecting to Pixhawk.
- [ ] PM07-to-Pixhawk connector and all six pin functions verified; no forced/adapted cable based only on physical fit.
- [ ] No raw battery voltage on Pixhawk POWER.
- [ ] ESC power polarity and signal-ground wiring checked.
- [ ] Receiver supply voltage and BEC arrangement verified; no BECs paralleled.
- [ ] GPS connector pinout verified.

## 6. Acceptance status

**Status: PROPOSED — NOT PHYSICALLY VERIFIED.** No connection in this document is certified as assembled or tested. Record measured voltages, photos, parameter files and test outcomes in `jalon3/TESTS.md` and `jalon3/JOURNAL.md` only after the corresponding real-world check.


## 7. Technical references

- [Holybro PM07 Quick Start Guide](https://docs.holybro.com/power-module-and-pdb/power-module/pm07-quick-start-guide) — PM07 function, regulated output, ports and current notes.
- [Holybro PM07 product specifications](https://holybro.com/products/pixhawk-4-power-module-pm07) — published input/output and preinstalled lead ratings; verify against the exact board revision in hand.
- [ArduPilot: Powering the Pixhawk](https://docs.ardupilot.org/copter/docs/common-powering-the-pixhawk.html) — power-module and servo-rail principles.
- [ArduPilot: Connect ESCs and Motors](https://ardupilot.org/copter/docs/connect-escs-and-motors.html) — motor order, signal/ground and propeller-off test guidance.
- [FlySky FS-iA6B specifications](https://www.flysky-eu.com/en/rc-receiver/fs-ia6b) — receiver output protocols and supply range.
