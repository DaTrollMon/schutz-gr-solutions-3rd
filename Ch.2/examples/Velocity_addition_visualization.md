# Example — velocity addition as a slide along the hyperbola

**Interactive visualization:** [`Velocity_addition_visualization.html`](Velocity_addition_visualization.html)
([open it live in the browser](https://htmlpreview.github.io/?https://github.com/DaTrollMon/schutz-gr-solutions-3rd/blob/main/Ch.2/examples/Velocity_addition_visualization.html), or download the file and open it locally). The worked examples are in [`Velocity_addition.ipynb`](Velocity_addition.ipynb), and the algebraic derivation is in [Problem 2.16](../Problem_2.16.ipynb).

A particle moves at $W$ along $x$ in $\mathcal O$. In $\bar{\mathcal O}$, which moves at $v$ along $x$ relative to $\mathcal O$, its speed is
$$
\bar W = \frac{U^{\bar1}}{U^{\bar0}} = \frac{W - v}{1 - Wv} .
$$

## What the page shows

| View | What's in it |
|---|---|
| **Four-velocity** (left) | The components of $\vec U$ in $\mathcal O$ (dim green) and in $\bar{\mathcal O}$ (bright green), drawn on the same axes. Both tips lie on the hyperbola $\vec U\cdot\vec U = -1$, and the violet stretch between them is the boost. The amber arrow at height 1 is $\bar W$. |
| **New speed against the boost** (right) | $\bar W$ as $v$ varies, for the chosen $W$ (teal), with the Galilean answer $W - v$ dotted. |
| **Numbers** | Both sets of components, $\vec U\cdot\vec U$, $\bar W$ beside $W - v$, and the rapidities. |

**Controls:** sliders for $W$ and $v$ (each up to 0.8), a button that sweeps the boost back and forth, one that jumps to the particle's rest frame, and three presets.

## What to look for

- **The tip never leaves the hyperbola.** A boost preserves $\vec U\cdot\vec U$, so all it can do is slide the tip along the curve.
- **Equal boosts are equal slides.** Write $W = \tanh\alpha$ and $v = \tanh\beta$. Then $\vec U \to (\cosh\alpha, \sinh\alpha)$ becomes $(\cosh(\alpha-\beta), \sinh(\alpha-\beta))$. The violet stretch has invariant length $|\beta|$ wherever it sits, although it looks longer on the page near the light lines.
- **Why speeds don't simply add.** The speed is the slope $U^{\bar1}/U^{\bar0} = \tanh(\alpha - \beta)$. Rapidities subtract; their hyperbolic tangents don't.
- **Why you never reach light speed.** The hyperbola approaches the light line without touching it, so no finite number of slides gets there.
- **The rest frame** ($v = W$) puts the tip at the bottom of the curve, $\vec U \to (1, 0)$.
- **Slow speeds.** Near the bottom the hyperbola is nearly flat, and the Einstein and Galilean answers almost agree.

**Sign convention.** A positive $v$ means $\bar{\mathcal O}$ chases the particle, so it subtracts. To combine two speeds in the same direction, as in Schutz's Eq. (1.13), use a negative $v$.
