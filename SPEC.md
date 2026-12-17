# Quasar dipole: specification

A step-by-step specification for measuring the dipole in quasar number counts
(the Ellis–Baldwin test) and comparing it with the dipole expected from our
motion relative to the cosmic microwave background (CMB).

Each section is added only once its physics has been worked through and agreed.
Detailed derivations live in [`notes/`](notes/).

## Roadmap

| # | Phase | Status |
|---|-------|--------|
| 1 | Physics: predicted kinematic dipole from first principles | done |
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

## 4. From kinematics to counts: the Ellis–Baldwin formula

Derived in [`notes/ellis-baldwin.md`](notes/ellis-baldwin.md).

**Aberration (density).** Sources keep their identity but their rings of sky are
squeezed ahead and stretched behind. With $\mu = \cos\theta$ and
$d\Omega = 2\pi\,d\mu$, conservation of sources gives

$$
n'(\theta') = \bar N\,\frac{d\mu}{d\mu'} = \bar N\,(1 + 2\beta\cos\theta')
$$

The density change depends on the *gradient* of the shift
$\Delta\mu = \beta(1-\mu^2)$, not its size: the shift is largest side-on but the
density there is unchanged.

**Doppler boosting (flux limit).** The survey only keeps sources brighter than
$S_\text{lim}$. With power-law counts

$$
N(>S) \propto S^{-x}
$$

brightening every source by a fraction $\varepsilon$ is equivalent to lowering the
limit, and the counts change by a factor $1 + x\,\varepsilon$.

**How much brighter.** For a power-law spectrum $S_\nu \propto \nu^{-\alpha}$
observed at a fixed frequency,

$$
S' = \delta^{\,1+\alpha}\,S \approx \bigl[1 + (1+\alpha)\,\beta\cos\theta\bigr]\,S
$$

The "1" comes from photon energy ($\times\delta$), arrival rate ($\times\delta$)
and bandwidth ($\div\delta$); the "$\alpha$" from sampling the rest-frame spectrum
at $\nu/\delta$.

**Result.** Multiplying and keeping first order in $\beta$:

$$
\boxed{\;D_\text{pred} = \bigl[\,2 + x\,(1+\alpha)\,\bigr]\,\beta\;}
$$

| Term | Expression | Value for $x=1.9,\ \alpha=1.26$ |
|------|-----------|------|
| Aberration | $2\beta$ | 0.0025 |
| Doppler boost | $x\beta$ | 0.0023 |
| Spectral shift | $x\alpha\beta$ | 0.0029 |
| **Total** | | **≈ 0.0077** |

Direction: the same as the CMB dipole. $x$ and $\alpha$ depend on the sample, so
they will be **measured from our own catalogue** (phase 2), not assumed. For
comparison, radio surveys ($x\approx1$, $\alpha\approx0.75$) predict $D\approx0.0046$.
