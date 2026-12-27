# CoreXY loader | Drawings and electronics

[Project overview](../README.md) · [Build photos](../gallery/README.md) · [Complete PDF](17_CoreXY_Drawings_and_Electronics.pdf)

Select a sheet to enlarge it. Page numbers match the PDF.

## Contents

- [02 · Early arm concept](#sheet-02)
- [03 · Frame in plan and elevation](#sheet-03)
- [04 · Overall frame dimensions](#sheet-04)
- [05 · V1 — Arduino Uno](#sheet-05)
- [06 · V2 — ESP32](#sheet-06)
- [07 · V3 — Universal board](#sheet-07)
- [Source files and formats](#source-files-and-formats)

<a name="sheet-02"></a>

## Early arm concept

I originally planned to put an arm on the gantry. I later switched to a vertical lift.

[![Early arm concept](page-02.png)](page-02.png)

[Contents](#contents)

<a name="sheet-03"></a>

## Frame in plan and elevation

These early views show the crossbeam from above and the legs from the front.

[![Frame in plan and elevation](page-03.png)](page-03.png)

[Contents](#contents)

<a name="sheet-04"></a>

## Overall frame dimensions

I redrew the original frame from its overall measurements. Dimensions are in millimeters.

[![Overall frame dimensions](page-04.png)](page-04.png)

[Contents](#contents)

<a name="sheet-05"></a>

## V1 — Arduino Uno

112.0 × 124.8 mm. This first design stayed on my computer.

[![V1 — Arduino Uno](page-05.png)](page-05.png)

[EasyEDA Pro](../electronics/v1-uno.epro) · [Routing SVG](../electronics/v1-uno.svg) · [Component positions](../electronics/v1-uno-placement.csv) · [Contents](#contents)

<a name="sheet-06"></a>

## V2 — ESP32

77.2 × 94.5 mm. I switched controllers to fit the design on a smaller board.

[![V2 — ESP32](page-06.png)](page-06.png)

[EasyEDA Pro](../electronics/v2-esp32.epro) · [Routing SVG](../electronics/v2-esp32.svg) · [Component positions](../electronics/v2-esp32-placement.csv) · [Contents](#contents)

<a name="sheet-07"></a>

## V3 — Universal board

I added the gripper controls to this revision and tested the assembled board on the loader.

[![V3 — Universal board](page-07.png)](page-07.png)

[EasyEDA Pro](../electronics/v3-universal.epro) · [Routing SVG](../electronics/v3-universal.svg) · [Component positions](../electronics/v3-universal-placement.csv) · [Contents](#contents)

## Source files and formats

[PCB comparison for both robots (PDF)](15_PCB_Designs.pdf) · [Electronics folder](../electronics/)

Download the .epro file and import it into EasyEDA Pro to inspect the board. The SVG shows routing only. The CSV lists component positions.

[Contents](#contents) · [Project overview](../README.md)
