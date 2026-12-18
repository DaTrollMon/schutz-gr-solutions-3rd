# Time dilation measured — the 1971 Hafele–Keating experiment

In October 1971, J. C. Hafele and R. E. Keating flew four cesium clocks around the world on commercial airliners, once eastward and once westward, and compared them with the reference clocks at the U.S. Naval Observatory. It is a direct test of the idea in the [mutual time dilation page](Mutual_time_dilation_visualization.html): clocks that separate and reunite can disagree, and everyone agrees on by how much.

## The paper

**J. C. Hafele, "Performance and Results of Portable Clocks in Aircraft"** — [PDF](Performance-and-Results-of-Portable-Clocks-in-Aircraft-1971.pdf) (28 pages). Also archived by the Defense Technical Information Center as [ADA489971](https://apps.dtic.mil/sti/tr/pdf/ADA489971.pdf). Presented at the 3rd Precise Time and Time Interval (PTTI) meeting, 16–18 November 1971.

| Pages | What's there |
|---|---|
| 261–266 | The experiment, the reference time scale, and how cesium clocks behave in the laboratory |
| 266–273 | **The relativity theory, and predictions from the flight data** |
| 272–282 | Conditions on board, the measurement method, and the measured time differences |
| 283–288 | Conclusions and audience discussion |

## Results

Flying clock minus ground clock, in nanoseconds:

| Trip | Predicted | This paper (1971, preliminary) | Final result (1972) |
|---|---|---|---|
| Eastward | −40 ± 23 | −54 (std. dev. 46) | −59 ± 10 |
| Westward | +275 ± 21 | +160 (std. dev. 78) | +273 ± 7 |

**The 1971 numbers are preliminary.** The paper was presented weeks after the flights, when, according to a comment in the discussion, only about 10% of the measurements had been processed. The westward value moved a lot in the final analysis. The predicted and final values are from the 1972 papers, as summarized by [HyperPhysics](https://hyperphysics.gsu.edu/hbase/Relativ/airtim.html).

## The theory in brief

For level flight along the equator at height $h$ and ground speed $v$ (positive eastward), to lowest order in $1/c^2$,
$$
\frac{\Delta\tau}{\tau} \approx \frac{gh}{c^2} - \frac{2R\Omega v + v^2}{2c^2},
$$
where $R$ and $\Omega$ are the Earth's radius and rotation rate, and $g$ is the surface gravity. This is the paper's Equation 1 (p. 268). Equation 2 (p. 271) integrates it along the real flight path, with factors for latitude and heading.

**The speed term is $d\tau = dt/\gamma$.** Use a frame that doesn't rotate with the Earth. The ground clock moves at $R\Omega \approx 465$ m/s and the airborne clock at $R\Omega + v$. For small speeds $1/\gamma \approx 1 - u^2/2c^2$, so the fractional difference in their rates is
$$
-\frac{(R\Omega + v)^2 - (R\Omega)^2}{2c^2} = -\frac{2R\Omega v + v^2}{2c^2}.
$$

**The height term is gravitational.** Higher clocks run faster, by $gh/c^2$. This is general relativity and is the same for both directions.

**Why direction matters.** The ground clock is already moving east with the Earth. Flying east adds to that speed, so the airborne clock loses time to motion. Flying west subtracts from it. As long as $|v| < 2R\Omega$, the westbound clock is the *slower-moving* one in the non-rotating frame, so it gains time.

## The final papers

- J. C. Hafele and R. E. Keating, "Around-the-World Atomic Clocks: Predicted Relativistic Time Gains", *Science* **177**, 166–168 (1972). [doi:10.1126/science.177.4044.166](https://doi.org/10.1126/science.177.4044.166)
- J. C. Hafele and R. E. Keating, "Around-the-World Atomic Clocks: Observed Relativistic Time Gains", *Science* **177**, 168–170 (1972).
