# CEILBOT — Smart Cleaning Robot

A drone-based roof-surface cleaning concept documented in the supplied project report. The design combines a custom 3D-printed frame, four 720 coreless propulsion motors, IR remote control, an IR proximity sensor, and a compact vacuum module powered by an additional 720 motor.

> **Source preservation:** The original Word report and IEEE-format PDF are included unchanged in `docs/source_files/`. The two IEEE PDFs supplied were byte-identical; one canonical copy is included to avoid duplication. A PowerPoint was not present among the files available when this ZIP was prepared.

## Project information
- **Project title:** Ceilbot – Smart Cleaning Robot
- **Department:** Electronics and Communication Engineering
- **Institution:** BITM, Ballari
- **Project guide:** Mrs. Nilam Chedda
- **Project associates (as listed in report):** I N Anjali, Kruthik E K, M Pavan Sai, Praveen U

## Project concept
The report describes a lightweight drone-based device intended to remove dust and debris from roof surfaces. An operator uses an IR remote for basic maneuvering. An IR proximity sensor detects when the drone approaches the roof surface and triggers the vacuum motor; the vacuum is switched off when the drone moves away.

## Main hardware described
| Subsystem | Components |
|---|---|
| Frame | Custom 3D-printed drone frame and vacuum housing |
| Propulsion | 4 × 720 coreless motors and propellers |
| Cleaning | 1 × 720 motor with mini fan / impeller |
| Remote control | IR remote and IR receiver |
| Sensing | IR proximity sensor |
| Control | Motor driver / control circuitry; flight controller is listed as optional |
| Power | Rechargeable battery |

## Software and tools mentioned in the report
Arduino IDE, Embedded C / Arduino programming, ESP-IDF, PlatformIO, Proteus, Tinkercad Circuits, MATLAB, CAD tools, and 3D-printing slicers. These are tools referenced in the source report; this repository does not claim that source firmware was supplied.

## Repository layout
- `README.md` — project landing page.
- `docs/source_files/` — original supplied report and IEEE paper.
- `docs/project_documentation/` — structured summaries of project concept, methodology, and requirements.
- `diagrams/` — conceptual system block diagram and figures extracted from the IEEE paper.
- `hardware/project_photos/` — images extracted from the Word report.
- `software/firmware/` — reserved for the team's actual firmware.
- `presentation/` — reserved for the PowerPoint presentation, not yet supplied.

## System workflow
1. Operator sends movement commands using the IR remote.
2. IR receiver passes commands to the control electronics.
3. Control electronics drive the motor drivers and four propulsion motors.
4. IR proximity sensor detects the roof surface.
5. Vacuum motor activates near the surface and deactivates when the drone moves away.

See `diagrams/System_Block_Diagram.png`.

## Important accuracy and safety notes
- The diagram is a conceptual system overview, **not a pin-to-pin wiring diagram**.
- The supplied materials do not provide a complete verified firmware listing, full pin map, calibrated sensor threshold, or measured performance dataset.
- Verify motor-driver ratings, battery capability, propeller compatibility, center of gravity, sensor behavior, and fail-safe behavior before operating the prototype.
- Test modules independently in a controlled environment and use suitable physical safeguards.
- Refer to the original report for authoritative project-specific details.

## Getting started
Start with `docs/project_documentation/Project_Overview.md`, then consult the complete source report in `docs/source_files/`.

## Contributors
- I N Anjali
- Kruthik E K
- M Pavan Sai
- Praveen U

## License
No license was specified in the supplied materials. No license file is added so that licensing terms are not invented. The project contributors should choose and approve a license before publishing.
