# CoreXY truck loader

I adapted a 3D printer’s belt drive to place boxes in a model truck bed. A planner chooses the cells, two motors position the carriage, and a rack-and-pinion lift lowers the vacuum cup.

**2025 All-Russian School Olympiad · Technology, robotics track · Regional prizewinner and national finalist**

[Belt animation](media/mechanics.mp4) · [Load planning animation](media/planning.mp4) · [Watch the unloaded carriage test](media/carriage.mp4) · [Controller designs](electronics/) · [Engineering notes](docs/build.md)

![Welded steel frame in the workshop](media/frame.jpg)

## From a list of masses to a move

The Python planner assigns boxes to a 5 × 4 grid with 68.75 mm spacing. It starts with heavier boxes near the center and uses simulated annealing to explore swaps. The objective is the squared distance between the combined center of mass and the center of the bed.

| Stage | Implementation |
| --- | --- |
| Plan | [code.py](https://github.com/someone192/CoreXY-truck-loader/blob/main/code.py) sends homing and motion commands over serial using pyserial. |
| Move | [moving_with_g_code.ino](https://github.com/someone192/CoreXY-truck-loader/blob/main/moving_with_g_code.ino) uses AccelStepper on the ESP32. The belt coordinates are A = X + Y and B = X − Y. |
| Pick and place | A NEMA 17 drives the vertical rack. A pump creates suction and a solenoid valve controls release. |

I used AI to help prepare the animations. The linked code is an older snapshot. [Read the known limitations](docs/build.md) before interpreting a run. I tested the gripper with empty jars. The hardware video shows carriage motion without a payload. The loading animation is a simulation. The moving truck platform remained unfinished.

## Reading the code

The original comments are in Russian. The [English walkthrough](docs/code-guide.md) follows a box from the planner to the motor commands and explains a travel limit in the archived version.

## Electronics

I had only V3 manufactured and tested it on the loader. In EasyEDA Pro, import the .epro file and open PCB1. The second PCB document in V3 is empty.

At the 2025 finals I used an Arduino Mega, a CNC Shield and a soldered prototype.

| Revision | Outline, mm | Routing preview | EasyEDA Pro | Component origins |
| --- | --- | --- | --- | --- |
| V1 · Arduino Uno | 112.01 × 124.84 | ![V1](electronics/v1-uno.svg) | [Design](electronics/v1-uno.epro) | [CSV](electronics/v1-uno-placement.csv) |
| V2 · ESP32 | 77.22 × 94.49 | ![V2](electronics/v2-esp32.svg) | [Design](electronics/v2-esp32.epro) | [CSV](electronics/v2-esp32-placement.csv) |
| V3 · Universal | 81.79 × 94.23 | ![V3](electronics/v3-universal.svg) | [Design](electronics/v3-universal.epro) | [CSV](electronics/v3-universal-placement.csv) |

The previews show top and bottom traces and vias. They omit pads and copper pours. Use the original projects for design review.

## My work

I designed the frame in FreeCAD, welded it, soldered the controls, designed the boards and wrote the planner and firmware. My father advised me on welding. My robotics teacher helped with idler placement and debugging. A friend helped me assemble and debug the loader. I incorporated some AI-generated code in my robotics work.

Related experiments include a [C++ solver with Python bindings](https://github.com/someone192/olympiad_project_pybind) and [camera detection on a test target](https://github.com/someone192/olympiad_project_cv_part).
