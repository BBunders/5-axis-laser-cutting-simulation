# Main equations

These equations describe the intended method. The prototype code differs in places; see Known issues in the README.

Lengths are in mm. Angles are in radians unless a degree sign is shown.

## Symbols

| Symbol | Meaning | Value |
|---|---|---|
| X, Y, Z | Positions of the three linear axes | |
| θ | A-axis angle (rotation around the vertical axis) | |
| φ | B-axis angle (bevel angle) | −30° to 30° |
| (Px, Py, Pz) | Tool Center Point (TCP) on the bottom of the plate, in machine coordinates | Pz = −363 |
| h | Vertical distance from the A-axis origin to the B axis | 142.2 |
| L | Offset between the two lower mirrors | 130 |
| H | Beam length below the last mirror at Z = 0 | 220.8 |
| t | Plate thickness | 6 in the example |
| (dx, dy) | End point minus start point of a cutting line | |
| i | Line at a corner: 1 before the corner, 2 after it | 1, 2 |
| θi, φi | A-axis angle and bevel angle of line i | |
| vi | Unit vector in the cutting direction of line i | |
| ni | Unit vector perpendicular to vi, towards the top edge for positive φi | |
| si | Sideways shift of the top edge of line i | |
| C | Corner point on the bottom of the plate | |
| Ui | Point C shifted to the top edge of line i | |
| (wx, wy) | U2 minus U1 | |
| D | Cross product of v1 and v2 | |
| λi | Signed distance from Ui to the intersection of the top lines | |
| ei | Extra cutting length of line i at the corner | |
| α | Signed turning angle from v1 to v2 | |
| δ | Largest rounding step | π/80 (2.25°) |
| N | Number of rounding steps | |
| k | Step counter | 0 to N |
| (x0, y0) | Nominal lower-left corner of the plate | (58, 95) |
| (ox, oy) | Measured plate offset | |
| ψ | Measured plate rotation around its lower-left corner | |
| (a, b) | Point from the input file, in plate coordinates | |

## 1. Plate offset

Each input point (a, b) is first converted to machine coordinates:

$$P_x = x_0 + o_x + a\cos\psi - b\sin\psi$$

$$P_y = y_0 + o_y + a\sin\psi + b\cos\psi$$

## 2. Forward kinematics

$$P_x = X + L\sin\theta - (H+Z)\cos\theta\sin\varphi$$

$$P_y = Y - L\cos\theta - (H+Z)\sin\theta\sin\varphi$$

$$P_z = -h - (H+Z)\cos\varphi$$

## 3. Inverse kinematics

The head is aligned with the cutting direction:

$$\theta = \mathrm{atan2}(d_x,\ -d_y)$$

If all lines of a shape have φ = 0, then θ = 0.

Z keeps the focal point on the bottom of the plate:

$$Z = -\frac{P_z + h}{\cos\varphi} - H$$

X and Y follow from the forward kinematics:

$$X = P_x - L\sin\theta + (H+Z)\cos\theta\sin\varphi$$

$$Y = P_y + L\cos\theta + (H+Z)\sin\theta\sin\varphi$$

If an axis limit is exceeded, the alternative solution (θ ± π, −φ) is tried. This gives the same beam direction with different X and Y positions.

## 4. Top edge

For each line at a corner:

$$v_i = \frac{(d_{x,i},\ d_{y,i})}{\sqrt{d_{x,i}^2 + d_{y,i}^2}}, \qquad n_i = (-v_{i,y},\ v_{i,x})$$

$$s_i = t\tan\varphi_i, \qquad U_i = C + s_i\,n_i$$

Here φi is the bevel angle from the input file.

## 5. Over-cut

The two top lines intersect where U1 + λ1 v1 = U2 + λ2 v2:

$$D = v_{1,x}v_{2,y} - v_{1,y}v_{2,x}, \qquad (w_x, w_y) = U_2 - U_1$$

$$\lambda_1 = \frac{w_x v_{2,y} - w_y v_{2,x}}{D}, \qquad \lambda_2 = \frac{w_x v_{1,y} - w_y v_{1,x}}{D}$$

A line is only ever made longer:

$$e_1 = \max(\lambda_1,\ 0), \qquad e_2 = \max(-\lambda_2,\ 0)$$

Line 1 ends e1 past the corner and line 2 starts e2 before it. If D = 0, the lines are parallel and no extra length is added.

## 6. Corner rounding

Rounding applies when it is enabled and |φ1| = |φ2| ≠ 0.

$$\alpha = \mathrm{atan2}(D,\ v_1 \cdot v_2)$$

$$N = \left\lceil \frac{|\alpha|}{\delta} \right\rceil, \qquad \theta_k = \theta_1 + k\,\frac{\alpha}{N}$$

The TCP stays at C while the A axis moves through the angles θk. If α = 0, no rounding is needed.
