## H02 — Custom POWER1 Cable: FCHUB-to-Pixhawk

- **Last updated:** 2026-12-03
- **Owner:** Howard
- **Status:** Open — custom-cable approach selected. Electrical compatibility, load capacity and bench verification remain pending.

### Question

Can a custom cable connect the Matek FCHUB-12S V2 to the
Pixhawk 6C Mini POWER1 port for power and analog battery sensing?

### Verified Specifications

| Item | Documented specification | Source |
| --- | --- | --- |
| FCHUB 5V pad output | 5.1 ±0.1 V, 5 A continuous supply capability | [1] |
| Pixhawk POWER1 normal input range | 4.9–5.5 V | [2] |
| Pixhawk POWER1 connector | 6-pin JST-GH, 1.25 mm pitch | [3] |
| POWER1 functions | Two power pins, current sense, voltage sense and two ground pins | [3] |
| JST GH wire range | 30–26 AWG | [4] |
| JST GH current rating | 1 A with 26 AWG wire, subject to manufacturer conditions | [4] |

The documented FCHUB output voltage falls within the POWER1
normal input range. Cable capacity and voltage drop require
separate verification.

### Proposed Cable Arrangement

Retain the FCHUB-12S V2. Use a six-wire pigtail with a JST-GH
connector at the Pixhawk end and soldered connections at the
FCHUB end.

| Item | Proposed specification |
| --- | --- |
| Pixhawk connector | 6-pin JST-GH, 1.25 mm pitch |
| Conductors | Six 26 AWG stranded copper wires |
| Length options | 10 cm or 15 cm |
| Length definition | Connector wire exit to FCHUB solder termination |
| FCHUB termination | Solder to the corresponding pads |
| Final length selection | Based on installed routing, with sufficient slack |

Wire gauge and length remain candidates pending the load budget
and voltage-drop checks.

### Proposed Pin Mapping

| Pixhawk POWER1 pin | Function | FCHUB connection |
| --- | --- | --- |
| 1 | +5 V power input | 5V pad — nominal 5.1 V output |
| 2 | +5 V power input | 5V pad — nominal 5.1 V output |
| 3 | CURRENT1 | Cur pad — signal range, scaling and offset to verify |
| 4 | VOLTAGE1 | 1/21 VBat pad — electrical compatibility to verify |
| 5 | GND | GND pad |
| 6 | GND | GND pad |

Confirm connector orientation using the official pin-number
diagram before assembly.

### POWER1 Load Budget — In Progress

| Load | Supply path | Documented current / Status |
| --- | --- | --- |
| Pixhawk 6C Mini | FCHUB → POWER1 | Board consumption to verify |
| Holybro H-Flow | Pixhawk CAN-port 5 V | Certificate lists 100 mA at 5 V for DroneCAN-Flow_RC02. Revision and peak demand to verify. [5] |
| RC receiver | Pixhawk 5 V | Exact receiver model and current demand pending |
| **Total POWER1 input** | **FCHUB 5.1 V** | **TBD** |

The budget includes the Pixhawk and peripherals powered through it.
The Jetson-powered RPLIDAR and thermal camera are covered in H01.

### Decision and Next Actions

Proceed with the custom-cable design. Final cable parts selection
is pending electrical compatibility and load verification.

- [ ] Verify voltage- and current-sense ranges, scaling and offset.
- [ ] Confirm the RC receiver model and complete the load budget.
- [ ] Check connector loading and cable voltage drop.
- [ ] Finalize cable length, wire gauge and connector parts.
- [ ] Confirm pin orientation and assemble the cable.
- [ ] Test continuity, polarity and output voltages before
      connecting the Pixhawk.
- [ ] Verify stable operation under the intended load.
- [ ] Configure and calibrate battery sensing in PX4.

### Sources

1. [Matek FCHUB-12S V2 specifications](https://www.mateksys.com/?portfolio=fchub-12s)
   - BEC output, current sensing and battery-voltage divider.

2. [PX4 Pixhawk 6C Mini documentation](https://docs.px4.io/main/en/flight_controller/pixhawk6c_mini)
   - POWER1 normal operating-voltage range.

3. [Holybro Pixhawk 6C Mini ports](https://docs.holybro.com/autopilot/pixhawk-6c-mini/pixhawk-6c-mini-ports)
   - POWER1 pin assignments, connector type and pin orientation.

4. [JST GH connector datasheet](https://www.jst.com/wp-content/uploads/2025/06/eGH.pdf)
   - Connector rating, compatible wire range and component options.

5. [Holybro certification documents](https://docs.holybro.com/company/certification-iso-fcc-ce-rohs-etc)
   - H-Flow CE-EMC certificate C8236EU010601E.
   - Model DroneCAN-Flow_RC02, listed input rating 5 V, 100 mA.
