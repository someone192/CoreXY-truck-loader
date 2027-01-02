# Build record

[Back to the loader](../README.md)

| Mechanism | 2025 finals | Later revision |
| --- | --- | --- |
| Horizontal drive | Two NEMA 17 motors | Two NEMA 23 motors |
| Vertical drive | NEMA 17, rack and pinion | Retained |
| Electronics | Mega, CNC Shield, soldered prototype | ESP32 Universal PCB |
| Transport | Approximately 700 mm tall | Approximately 200 mm with leg sections and vertical axis removed |

![Early soldered prototype](../media/prototype.jpg)

## Failure and redesign

One end stop failed at the national finals. I bypassed the homing loop during the round so the remaining functions could be demonstrated. Restoring reliable end-stop detection is essential before autonomous homing.

I shortened the legs by roughly 500 mm, added mounts for reassembly and made the vertical axis detachable. The redesign let me fit the frame in a car trunk.

![Belt drive](../media/gantry.jpg)

## Archived software limitations

I lost the latest firmware in 2026. The surviving ESP32 code is from the later redesign. I used an Arduino Mega at the 2025 finals. The earlier repository notes identify these issues in the surviving snapshot.

- Input order matters. Masses must be sorted from heaviest to lightest to preserve box assignments.
- The last pickup row reaches Y = 515.6 mm but the firmware travel limit is 500 mm.
- Each G0 toggles the vacuum. A lost command can reverse the sequence. Explicit grip and release commands would avoid this coupling.
- The bias resistors on the X and Y switch inputs still need a physical check.

The original search logs are unavailable. A later [offline comparison](https://someone192.github.io/files/report.pdf#page=4) used one 20-box example and 30 runs per method. Its results describe planned balance. I did not measure placement accuracy. The homing signs also need to be checked against the coordinate transform, as explained in the [code guide](code-guide.md).

## Design files

Open the .epro files in EasyEDA Pro. The placement CSV files list design references and origins in millimeters from the upper-left outline corner. They are for inspection only. The physical build may differ from library parts and nominal values.
