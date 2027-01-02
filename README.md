# 5-Axis Laser Cutting Simulation

> Portfolio case study: route planning and simulation for a concept 5-axis CNC laser-cutting machine.

<img src="simulation.gif" alt="Webots simulation of the laser head performing a cutting job" width="850">

## Overview

During my Mechatronics internship at AV Flexologic (February to April 2026), I developed a route-planning system that turns cutting points and bevel angles into machine movements and G-code for flexographic printing plates. The movements are simulated and validated in Webots.

## My contribution

- Forward and inverse kinematics for a laser head with X, Y, Z, A and B axes
- Route planning for line and point cutting paths
- Over-cut and under-cut handling for bevel transitions
- Corner rounding with intermediate path points
- Mechanical-limit checks and collision-safe movement sequences
- Correction for a shifted plate, with a first version for a rotated plate
- G0/G1 G-code generation and validation in simulation

## Workflow

```mermaid
flowchart LR
    A[Points and bevel angles] --> B[Plate offset correction]
    B --> C[Corner strategy]
    C --> D[Inverse kinematics]
    D --> E[Limits and safe movement order]
    E --> F[G-code]
    F --> G[Replay and validation]
```

## The machine

<img src="Lasercutter-overview.png" alt="CAD overview of the 5-axis laser-cutting machine" width="850">

A SOLIDWORKS model was the geometric reference. The machine was rebuilt manually in Webots and controlled with Python.

<img src="Webots-simulation-overview.png" alt="Webots simulation model of the machine" width="850">

| Axis | Function | Range |
|---|---|---|
| X | Linear movement | 0 to 2148 mm |
| Y | Linear movement | 0 to 1460 mm |
| Z | Translation along the laser beam | 0 to 34.16 mm |
| A | Rotation around the vertical axis | ±360° |
| B | Bevel tilt | ±30° |

<img src="Laserhead-axis-layout.png" alt="Axis layout of the laser head" width="850">

## From input file to bevel cut

Each row of the input file defines the end point of a movement or cut and the bevel angle.

<img src="Laser-plot.png" alt="Input file, bevel angle per edge, edge cross-sections and three corner movements" width="850">

The bottom of the cut follows the target contour, while tilting the head shifts the top of the cut sideways (up to 3.46 mm in this 6 mm example).

- **Corner rounding (A):** at a constant bevel angle, the A axis rotates in small steps around the bottom point.
- **Over-cut (B, C):** the cut runs past a corner or starts before it, so that the top face is closed too. The extra cut lies in the scrap material.

## Plate offset integration

A manually placed plate is never in exactly the same position. The planner takes an x offset, y offset and rotation (on a real machine to be measured by a camera), moves the plate in the simulation and transforms the cutting points. The rotation is around the lower-left corner of the plate. The animation at the top uses an offset of 0.2 m in both x and y, without rotation.

<img src="plate-offset.png" alt="Nominal plate position compared with a shifted and rotated plate" width="700">

## G-code generation and replay

1. While the planned path is simulated, every movement is written as a G-code line: `G0` for positioning and `G1` for cutting moves. X, Y and Z are in mm, A and B in degrees.
2. The machine is then calibrated again and the G-code file is read back and executed line by line. During `G1` moves, the X and Y speeds are scaled so that both axes arrive at the same time.
3. Both runs are logged and compared.

The extra `C` value only moves the upper measuring point in the simulation and is not a machine axis.

The full output for the example plate is in [example_plate.gcode](example_plate.gcode). It starts like this:

```gcode
G0 X258.0 Y425.0
G0 A0.0
G0 X278.0 Y425.0
G0 Z0
G0 B15.000035076525 C0.2117
G0 Z7.789
G0 X278.0 Y425.0
G0 A-135.0
G0 X330.4164 Y158.914
G1 X308.0891 Y181.2413
```

X and Y are axis positions, not points on the plate: the tool offset of the tilted head is already included. The file is prototype output for the simulation and contains no feed rates or laser on/off commands, so it is not ready to run on a machine.

The main equations are explained in [FORMULAS.md](FORMULAS.md).

## Collision avoidance

A valid end position is not automatically a safe movement. The controller checks the laser head against restricted zones around the beams and the front cover. When needed, it changes the movement order, adjusts the movement order or adds an intermediate move. Contact with a zone stops the simulation.

<img src="Red-zones-overview.png" alt="Restricted collision zones in Webots" width="850">

## Validation and result

The Tool Center Point was logged every 5 ms, on the bottom and top of the plate, for the input path, the generated path and the G-code replay.

- The client required the G-code to reproduce the generated path within **20 µm**. In the logged example run, the largest deviation was **below 0.1 µm**.
- All fixed project requirements were met in simulation.

The result is a working proof of concept that calculates feasible 5-axis movements, generates bevel-cutting paths and exports G-code.

## Limitations and next steps

- The G-code has not yet been tested on the physical machine.
- Unnecessary movements can be reduced.
- Smaller safety margins could enlarge the usable work area.
- The calculations could be separated from Webots into a standalone module.
- The prototype code needs restructuring and tests.

## Known issues

This is a prototype, and some inputs can give an unwanted result, such as a rounding that turns the wrong way or a contour that is not fully closed.

- Corner rounding is reliable only for the corner direction used in the example shapes.
- The cutting points of a rotated plate are not yet transformed consistently with the plate itself.
- Each shape is assumed to be closed and to contain at least two lines.

## What I learned

This was my first internship, lasting two months in an engineering department when I was 19.

- How mathematics comes back in every part of a machine, and how to derive my own equations.
- How G-code works and how machine movements are described with it.
- How to structure Python code that combines and executes many calculations.
- How to set up a simulation and use it to find mistakes before touching hardware.

## Technologies

`Python` · `Webots` · `SOLIDWORKS` · `Forward Kinematics` · `Inverse Kinematics` · `G-code` · `Path Planning` · `Collision Detection`

## Source code and confidentiality

This repository is a portfolio case study. The source code is not included: it was written as an internship proof of concept and does not represent the code quality and test coverage I would apply to a public software project today. Company-specific and confidential information has been omitted.
