# Virtual Lab: Chaos

_Version 1.0_

An interactive browser lab demonstrating chaos (sensitive dependence on initial conditions) in two
deterministic systems: a double pendulum and the Lorenz system. Two trajectories, A and B, start a tiny
distance $\delta_0$ apart. Students watch them separate and measure how fast that separation grows.


## Running it

Open `index.html` in any modern browser (Chrome, Edge, Firefox, Safari): double-click it, or host it on any
static web server / VLE. It is a single self-contained file with no dependencies and no network access.
Append `#lorenz` to the URL (`index.html#lorenz`) to open straight onto the Lorenz system.

## Models

### Double pendulum

Point masses $m_1, m_2$ on light rigid rods $L_1, L_2$, with angles $\theta_1, \theta_2$ measured from the
downward vertical and $\omega_i = \dot\theta_i$. There is no damping, so the total energy is conserved.

```math
\ddot\theta_1 = \frac{-g(2m_1+m_2)\sin\theta_1 - m_2 g\sin(\theta_1-2\theta_2)
  - 2\sin(\theta_1-\theta_2)\,m_2\left(\omega_2^2L_2 + \omega_1^2L_1\cos(\theta_1-\theta_2)\right)}
  {L_1\left(2m_1+m_2-m_2\cos(2\theta_1-2\theta_2)\right)}
```

```math
\ddot\theta_2 = \frac{2\sin(\theta_1-\theta_2)\left(\omega_1^2L_1(m_1+m_2) + g(m_1+m_2)\cos\theta_1
  + \omega_2^2L_2m_2\cos(\theta_1-\theta_2)\right)}
  {L_2\left(2m_1+m_2-m_2\cos(2\theta_1-2\theta_2)\right)}
```

| Parameter | Default |
|---|---|
| $m_1, m_2$ | 1 kg, 1 kg |
| $L_1, L_2$ | 1 m, 1 m |
| $g$ | 9.81 m/s² |

The state is $(\theta_1, \theta_2, \omega_1, \omega_2)$. The separation between trajectories is the Euclidean
distance in this state space, with angle differences wrapped to $(-\pi, \pi]$:
$|\delta| = \sqrt{\Delta\theta_1^2 + \Delta\theta_2^2 + \Delta\omega_1^2 + \Delta\omega_2^2}$.

### Lorenz system

$$
\dot x = \sigma(y - x), \qquad \dot y = x(\rho - z) - y, \qquad \dot z = xy - \beta z
$$

with the classic parameters $\sigma = 10$, $\rho = 28$, $\beta = 8/3$ (Lorenz, 1963). Time is dimensionless.
For $\rho > 1$ there are three equilibria: the origin and
$C^\pm = \left(\pm\sqrt{\beta(\rho-1)},\ \pm\sqrt{\beta(\rho-1)},\ \rho-1\right)$, all marked in the 3-D view.
The separation is $|\delta| = \sqrt{\Delta x^2 + \Delta y^2 + \Delta z^2}$.

Details of the numerics can be found at the bottom of this README.

## Controls

- **System tabs**: switch between the double pendulum and the Lorenz system. Each system keeps its own
  settings.
- **Preset**: chaotic and non-chaotic starting points for each system (see the spoilers below).
- **Initial conditions of trajectory A**: sliders or number boxes. For the pendulum you can also **drag a bob
  of A** in the animation to set $\theta_1(0)$ and $\theta_2(0)$ (this sets $\omega_1(0) = \omega_2(0) = 0$).
  Any change restarts both trajectories from $t = 0$.
- **Controls / System parameters tabs**: the main controls tab holds the preset and initial conditions
  (left), and the perturbation and simulation controls (right). The system parameters ($m_1, m_2, L_1, L_2$,
  or $\sigma, \rho, \beta$) are on their own tab, which also has a button to restore the defaults.
- **Trajectory B = A + δ₀**: choose which state variable is perturbed and by how much ($10^{-12}$ to 1; the
  number box accepts any value, e.g. `3e-8`).
- **Trajectories**: 2 (A and B) or an ensemble of 10 or 50. In ensemble mode the perturbations are spread
  evenly from 0 to $\delta_0$, coloured from violet to red. The separation plot always uses the copy
  perturbed by exactly $\delta_0$.
- **Simulation speed**: 0.05× to 20× (real time for the pendulum, time units per second for Lorenz).
  **Pause** (space) and **Restart** (R).
- **Readouts**: time, current separation $|\delta|$, growth factor $|\delta|/\delta_0$, divergence time
  $t^*$ (the first time $|\delta| \ge \Delta = 1$) and, for the pendulum, the energy drift.
- **Animation panel**: trails on/off and trail length.
  - For the double pendulum, the **Pendulum / Phase space** tabs switch between the animation and a phase
    portrait of A and B. The phase-space axes can be θ₂–ω₂, θ₁–ω₁ or θ₁–θ₂ (the configuration space).
    Angles are wrapped to ±180°. A long trail (30 s) shows how a chaotic orbit fills the plane, while a
    regular orbit traces a closed band.
  - In the Lorenz 3-D view, drag to rotate, use the scroll wheel to zoom, and double-click or press
    **Reset view** to restore the view. Auto-rotate is optional.
- **Time history**: choose the variable shown and the window length. Pendulum angles are wrapped to
  ±180°. A dashed line marks $t^*$.
- **Separation plot** ($\log_{10}|\delta|$ against $t$):
  - Each restart keeps the previous run (up to 8 per system), so you can compare different $\delta_0$ or
    parameters on the same axes. ● marks $t^*$ on each curve.
  - **Drag across the plot** to fit a straight line to $\ln|\delta|$ over that time range; the slope is an
    estimate of $\lambda$. Click to clear the fit.
  - **Theory: δ₀e^{λ₁t}** overlays the growth predicted by the Benettin estimate of $\lambda_1$. It is off by
    default so students can discover the behaviour first.
  - **Clear runs** removes the stored curves, and **Export CSV** downloads every curve
    (`system, run, label, delta0, t, separation`).

## Suggested exercise

1. Start the double pendulum with the default preset. Watch A (blue) and B (red). Roughly when can you see
   them separate? Note the divergence time $t^*$.
2. Reduce $\delta_0$ from $10^{-6}$ to $10^{-9}$, then to $10^{-12}$, and restart each time. How much longer
   do the trajectories stay together each time you improve the "measurement accuracy" by a factor of 1000?
3. Drag across the straight part of a separation curve to estimate $\lambda$. Then turn on the theory
   overlay. Why is the curve not a perfectly straight line?
4. Choose **Regular: small swings**. How does the separation curve differ? Is the double pendulum chaotic
   for every initial condition? Compare its phase portrait (30 s trail) with that of a chaotic preset.
5. Switch to the Lorenz system and repeat steps 1–3. In the 3-D view, where on the attractor do A and B
   part company?
6. Try the other Lorenz presets (ρ = 14, 22 and 160). With ρ = 22, watch which fixed point A and B each end up on. Then move ρ slowly from 20 to 30. Roughly where does
   sustained chaos begin?
7. Select 50 trajectories. Watch the initially tiny cloud stretch along the attractor (or around the
   pendulum's motion) and then fold back on itself.

Think about:
- The equations contain no randomness. In what sense is the motion "unpredictable"?
- Why does $|\delta|$ stop growing once it reaches order 1 to 10?
- Integration error is about $10^{-7}$ J in energy. Is that small enough to make long-term predictions of a
  chaotic system trustworthy? What would happen if you halved the time step?
- Lorenz's equations come from a model of atmospheric convection. What does $t^* \propto \ln(1/\delta_0)$
  imply for weather forecasting?
- A strongly forced Duffing oscillator (as in the Jump Phenomenon lab) can also be chaotic. How would you
  recognise chaos in a measured vibration response?

## Spoilers: system behaviour

All divergence times are for the threshold $\Delta = 1$.

**Double pendulum** ($m_1 = m_2 = 1$ kg, $L_1 = L_2 = 1$ m, released from rest, perturbation in $\theta_2$):

| Preset | $\lambda_1$ (Benettin) | $t^*$ for $\delta_0 = 10^{-3}$ / $10^{-6}$ / $10^{-9}$ / $10^{-12}$ | Behaviour |
|---|---|---|---|
| θ₁ = θ₂ = 150° | ≈ 1.4 s⁻¹ | 3.3 / 9.0 / 15.2 / 17.8 s | strongly chaotic |
| θ₁ = θ₂ = 90° | ≈ 0.9 s⁻¹ | – | chaotic |
| θ₁ = 120°, θ₂ = −10° | ≈ 1.0 s⁻¹ | – | chaotic |
| θ₁ = θ₂ = 10° | ≈ 0 | never | regular (quasi-periodic): $\lvert\delta\rvert$ stays within a few times $\delta_0$ (checked to 120 s) |

**Lorenz system** ($\sigma = 10$, $\beta = 8/3$, perturbation in $x$):

| Preset | Start | $\lambda_1$ | Behaviour |
|---|---|---|---|
| ρ = 28 | (−1.6, −2.7, 17.2), on the attractor | ≈ 0.9 (literature: 0.906) | chaotic; $t^*$ = 5.6 / 14.5 / 20.1 / 29.6 for $\delta_0 = 10^{-3}$ / $10^{-6}$ / $10^{-9}$ / $10^{-12}$ |
| ρ = 22 | (0, −10, 10) | < 0 in the long run | transient chaos: about 10 chaotic wing switches, A and B diverge at $t^* \approx 16$, then A settles on $C^+$ ($t \approx 43$) and B on $C^-$ ($t \approx 50$). Even the *final state* is unpredictable, and $\lvert\delta\rvert$ levels off at the distance between the fixed points, $\lvert C^+ - C^-\rvert \approx 21$. |
| ρ = 14 | (−1.6, −2.7, 17.2) | ≈ −0.40 | stable fixed points $C^\pm$: the separation decays exponentially |
| ρ = 160 | (−1.6, −2.7, 17.2) | ≈ 0 | periodic orbit: $\lvert\delta\rvert$ rises to about 30 $\delta_0$ in the first time unit, then stays bounded |


## Numerics

Both systems are integrated with fixed-step RK4: $\Delta t = 1$ ms for the pendulum and $\Delta t = 0.002$ for
Lorenz. Every trajectory uses exactly the same step sequence. For the pendulum, the energy of trajectory A
drifts by only about $10^{-7}$ J in a minute, and this is shown live. The divergence students see therefore
comes from the dynamics, not from integration error.

The **largest Lyapunov exponent** $\lambda_1$ for the current settings is estimated in the background by the
Benettin method. A second trajectory is kept $10^{-8}$ away from the first, its separation is renormalised
every 10 steps, and the average logarithmic stretching rate is recorded (150 s for the pendulum, 200 time
units for Lorenz).

## Contact

Dr Aidan Hughes\
Dynamics Research Group\
School of Mechanical, Aerospace, and Civil Engineering\
University of Sheffield

Email: [aidan.j.hughes@sheffield.ac.uk](mailto:aidan.j.hughes@sheffield.ac.uk)

## Licence

Copyright © 2026 Aidan Hughes. Released under the [MIT License](LICENSE): you are free to use, copy, modify and
share this tool, provided the copyright and licence notice is kept with it.

## AI Usage

This virtual lab was produced with assistance from Claude.
