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

## Result

The project resulted in a working proof of concept that could calculate feasible 5-axis movements, generate bevel-cutting paths, check movements for collisions in simulation and export a G-code movement sequence.

## Technologies

`Python` · `Webots` · `SOLIDWORKS` · `Forward Kinematics` · `Inverse Kinematics` · `G-code` · `Path Planning` · `Collision Detection`

## Source code

The source code is not included in this repository. It was developed as an internship proof of concept and does not represent the code quality, structure and test coverage I would apply to a public software project today.

This repository is a technical portfolio case study focused on the engineering problem, system design and project result.

## Confidentiality

Only material that may be shared publicly is included. Company-specific, confidential or proprietary information has been omitted.
