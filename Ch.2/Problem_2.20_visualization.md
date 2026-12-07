# Problem 2.20 — circling while drifting

**Interactive visualization:** [`Problem_2.20_visualization.html`](Problem_2.20_visualization.html)
([open it live in the browser](https://htmlpreview.github.io/?https://github.com/DaTrollMon/schutz-gr-solutions-3rd/blob/main/Ch.2/Problem_2.20_visualization.html), or download the file and open it locally). The full worked solution is in [`Problem_2.20.ipynb`](Problem_2.20.ipynb).

The world line is
$$
x(t) = at + b\sin\omega t,\qquad y(t) = b\cos\omega t,\qquad z = 0 .
$$
The particle moves on a circle of radius $b$ while the circle's centre drifts along $x$ at speed $a$, like a mark on a rolling wheel.

## What the page shows

| View | What's in it |
|---|---|
| **Path in space** (left) | The $x$–$y$ path with a fading trail, the drifting centre (violet) and its circle, the velocity $\mathbf v$ (green), the acceleration $d\mathbf v/dt$ (amber), and a dashed ring for the speed of light. In the lab frame the camera follows the centre, so the grid scrolls past. |
| **World line in $(t, x, y)$** (right) | The world line around the current event (past bright, future faint), the light cone at that event, and the four-velocity $\vec U$ as its tangent. Drag to rotate. |
| **Components** | $U^\alpha$ and $a^\alpha$ in the current frame, live, with the checks $\vec U\cdot\vec U = -1$ and $\vec U\cdot\vec a = 0$. |
| **Speed chart** | Speed over one turn against the phase $\omega t$, with the speed of light marked. |

Stretches of the path where the particle would move faster than light are drawn in rose, in both views and in the chart.

**Controls**
- **Sliders** for $a$, $b$, $\omega$, and the phase $\omega t$. Moving the phase slider pauses the animation. The $\omega$ slider is capped so that $b\omega < 1$, as the problem requires.
- **Presets:** *Loops* ($a < b\omega$), *Cycloid* ($a = b\omega$), *Wavy* ($a > b\omega$), and *Break it* ($a + b\omega > 1$ while $b\omega < 1$).
- **Frame:** the lab frame $\mathcal O$, or the frame drifting with the centre.

## The motion

In $\mathcal O$,
$$
v_x = a + b\omega\cos\omega t,\qquad v_y = -b\omega\sin\omega t,\qquad v^2 = a^2 + 2ab\omega\cos\omega t + b^2\omega^2 .
$$
The path is a trochoid:
- with $a < b\omega$ it loops;
- at $a = b\omega$ it is a cycloid, momentarily at rest at each cusp;
- with $a > b\omega$ it only wiggles.

**Causality.** The speed ranges from $\lvert a - b\omega\rvert$ to $a + b\omega$, so the world line is timelike everywhere only if
$$
\lvert a\rvert + \lvert b\omega\rvert < 1,
$$
which is stronger than the stated $\lvert b\omega\rvert < 1$. The *Break it* preset keeps $b\omega = 0.6 < 1$ but sets $a + b\omega = 1.15$. Near the top of each turn the speed passes 1: there is no four-velocity there, and the world line leaves its light cone.

## Four-velocity and four-acceleration

With $\gamma = (1 - v^2)^{-1/2}$ and $\dot{\mathbf v} = d\mathbf v/dt$:
$$
\vec U \to \gamma\,(1,\ v_x,\ v_y,\ 0),
$$
$$
a^0 = \gamma^4\,(\mathbf v\cdot\dot{\mathbf v}),\qquad
\mathbf a = \gamma^2\dot{\mathbf v} + \gamma^4(\mathbf v\cdot\dot{\mathbf v})\,\mathbf v,\qquad
\mathbf v\cdot\dot{\mathbf v} = -ab\omega^2\sin\omega t .
$$
The time component $a^0$ comes entirely from the drift. With $a = 0$ the speed is constant, $a^0 = 0$, and the four-acceleration is $\gamma^2 b\omega^2$ pointing at the centre. The page evaluates these at every frame and shows that $\vec U\cdot\vec U = -1$ and $\vec U\cdot\vec a = 0$ hold throughout.

## The drifting frame: an ellipse, not a circle

Boost to the frame moving with the centre, speed $a$ along $x$, with $\gamma_a = (1 - a^2)^{-1/2}$:
$$
\bar x = \gamma_a(x - at) = \gamma_a\,b\sin\omega t,\qquad \bar y = b\cos\omega t,\qquad \bar t = \gamma_a(t - ax) = \frac{t}{\gamma_a} - \gamma_a\,ab\sin\omega t .
$$
- **Shape.** The orbit is an ellipse with semi-axes $\gamma_a b$ along $\bar x$ and $b$ along $\bar y$. The circle seen in $\mathcal O$ is this ellipse, length-contracted along the direction of motion.
- **Timing.** $\bar t$ is not proportional to $t$, so the ellipse is traced unevenly. The particle moves fastest where it moves against the old drift.

The motion is an exact circle only as described in $\mathcal O$'s coordinates, which is the caveat in the 2.20 notebook. At the default $a = 0.3$ the stretch is under 5%, so it barely shows; raise $a$ to see it clearly.
