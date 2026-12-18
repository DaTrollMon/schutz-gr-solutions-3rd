# Example — three-velocity and four-velocity

**Interactive visualization:** [`Three_and_four_velocity_visualization.html`](Three_and_four_velocity_visualization.html)
([open it live in the browser](https://htmlpreview.github.io/?https://github.com/DaTrollMon/schutz-gr-solutions-3rd/blob/main/Ch.2/examples/Three_and_four_velocity_visualization.html), or download the file and open it locally). The derivation and the worked examples are in [`Three_and_four_velocity.ipynb`](Three_and_four_velocity.ipynb).

$$
\vec U \to \gamma\,(1, \mathbf v),\qquad v^i = \frac{U^i}{U^0},\qquad \gamma = \frac{1}{\sqrt{1 - |\mathbf v|^2}} .
$$

## What the page shows

Pick one of the five examples with the buttons.

| View | What's in it |
|---|---|
| **Spacetime** (left) | The world line (teal), $\vec U$ lying along it (green), the light line (gold), and the $\tau = 1$ hyperbola (violet). The horizontal axis is distance along the particle's own direction of motion. |
| **Space** (right) | $\mathbf v$ (amber) and the spatial part of $\vec U$ (green), with the speed of light as a gold arc. |
| **Numbers** | $\mathbf v$, its magnitude, $\gamma$, $U^\alpha$, and the check $\vec U\cdot\vec U = -1$. |

## Reading the left panel

- **$\vec U$** ends on the hyperbola, where the particle's own clock reads $\tau = 1$. The dotted legs are its components: height $U^0 = \gamma$, width $\gamma|\mathbf v|$.
- **$\mathbf v$** is drawn at $t = 1$ and spans from the $t$ axis to the world line. That is the distance covered in one unit of coordinate time.
- **$U^\alpha \to v^i$:** dividing by $U^0$ shrinks $\vec U$ until its height is 1, and its tip then sits at the tip of the $\mathbf v$ arrow.
- **$v^i \to U^\alpha$:** multiplying $(1, \mathbf v)$ by $\gamma$ stretches it back out to the hyperbola.

## Reading the right panel

The two arrows are parallel, and the green one is $\gamma$ times longer. $\mathbf v$ always stays inside the light-speed arc; the spatial part of $\vec U$ need not.

## Worth comparing

- **Examples 5, 1, 3.** As the speed rises, the world line tilts toward the light line and $\vec U$ looks longer. Its magnitude is still $\vec U\cdot\vec U = -1$, because every tip is on the same hyperbola.
- **Examples 3 and 4.** The speeds are nearly equal (0.943 and 0.949), so the left panels almost match even though the directions differ: $\gamma$ depends only on the total speed.
