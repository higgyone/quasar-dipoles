# Quasar dipole: specification

A step-by-step specification for measuring the dipole in quasar number counts
(the Ellis–Baldwin test) and comparing it with the dipole expected from our
motion relative to the cosmic microwave background (CMB).

Each section is added only once its physics has been worked through and agreed.
Detailed derivations live in [`notes/`](notes/).

## Roadmap

| # | Phase | Status |
|---|-------|--------|
| 1 | Physics: predicted kinematic dipole from first principles | in progress |
| 2 | Data: quasar catalogue and sample selection | not started |
| 3 | Sky map: equal-area pixelisation and counts | not started |
| 4 | Estimator: fitting a dipole to the counts | not started |
| 5 | Systematics: Galactic plane, dust, scan depth | not started |
| 6 | Significance: simulated skies and error budget | not started |

---

## 1. Goal

If the Universe is statistically isotropic in its rest frame (the frame in which
the CMB looks uniform), then an observer moving through it at speed $v$ should see
the sky density of distant sources follow

$$
\frac{dN}{d\Omega}(\hat n) = \bar N \,\bigl(1 + D\cos\theta\bigr)
$$

| Symbol | Meaning |
|--------|---------|
| $\hat n$ | unit vector to a point on the sky |
| $\hat v$ | unit vector along our direction of motion |
| $\theta$ | angle between them, $\cos\theta = \hat n\cdot\hat v$ |
| $\bar N$ | mean number of sources per steradian |
| $D$ | dipole amplitude (dimensionless, $\ll 1$) |

The project produces two numbers:

1. **$D_\text{pred}$**: the amplitude predicted from our speed $\beta = v/c$
   measured from the CMB dipole ($\beta \approx 1.23\times10^{-3}$).
2. **$D_\text{obs}$**: the amplitude (and direction) measured from the quasar counts.

The test: do they agree in amplitude and direction?

**Why only a dipole.** $\beta \sim 10^{-3}$, so every effect of our motion is
expanded to first order in $\beta$. The first-order term of any effect that
depends only on direction relative to $\hat v$ is proportional to $\cos\theta$.
Second-order (quadrupole) terms are $\sim\beta^2 \sim 10^{-6}$ and are ignored.

## 2. Geometry

![setup](notes/geometry.svg)

- **Two observers at the same event.** $S$ is the cosmic rest frame; $S'$ is
  us, moving with velocity $v$ relative to $S$. Both sit at the same point at
  the same instant and receive the *same photon*. Any difference in what they
  measure is therefore due to velocity alone, not position (no parallax).
  Unprimed quantities are measured in $S$; primed quantities in $S'$ (what we see).
- **Axes.** $z$ is along $\hat v$. The boost then mixes only $t$ and $z$;
  $x$ and $y$ components are unchanged.
- **Symmetry.** The set-up is symmetric under rotation about $z$, so results
  depend only on $\theta$, never on the azimuth $\phi$.
- **Sign convention.** $\hat n$ points *from us to the source* (where we look).
  The photon travels *toward us*, along $-\hat n$. Its four-momentum in $S$ is
  $p^\mu = (E/c)\,(1,\,-\hat n)$, so $p_z = -(E/c)\cos\theta$.

## 3. Kinematics (first order in β)

Derived in [`notes/lorentz-boost.md`](notes/lorentz-boost.md).

**Doppler factor**, the ratio of observed to rest-frame photon energy:

$$
\delta(\theta) \equiv \frac{E'}{E} = \gamma\,(1+\beta\cos\theta) \;\approx\; 1+\beta\cos\theta
$$

Sources ahead ($\theta=0$) are blueshifted, sources behind ($\theta=\pi$)
redshifted, side-on sources unchanged at first order.

**Aberration**, the apparent direction of the source:

$$
\cos\theta' = \frac{\cos\theta+\beta}{1+\beta\cos\theta} \;\approx\; \cos\theta + \beta\sin^2\theta
$$

Since $\cos\theta' > \cos\theta$, every source appears shifted *toward* the
direction of motion. The shift is largest side-on and zero dead ahead or behind.

**Next:** how these two effects change the *number of sources counted* per unit
solid angle in a flux-limited survey.
