# Main equations

Distances are in mm. θ is the A-axis angle, φ the B-axis (bevel) angle and Z the Z-axis position.

| Constant | Meaning | Value |
|---|---|---|
| h | Vertical distance from the A-axis origin to the B axis | 142.2 |
| L | Offset between the two lower mirrors | 130 |
| H | Beam length below the second mirror at Z = 0 | 220.8 |
| t | Plate thickness | 6 in the example |

## Forward kinematics

Position of the Tool Center Point (TCP) for given axis positions:

$$x = X + L\sin\theta - (H+Z)\cos\theta\sin\varphi$$

$$y = Y - L\cos\theta - (H+Z)\sin\theta\sin\varphi$$

$$z = -h - (H+Z)\cos\varphi$$

## Inverse kinematics

For a target point (Px, Py, Pz), the bevel angle φ comes from the input. Z keeps the focal point on the cutting height:

$$Z = -\frac{P_z + h}{\cos\varphi} - H$$

The head is aligned with the cutting direction (Δx, Δy):

$$\theta = \mathrm{atan2}(\Delta x, -\Delta y)$$

X and Y then follow from the forward kinematics:

$$X = P_x - L\sin\theta + (H+Z)\cos\theta\sin\varphi$$

$$Y = P_y + L\cos\theta + (H+Z)\sin\theta\sin\varphi$$

## Top edge and over-cut

A tilted beam shifts the top of the cut sideways by

$$s = t\tan\varphi$$

With direction vector v = (sin θ, −cos θ), the top line passes through

$$U = P + s\,(-v_y,\ v_x)$$

The two top lines at a corner, U1 + a·v1 and U2 + b·v2, intersect at

$$a = \frac{\Delta x\,v_{2y} - \Delta y\,v_{2x}}{v_{1x}v_{2y} - v_{1y}v_{2x}}, \qquad (\Delta x, \Delta y) = U_2 - U_1$$

The difference between this intersection and the end of the top line gives the extra distance needed to close the corner.

## Corner rounding

The signed turning angle between two cutting directions is

$$\alpha = \mathrm{atan2}(v_{1x}v_{2y} - v_{1y}v_{2x},\ v_{1x}v_{2x} + v_{1y}v_{2y})$$

The A axis covers α in steps of 2.25° (π/80) while the bottom point stays in place.

## Plate offset

For a plate with its lower-left corner at (x0, y0), offset (Δx, Δy) and rotation ψ around that corner, a point (px, py) on the plate maps to

$$P_x = x_0 + \Delta x + p_x\cos\psi - p_y\sin\psi$$

$$P_y = y_0 + \Delta y + p_x\sin\psi + p_y\cos\psi$$
