# Problem 2.18(b) — a timelike vector is never orthogonal to a null vector

**Interactive visualization:** [`Problem_2.18b_visualization.html`](Problem_2.18b_visualization.html)
([open it live in the browser](https://htmlpreview.github.io/?https://github.com/DaTrollMon/schutz-gr-solutions-3rd/blob/main/Ch.2/Problem_2.18b_visualization.html), or download the file and open it locally). The full worked solution is in [`Problem_2.18.ipynb`](Problem_2.18.ipynb).

## What the picture shows

A rotatable light cone in $(t, x, y)$, with one space dimension suppressed. Drag to rotate.

| Element | Colour | Meaning |
|---|---|---|
| Light cone | teal (future), amber (past) | all null vectors from the origin |
| $\vec T$ | green | a timelike vector, $\vec T = (1, v_x, v_y)$ with $\lvert\vec v\rvert < 1$ |
| Plane $\vec T\cdot\vec X = 0$ | violet | every vector orthogonal to $\vec T$ |
| $\vec N$ | gold | a null vector $(1, \cos\varphi, \sin\varphi)$ that sweeps round the cone |
| "gap" tick | rose | how far the plane stays below the cone, $(1 - \lvert\vec v\rvert)R$ at radius $R$ |

On the right, the readout gives $\vec T\cdot\vec N$ with each term of the sum written out, and the chart plots $\vec T\cdot\vec N$ against $\varphi$ for every null direction.

**Controls**
- **Speed $\lvert\vec v\rvert$** and **direction** of $\vec T$; **null angle $\varphi$** of $\vec N$.
- **Sweep $\vec N$ round the cone** animates $\varphi$.
- **Boost to $\vec T$'s rest frame** sends $\lvert\vec v\rvert \to 0$: the plane flattens to $t = 0$.
- **Push $\lvert\vec v\rvert$ toward 1** shows the limiting case where the gap closes.

Any timelike vector can be rescaled to $T^0 = 1$, since length doesn't affect orthogonality. That is why $\vec T = (1, \vec v)$ is fully general.

## Three ways to see it

Below, bold letters are spatial parts: $\vec T = (T^0, \mathbf T)$.

### 1. Geometry: the orthogonal plane stays outside the cone

With $\vec T = (1, \mathbf v)$, a vector $\vec X = (X^0, \mathbf X)$ is orthogonal to $\vec T$ when
$$
-X^0 + \mathbf v\cdot\mathbf X = 0 \quad\Longrightarrow\quad X^0 = \mathbf v\cdot\mathbf X .
$$
On that plane $\lvert X^0\rvert \le \lvert\mathbf v\rvert\,\lvert\mathbf X\rvert < \lvert\mathbf X\rvert$ for every $\vec X \neq 0$. So every vector orthogonal to $\vec T$ is spacelike; the plane is $\vec T$'s surface of simultaneity. A null vector needs $\lvert X^0\rvert = \lvert\mathbf X\rvert$, which the plane never allows. The plane meets the cone only at the origin, and at radius $R$ it stays a height $(1 - \lvert\mathbf v\rvert)R$ below the cone's rim (the rose tick).

### 2. Algebra: a strict Cauchy–Schwarz inequality

Let $\vec T = (T^0, \mathbf T)$ be timelike, so $\lvert\mathbf T\rvert < \lvert T^0\rvert$. Let $\vec N = (N^0, \mathbf N)$ be null and nonzero, so $\lvert N^0\rvert = \lvert\mathbf N\rvert > 0$. Then
$$
\lvert\mathbf T\cdot\mathbf N\rvert \le \lvert\mathbf T\rvert\,\lvert\mathbf N\rvert < \lvert T^0\rvert\,\lvert N^0\rvert .
$$
In $\vec T\cdot\vec N = -T^0N^0 + \mathbf T\cdot\mathbf N$ the spatial term is too small to cancel the time term, so $\vec T\cdot\vec N \neq 0$. The sign says whether $\vec N$ points the same way in time as $\vec T$ (negative) or the opposite way (positive).

The chart is this inequality made visible. With $\vec T = (1, \mathbf v)$ and $\vec N = (1, \cos\varphi, \sin\varphi)$,
$$
\vec T\cdot\vec N = -1 + \lvert\mathbf v\rvert\cos(\varphi - \theta),
$$
where $\theta$ is the direction of $\mathbf v$. Its maximum over all $\varphi$ is $-(1 - \lvert\mathbf v\rvert) < 0$.

### 3. Rest frame: one line

By Exercise 2.17(b) there is a frame in which $\vec T \to (T^0, 0, 0, 0)$ (the **Boost to $\vec T$'s rest frame** button). There
$$
\vec T\cdot\vec N = -T^0N^0 .
$$
$T^0 \neq 0$. And $N^0 \neq 0$, because a null vector with $N^0 = 0$ would have $\lvert\mathbf N\rvert = 0$ and be the zero vector. The scalar product is frame-invariant (Eq. 2.26 and what follows it), so $\vec T\cdot\vec N \neq 0$ in every frame. $\blacksquare$

## The edge case

Push $\lvert\mathbf v\rvert$ toward 1 and the gap closes: the plane tilts up to 45° and becomes tangent to the cone along one generator. In the limit $\vec T$ is itself null and is orthogonal to itself. That is why the result needs $\vec T$ to be *strictly* timelike.

For contrast:
- A spacelike vector *can* be orthogonal to a null vector, e.g. $(0, 0, 1, 0)\cdot(1, 1, 0, 0) = 0$.
- Two null vectors are orthogonal only when they are parallel.
