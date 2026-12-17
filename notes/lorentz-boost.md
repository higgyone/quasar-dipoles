# Doppler shift and aberration from a Lorentz boost

Derivation behind section 3 of [`SPEC.md`](../SPEC.md). Geometry and sign
conventions are those of section 2.

## Set-up

- Frame $S$: cosmic rest frame. Frame $S'$: us, moving with speed $v = \beta c$ along $+z$.
- $\gamma = 1/\sqrt{1-\beta^2}$. For $\beta \approx 1.23\times10^{-3}$,
  $\gamma - 1 \approx \beta^2/2 \approx 7.6\times10^{-7}$, so $\gamma = 1$ to first order.
- A source lies in direction $\hat n$, at angle $\theta$ from $+z$ (measured in $S$).
- The photon travels toward us along $-\hat n$, so its four-momentum in $S$ is

$$
p^\mu = \frac{E}{c}\,\bigl(1,\; -\hat n\bigr),
\qquad p_z = -\frac{E}{c}\cos\theta .
$$

## The boost

A boost along $z$ mixes energy with the $z$-component of momentum only:

$$
E' = \gamma\,\bigl(E - \beta c\, p_z\bigr),
\qquad
p'_z = \gamma\,\Bigl(p_z - \beta \frac{E}{c}\Bigr),
\qquad
p'_x = p_x,\; p'_y = p_y .
$$

## Doppler factor

Substitute $p_z = -(E/c)\cos\theta$ into the energy equation:

$$
E' = \gamma\,\bigl(E + \beta E\cos\theta\bigr) = \gamma E\,(1+\beta\cos\theta)
$$

$$
\boxed{\;\delta \equiv \frac{E'}{E} = \gamma\,(1+\beta\cos\theta) \approx 1 + \beta\cos\theta\;}
$$

Check: $\theta = 0$ (source dead ahead), $\delta = 1+\beta$, blueshift, since we run
into the photons. $\theta = \pi$ (behind), $\delta = 1-\beta$, redshift, since the
photons chase us.

## Aberration

In $S'$ the photon also has the form $p'^\mu = (E'/c)(1, -\hat n')$, so

$$
p'_z = -\frac{E'}{c}\cos\theta' .
$$

Equate this to the boosted $p'_z$:

$$
-\frac{E'}{c}\cos\theta' = \gamma\Bigl(-\frac{E}{c}\cos\theta - \beta\frac{E}{c}\Bigr)
= -\gamma\frac{E}{c}\,(\cos\theta + \beta)
$$

Divide by $-E'/c = -\gamma (E/c)(1+\beta\cos\theta)$:

$$
\boxed{\;\cos\theta' = \frac{\cos\theta + \beta}{1 + \beta\cos\theta}\;}
$$

This is exact. To first order, using $1/(1+\epsilon) \approx 1-\epsilon$:

$$
\cos\theta' \approx (\cos\theta+\beta)(1-\beta\cos\theta)
\approx \cos\theta + \beta\,(1-\cos^2\theta)
= \cos\theta + \beta\sin^2\theta .
$$

Because $\cos\theta' > \cos\theta$, $\theta' < \theta$: sources appear pushed
toward the direction of motion (like rain appearing to come from ahead when you run).

## Exercise

A source is exactly side-on in the rest frame ($\theta = 90^\circ$). At what
angle $\theta'$ do we see it, for $\beta = 1.23\times10^{-3}$? Give the shift in
arcminutes. (Hint: near $90^\circ$, $\cos(90^\circ-\varepsilon) \approx \varepsilon$.)
