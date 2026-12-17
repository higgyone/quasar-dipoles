# Deriving the Ellis–Baldwin formula

Derivation behind section 4 of [`SPEC.md`](../SPEC.md). Uses the first-order
Doppler factor $\delta \approx 1+\beta\cos\theta$ and aberration
$\cos\theta' \approx \cos\theta + \beta\sin^2\theta$ from
[`lorentz-boost.md`](lorentz-boost.md).

## 1. Aberration changes the density

**Rings.** Slice the sky into rings about the direction of motion. A ring at
angle $\theta$ of width $d\theta$ has solid angle

$$
d\Omega = 2\pi\sin\theta\,d\theta = 2\pi\,|d\mu|, \qquad \mu \equiv \cos\theta .
$$

Equal steps in $\mu$ are equal areas of sky (Archimedes' hat-box theorem).

**Conservation.** Aberration moves a ring from $\mu$ to $\mu'$ but keeps the same
sources in it:

$$
n\,d\Omega = n'\,d\Omega' \;\Rightarrow\; n' = n\,\frac{d\mu}{d\mu'} .
$$

**Squeeze factor.** Inverting the aberration formula (swap the sign of $\beta$):

$$
\mu \approx \mu' - \beta\,(1-\mu'^2)
\quad\Rightarrow\quad
\frac{d\mu}{d\mu'} = 1 + 2\beta\mu' .
$$

So

$$
n'(\theta') = \bar N\,(1 + 2\beta\cos\theta') .
$$

**Intuition.** The angular shift $\Delta\mu = \beta(1-\mu^2)$ is largest side-on
($\mu=0$), but the density depends on its *gradient*,
$d(\Delta\mu)/d\mu = -2\beta\mu$, which vanishes side-on and is largest ahead and
behind. Rings slide forward without changing width at the side; they are
squeezed ahead and stretched behind.

**Totals.** Sources we see in the front hemisphere ($\mu'>0$) had true
$\mu > -\beta$, so the front holds a fraction $(1+\beta)/2$ of all sources.

## 2. A flux limit turns brightening into counting

A survey keeps sources with $S > S_\text{lim}$. Take power-law integral counts

$$
N(>S) \propto S^{-x} .
$$

If every source in a direction is brightened by a factor $1+\varepsilon$, a source
now passes the cut if its original flux exceeded $S_\text{lim}/(1+\varepsilon)$:

$$
N' = N\!\left(>\frac{S_\text{lim}}{1+\varepsilon}\right) = N(>S_\text{lim})\,(1+\varepsilon)^x
\approx N\,(1 + x\,\varepsilon) .
$$

- $x = 0$: no sources near the limit (a complete survey); brightening changes nothing.
- Large $x$: many faint sources wait just below the limit; a small boost adds many.

## 3. How much brighter: $\delta^{1+\alpha}$

**At matching frequencies** (rest-frame $\nu$ observed at $\delta\nu$):

1. energy per photon: $\times\,\delta$
2. photon arrival rate (number density $n' = \delta n$): $\times\,\delta$
3. bandwidth $d\nu \to \delta\,d\nu$, and flux density is per unit frequency: $\div\,\delta$

Net: $S'(\delta\nu) = \delta\,S(\nu)$.

**At a fixed observed frequency** $\nu$ (how a survey band works) the light left
the source at $\nu/\delta$. With $S_\nu \propto \nu^{-\alpha}$:

$$
S(\nu/\delta) = \delta^{\alpha}\,S(\nu) .
$$

Total:

$$
S'(\nu) = \delta^{\,1+\alpha}\,S(\nu) \approx \bigl[1 + (1+\alpha)\beta\cos\theta\bigr]\,S(\nu),
\qquad \varepsilon = (1+\alpha)\,\beta\cos\theta .
$$

**Spectral slope.** $\alpha = -\,d\ln S_\nu / d\ln\nu$, minus the slope of the
spectrum on a log–log plot. $\alpha>0$: brighter at low frequency (red; quasars
in the mid-infrared, $\alpha\approx1$–$1.3$). $\alpha<0$: brighter at high
frequency, and the spectral term then *dims* sources ahead. From two bands:

$$
\alpha = -\,\frac{\log(S_1/S_2)}{\log(\nu_1/\nu_2)} .
$$

## 4. Combine

$$
\frac{dN}{d\Omega} = \bar N\,(1+2\beta\cos\theta)\,\bigl(1 + x(1+\alpha)\beta\cos\theta\bigr)
\approx \bar N\,\Bigl(1 + \bigl[2 + x(1+\alpha)\bigr]\beta\cos\theta\Bigr)
$$

dropping the $O(\beta^2)$ cross term. Hence

$$
D_\text{pred} = \bigl[\,2 + x(1+\alpha)\,\bigr]\,\beta .
$$

With $x = 1.9$, $\alpha = 1.26$, $\beta = 1.23\times10^{-3}$:
$D_\text{pred} \approx 6.29\,\beta \approx 0.0077$.

## 5. Reading the three terms

| Term | Physical cause |
|------|----------------|
| $2\beta$ | Aberration: sources crowd together ahead |
| $x\beta$ | Doppler boost makes each source brighter; $x$ converts brightening into extra counts at the flux limit |
| $x\alpha\beta$ | The Doppler shift moves brighter, lower-frequency light into the fixed observing band; $x$ again converts it to counts |

**Picture for $x\beta$ (tennis-ball machine).** Run toward a machine firing balls:
each ball hits harder (photon energy $\times\delta$) and they arrive more often
(rate $\times\delta$), but flux *density* is per unit frequency and the band has
stretched ($\div\delta$). Net brightening $\delta$. This happens even for a flat
spectrum.

**Picture for $x\alpha\beta$ (sliding spectrum).** Draw the spectrum as a downward
slope, bright at low frequency for $\alpha>0$. The survey looks through a fixed
frequency window. Our motion slides the spectrum to higher frequency, so the
window now sees light that started further down in frequency, where the source
is brighter. A steeper slope (bigger $\alpha$) gives a bigger gain.

In both cases $x$ means the same thing: how many extra sources per fractional
brightening, because brightening lifts faint sources over the survey limit.

## 6. More on the counts slope $x$

**Definition at the limit.**

$$
x = -\left.\frac{d\ln N(>S)}{d\ln S}\right|_{S=S_\text{lim}}
$$

Lower the flux limit by 1% and the count rises by $x$%. Only the local slope at
the cutoff matters, since the boost only moves sources across that threshold;
$N(>S)$ need not be a power law everywhere.

**Euclidean toy model: $x = 3/2$.** Identical sources of luminosity $L$, uniform
number density $n$, static flat space. Flux $S = L/4\pi r^2$, so sources brighter
than $S$ lie within $r(S) = \sqrt{L/4\pi S}$:

$$
N(>S) = \tfrac{4}{3}\pi\,n\,r(S)^3 \;\propto\; S^{-3/2} .
$$

Real populations differ: a spread of luminosities, expansion and curvature (flux
falls faster than $1/r^2$ at high redshift), and evolution (quasars were more
common in the past). WISE quasars give $x \approx 1.9$.

If the toy model held at all fluxes, $N(>S)\to\infty$ as $S\to0$: Olbers' paradox
seen from the counting side. Real counts flatten at faint fluxes because the
Universe has a finite age and expands.

**Complete survey: $x = 0$.** If the survey already sees every source, nothing
waits below the limit, $N(>S)$ is flat at the cutoff, and only aberration
remains: $D = 2\beta$.

**Magnitude form (how we will measure it).** WISE reports magnitudes,
$m = -2.5\log_{10}S + \text{const}$. Then

$$
x = 2.5\,\left.\frac{d\log_{10}N(<m)}{dm}\right|_{m=m_\text{lim}} .
$$

Recipe: count sources with $W1 < m_\text{lim}$ and with
$W1 < m_\text{lim} - \Delta m$ (e.g. $\Delta m = 0.05$) and take the slope.
