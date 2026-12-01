# VIGIL System — Hardware Research Log

## H01 — Current Budget: Jetson 12 V Supply

- **Last updated:** 2026-11-30
- **Owner:** Howard
- **Status:** Open — voltage compatibility checked. Configuration selection and current budget remain in progress. Jetson bench verification is pending hardware purchase.

### Question

Can the Matek FCHUB-12S V2's regular 12 V output power the complete Jetson subsystem within the supply, connector and cable ratings?

### Verified Specifications

| Item | Documented specification | Source |
| --- | --- | --- |
| Jetson DC input | 9–20 V | [1], printed p.3 |
| Mating plug | 5.5 mm OD × 2.5 mm ID, 9.5 mm barrel, center positive | [1], Section 3.8 |
| Jetson DC jack rating | 3.5 A | [1], Section 3.8 |
| FCHUB regular 12V output | 4 A continuous, nominally 48 W at 12 V | [2] |
| FCHUB 12 V regulation | Input ≥12 V. Below 12 V, output follows input | [2] |
| FCHUB 12VSW output | 2 A continuous, separate from regular 12V output | [2] |

These ratings describe supply capability and component limits. Actual subsystem consumption remains to be verified.

### Proposed Jetson Configuration

| Item | Proposed configuration | Rationale / Source |
| --- | --- | --- |
| Developer Kit | NVIDIA Jetson Orin Nano Super Developer Kit, 8 GB | Retain the selected computing platform. [3] |
| Carrier board | Original NVIDIA carrier board | Retain the Developer Kit's supplied board and interfaces. [3], [5] |
| Cooling | Supplied heatsink and fan | Retain the original cooling assembly. Installed thermal performance requires testing. [5] |
| Initial power mode | 15 W | Supported by NVIDIA. Application performance requires verification. [4] |
| Storage | SanDisk Extreme 128 GB UHS-I microSD | Meets NVIDIA's recommendation of a 64 GB or larger UHS-I card. Exact SKU pending. [6], [7] |

**Confirmed use case:** Real-time analysis with local storage of alarm images.

**Storage follow-up:** Verify available space after installing JetPack, application dependencies and AI models. Define the image retention policy.

**Configuration status:** Proposed baseline. Complete Developer Kit input-current demand remains TBD. The 15 W mode specifies a module power budget. Complete DC-input demand also depends on the carrier board, cooling, storage and conversion losses.

### Peripheral Configuration Proposals

#### Which RPLIDAR USB adapter should we use?

**Proposal:** Use the A1M8 Development Kit with its supplied SLAMTEC USB adapter and matched communication cable.

**Rationale:** SLAMTEC documents this arrangement for power and UART-to-USB communication. Record the actual scanner and adapter revisions before applying electrical specifications. [8]

#### Which thermal-camera interface board should we use?

**Proposal:** PureThermal 3 + FLIR Lepton 3.5, connected to a Jetson USB-A host port using a USB-A–to–USB-C data cable.

**Rationale:** PT3 documents Lepton 3.x support, USB power and Linux UVC operation. This provides a USB interface for the Lepton. Jetson software integration remains to be tested. [9]

### Load Budget — In Progress

| Load | Supply at load | Peak current (A) | Pending work |
| --- | --- | --- | --- |
| Jetson Developer Kit, including onboard devices, fan and storage, excluding external USB loads | 12 V DC input | TBD | Measure operating, startup and peak input current after purchase |
| RPLIDAR A1 + supplied USB adapter | USB 5 V from Jetson | TBD | Confirm revisions and verify scanner, motor and adapter demand |
| PureThermal 3 + Lepton 3.5, proposed | USB 5 V from Jetson | TBD | Confirm selection and verify combined demand, including shutter events |
| **Complete subsystem — total of the above** | **12 V DC input** | **TBD** | Calculate and measure |

**Bench verification pending:** The Jetson Developer Kit has not yet been purchased. After purchase, we will measure its 12 V DC-input current with the supplied fan and selected storage installed, initially with external USB peripherals disconnected. Testing will cover startup, idle, real-time analysis and alarm-image saving. Peak current remains TBD pending measurement.

The complete subsystem will then be tested with all selected USB peripherals connected. Record the test configuration, input voltage and measurement equipment. Use equipment with sufficient sampling speed to capture startup and transient peaks.

**Budget note:** Refer USB loads to the DC input using power and conversion losses. A complete DC-input measurement already includes connected peripherals.

### Decision and Next Actions

Retain the regular FCHUB 12V output → Jetson DC input arrangement for evaluation.

Voltage compatibility is supported. Final acceptance requires completion of the current budget and bench verification.

- [ ] Finalize the proposed configuration and record exact hardware revisions.
- [ ] Determine documented operating and peak demand for the selected USB peripherals.
- [ ] Verify Jetson USB power limits and peripheral allocation.
- [ ] Calculate total DC-input demand, including conversion losses.
- [ ] Verify cable and mating-plug ratings, dimensions and polarity.
- [ ] After purchase, measure Jetson DC-input current during startup, idle, real-time analysis and alarm-image saving.
- [ ] Test the complete subsystem with all selected USB peripherals connected across the intended battery-voltage range.
- [ ] Compare results with the 4 A BEC, 3.5 A jack and cable/plug limits, allowing operating margin.

### Sources

1. NVIDIA Carrier Board Specification, **SP-11324-001 v1.3**, December 20, 2024.
   - Printed p.3 covers the DC input-voltage range.
   - Printed p.26, Section 3.8 covers DC jack specifications.

2. [Matek FCHUB-12S V2 specifications](https://www.mateksys.com/?portfolio=fchub-12s)
   - Regular 12V and 12VSW ratings and input-voltage conditions.

3. 3. [NVIDIA Developer Kit specifications](https://www.nvidia.com/en-us/autonomous-machines/embedded-systems/jetson/back-to-school/)
   - Module, interfaces and storage support.

4. [NVIDIA JetPack 6.2 release notes](https://docs.nvidia.com/jetson/jetpack/6.2/release-notes/index.html)
   - Supported Super configuration power modes.

5. [NVIDIA Developer Kit hardware description](https://developer.nvidia.com/blog/develop-ai-powered-robots-smart-vision-systems-and-more-with-nvidia-jetson-orin-nano-developer-kit/)
   - Supplied heatsink and fan.

6. [NVIDIA Quick Start Guide](https://docs.nvidia.com/jetson/orin-nano-devkit/user-guide/quick_start.html)
   - Storage requirements.

7. [SanDisk Extreme microSD datasheet](https://documents.sandisk.com/content/dam/asset-library/en_us/assets/public/sandisk/product/memory-cards/extreme-uhs-i-microsd/data-sheet-extreme-uhs-i-microsd-190mbps.pdf)
   - Card capacity, interface and speed classes.

8. [SLAMTEC A1M8 Development Kit User Manual, revision 2.2](https://wiki.slamtec.com/download/attachments/83066883/LM108_SLAMTEC_rplidarkit_usermaunal_A1M8_v2.2_en.pdf?api=v2&modificationDate=1677816296298&version=1)
   - Printed pp.3–6 cover kit contents and the USB adapter.

9. [PureThermal 3 datasheet, revision 2](https://groupgets-files.s3.amazonaws.com/PT3/PT3%20Datasheet%20Rev2%20Oct%202022.pdf)
   - pp.1–2 cover compatibility and interfaces.
   - p.3 provides power-consumption data with a Lepton installed.
