# 5-Axis Laser Cutting Simulation

<img src="Lasercutter-overview.png" alt="CAD overview of the 5-axis laser-cutting machine" width="850">

> Portfolio case study — simulation and route planning for a 5-axis CNC laser-cutting machine.

## Overview

During my Mechatronics internship at AV Flexologic, I developed a simulation-based route-planning system for a concept 5-axis CNC laser-cutting machine.

The system converted cutting-path points and cutting angles into feasible machine movements. It then simulated these movements and generated G-code.

The project focused on bevel cutting of flexographic printing plates while keeping the laser head within its mechanical limits and preventing collisions.

## My contribution

- Developed forward kinematics to calculate the Tool Center Point (TCP) from machine-axis positions.
- Developed inverse kinematics to calculate machine-axis positions from TCP positions and cutting angles.
- Created route-planning logic for line and point cutting paths.
- Added over-cut and under-cut compensation for bevel-cutting transitions.
- Added corner rounding by generating intermediate path points.
- Implemented mechanical-limit checks and safe movement sequences.
- Generated G0 and G1 G-code commands.
- Validated the generated path in a Webots simulation.

## Technical context

The simulation was built in **Webots** and controlled with **Python**. A **SOLIDWORKS** model was used as a geometric reference for the machine dimensions, axis directions and motion limits.

The machine model used three translation axes (**X**, **Y** and **Z**) and two rotary axes (**A** and **B**).

## Simulation model

The machine was recreated in Webots to visualise the X, Y, Z, A and B axis movements, test planned trajectories and validate collision-safe motion before generating G-code.

<img src="Webots-simulation-overview.png" alt="Webots simulation model of the 5-axis laser-cutting machine" width="850">

*Webots simulation model of the 5-axis laser-cutting machine. The simplified colour-coded geometry was used to visualise the machine structure, workpiece and axis movements during route planning and validation.*

## 5-axis laser head

The simulated laser head combines three linear machine axes with two rotary axes. The X and Y axes position the gantry over the work area, while the Z axis controls the position along the laser-beam direction.

The A axis rotates the head around the vertical axis to follow the cutting direction. The B axis tilts the laser beam, making bevel cutting at different cutting angles possible. For every requested Tool Center Point (TCP), the controller calculated the required X, Y, Z, A and B positions.

<img src="Laserhead-axis-layout.png" alt="Annotated axis layout of the simulated five-axis laser head" width="850">

*Annotated axis layout of the simulated laser head: X, Y and Z provide linear motion, while A and B control the cutting direction and bevel angle.*

## Safety logic and collision avoidance

A valid end position is not automatically a safe movement. During repositioning, the laser head could intersect with machine components such as the gantry structure, side rails or protective enclosure.

To prevent this, the simulation included restricted areas around the machine. The controller checked the movement envelope of the laser head against these zones and, when required, added intermediate movements before continuing to the target position.

<img src="Red-zones-overview.png" alt="Restricted collision zones in the Webots simulation model" width="850">

*Transparent restricted zones in the Webots model were used to identify potential collisions and plan safer movement sequences.*

## From input file to bevel cut

The planner turns a short list of points and cutting angles into 5-axis movements. Each row of the input file defines the end point of a cut and the bevel angle used to reach it.

<img src="Laser-plot.png" alt="Input file, bevel angle per edge, edge cross-sections and three corner movements" width="850">

*From input file to cut plate: the bevel angle per edge, its effect on a 6 mm plate and the movement of the laser head at three corners.*

The bottom of the cut follows the target contour, while tilting the head shifts the top of the cut by up to 3.46 mm. The corners therefore need their own movement strategies:

- **Corner rounding (A):** at a constant bevel angle, the head rotates through intermediate points around the bottom point. The corner stays sharp on the bottom face and is rounded on the top face.
- **Over-cut (B):** the cut continues past the corner before the head tilts to the next angle.
- **Lead-in before the corner (C):** after tilting, the cut restarts slightly before the corner.

In examples B and C, these extensions fall in the scrap material outside the part.

## Validation and path accuracy

The simulation logged the Tool Center Point (TCP) during execution and compared the intended cutting path with the generated path and the path reproduced from G-code.

This validation workflow made it possible to inspect deviations between the planned geometry, the generated route and the simulated machine motion. It also provided a practical way to identify errors in the kinematic calculations, path corrections or G-code output.

The simulated path remained well within the project requirement of a maximum 20 μm deviation. The remaining differences in the validation plot were primarily numerical precision effects within the simulation.

## Result

The project resulted in a working proof of concept that could calculate feasible 5-axis movements, generate bevel-cutting paths, check movements for collisions in simulation and export a G-code movement sequence.

## Technologies

`Python` · `Webots` · `SOLIDWORKS` · `Forward Kinematics` · `Inverse Kinematics` · `G-code` · `Path Planning` · `Collision Detection`

## Source code

The source code is not included in this repository. It was developed as an internship proof of concept and does not represent the code quality, structure and test coverage I would apply to a public software project today.

This repository is a technical portfolio case study focused on the engineering problem, system design and project result.

## Confidentiality

Only material that may be shared publicly is included. Company-specific, confidential or proprietary information has been omitted.
