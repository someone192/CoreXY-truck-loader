[Engineering portfolio and project notes](PORTFOLIO.md)

# CoreXY truck loader

[Build gallery (74 photos)](gallery/README.md) · [Photo archive (PDF)](gallery/16_CoreXY_Photos.pdf)

[Drawings and electronics](design/README.md) · [Engineering archive (PDF)](design/17_CoreXY_Drawings_and_Electronics.pdf)

I built a gantry to load a model truck. I tested the vacuum gripper with empty jars. I never finished the moving truck platform. The [simulation](media/planning.mp4) shows a plan for 20 boxes. The [hardware test](media/carriage.mp4) shows unloaded motion. My Python planner chooses positions that bring the combined center of mass as close as possible to the center of the bed. In the later version, the planner sends moves over USB to an ESP32 that controls the gantry, the vertical lift and the vacuum gripper.

I built it for the All-Russian School Olympiad (Technology, robotics track). In 2025 I was a prize-winner at the regional stage with it and reached the national final.

Photos of the build and my other robots: https://someone192.github.io

![Welded steel frame in the workshop](media/frame.jpg)

![Early hand-soldered prototype](media/prototype.jpg)

## Why balance the load

When a truck is loaded unevenly, its center of mass shifts to one side or to one end. Some axles carry more weight than they should, and the truck is less stable in turns and when braking. People usually place boxes by feel. I wanted a robot that does the placing and the math at the same time.

## How the ESP32 revision works

```mermaid
flowchart LR
  M[Box masses] --> P[Planner<br/>Python]
  P -- "G-code over USB serial" --> E[ESP32 firmware]
  E --> XY[CoreXY motors A and B]
  E --> Z[Z motor]
  E --> V[Vacuum pump and valve]
  L[Limit switches X, Y, Z] --> E
```

1. The truck bed is a grid of 5 × 4 cells, 68.75 mm each. The planner puts the heaviest boxes in the cells closest to the center, then swaps boxes at random (simulated annealing) to get the center of mass closer to the middle.
2. It sends `G28` to home the machine, then two `G0 X… Y…` moves per box: one to the pickup zone and one to the box's cell.
3. The firmware turns X/Y into steps for the two CoreXY motors (A = X + Y, B = X − Y), moves, lowers the gripper, switches the vacuum and lifts it back up.

## Hardware

| Part | What it is |
|---|---|
| Frame | Steel square tube, welded, on four legs |
| XY motion | CoreXY belt drive, two stepper motors, 20-tooth pulleys, 5 steps per mm |
| Z motion | NEMA 17 stepper motor, rack and pinion |
| Gripper | Suction cup with a vacuum pump and a valve |
| Electronics | At the 2025 national finals I used an Arduino Mega, a CNC Shield and a hand-soldered prototype. I later designed three PCB revisions and tested the ESP32-based [V3 board](electronics/v3-universal.epro) on the loader. |
| Homing | Limit switches on X, Y and Z |

The firmware limits travel to 550 × 500 mm.

## Software

| File | What it does |
|---|---|
| `code.py` | Planner and serial control (Python, needs `pyserial`) |
| `moving_with_g_code.ino` | ESP32 firmware (Arduino, needs the `AccelStepper` library) |

The archived script opens `COM18` at 115200 baud and sends motion commands. The firmware waits 15 seconds after reset. Read the [code walkthrough](docs/code-guide.md) and [known limitations](docs/build.md) before considering a hardware test.

## Who did what

I designed the frame in FreeCAD, welded it, designed the boards, soldered the controls and wrote the planner and firmware. My father advised me on welding. My teacher helped with idler placement and debugging. A friend helped me assemble and debug the loader. I used AI tools for coding and animations. I incorporated some AI-generated code in my robotics work.

## Status

I lost the latest firmware and my notes in 2026. This repository preserves an earlier ESP32 version from April 2026. I took the loader apart to reuse components in later projects.

Known problems in this version:

- The planner only works right if the masses are listed from heaviest to lightest. Otherwise boxes go to the wrong cells.
- The last row of the pickup zone is at Y = 515.6 mm, but the firmware stops at 500 mm, so the commanded position falls about 15.6 mm short.
- Every `G0` command switches the vacuum. If one command gets lost, pick and place swap for every box after it. Gripping should be a separate command.
- The motor signs for X and Y in homeXY() appear reversed relative to moveToXY(). The physical axis mapping is unverified.
- The planner has no overall timeout while waiting for the controller’s reply.
- The X/Y limit switches are on GPIO34 and GPIO35. These ESP32 pins have no internal pull-down resistors, so the board has to have its own. I still need to check that mine does.

## Checking the plan offline

In a later [software review](https://someone192.github.io/files/report.pdf#page=4), I compared two search rules on one example with 20 masses. Over 30 runs, accepting only improvements gave a lower mean best offset (0.131 mm) than simulated annealing (0.234 mm). The animation shows one run with a best offset of 0.33 mm. These figures describe a mathematical model. I did not measure placement accuracy.

[Download the offline comparison and CSV files](https://someone192.github.io/files/calculations.zip). The offline script has no robot I/O.

## Experiments that are not in the robot yet

- [olympiad_project_pybind](https://github.com/someone192/olympiad_project_pybind): the annealing rewritten in C++ and called from Python with pybind11
- [olympiad_project_cv_part](https://github.com/someone192/olympiad_project_cv_part): my first try at training a YOLO model for camera detection, on a test target (not boxes yet)
