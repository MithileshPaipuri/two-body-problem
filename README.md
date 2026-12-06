## Two-Body Problem: Euler, Leapfrog and RK4 Compared with the Analytical Keplerian Solution

## Two-body animation

![Two-body animation](animations/two_body_simulation.gif)

## Aim

I solved a classical Newtonian two-body gravitational problem numerically in Python with three different methods (Euler, leapfrog and fourth-order Runge-Kutta) and compared each one with the exact analytical Kepler orbit. I checked how well each method conserves energy and angular momentum, how the errors change with the time step, and how they behave over long simulations up to 1000 orbits. The project is implemented using Python, NumPy, and Matplotlib in Jupyter Notebook.

## About the Author

I am an Aerospace Engineering graduate with an academic interest in classical mechanics, computational physics, and astrophysics. This project is part of my preparation for postgraduate studies in astrophysics and my exploration of computational methods used in gravitational dynamics.

## Physics and setup

Two bodies with masses m₁ and m₂ attract each other with gravity. Instead of following both bodies, I follow their relative position r (the vector from body 1 to body 2). This reduces the problem to one body moving in the field of a fixed centre, with
```
μ = G (m₁ + m₂)
```
and the equation of motion
```
d²r/dt² = −μ r / |r|³
```
The masses enter only through μ. If you want the position of each body in the centre-of-mass frame, they are 
```
r₁ = −m₂/(m₁+m₂) · r and r₂ = m₁/(m₁+m₂) · r.
```
Units. Everything is dimensionless, with G = 1 and m₁ = m₂ = 1, so μ = 2.

Orbit. Semi-major axis a = 1 and eccentricity e = 0.5. The orbital period is T = 2π √(a³/μ) ≈ 4.443.

Initial conditions. The orbit starts at periapsis (closest point):

Position:
```r₀ = a (1 − e) = 0.5, on the x-axis```

Speed: 
```v₀ = √(μ (1 + e) / (a (1 − e))), along the y-axis. ```

This comes from the vis-viva equation``` v² = μ (2/r − 1/a).```

Run settings. Time step dt = 0.01 and 10 orbits for the main comparison.

Conserved quantities I check. Specific energy ```E = v²/2 − μ/r``` and specific angular momentum ```h = x·v_y − y·v_x```. Both are constant for the true orbit, so any change in the computed values measures numerical error.

## Exact (analytical) solution

The exact orbit is found from Kepler's equation:

```M = n t, with n = √(μ/a³)```

```M = E − e sin E ```    (solved for the eccentric anomaly E)

I solve this equation for E with Newton–Raphson iteration, then get the position:

```x = a (cos E − e)```

```y = a √(1 − e²) sin E```

This gives the reference for the position error of every numerical method.

## Numerical methods

All three methods solve dr/dt = v and dv/dt = a(r) by stepping forward in small time steps dt.

| Method | Idea | Order |
|---|---|---|
| Euler | Uses position, velocity and acceleration from the start of the step | 1 |
| Leapfrog (kick–drift–kick) | Half step of velocity, full step of position, half step of velocity again | 2 |
| RK4 | Takes four slope estimates per step and combines them | 4 |

## Formulas

In all three methods, Δt is the time step, the subscript n means "at step n", and the acceleration is

```a(r) = −μ r / |r|³```

**1. Euler method**

```
rₙ₊₁ = rₙ + vₙ Δt
vₙ₊₁ = vₙ + a(rₙ) Δt
```

Both updates use only values from the start of the step. This is the first-order Taylor expansion with the higher terms dropped. The error per step is of order Δt², and the total error over a fixed time is of order Δt.

**2. Leapfrog method (kick–drift–kick)**
```
v_half = vₙ + ½ a(rₙ) Δt        (half kick)
rₙ₊₁   = rₙ + v_half Δt         (drift)
vₙ₊₁   = v_half + ½ a(rₙ₊₁) Δt  (half kick)
```
The velocity is first advanced by half a step, the position by a full step using that mid-step velocity, and then the velocity is completed using the acceleration at the new position. The total error over a fixed time is of order Δt² (second order).

**3. Fourth-order Runge–Kutta (RK4)**

State:          y = (r, v)

Rate of change: f(y) = (v, a(r))

Each step takes four slope estimates:
```
k₁ = f(yₙ)
k₂ = f(yₙ + ½ Δt k₁)
k₃ = f(yₙ + ½ Δt k₂)
k₄ = f(yₙ + Δt k₃)
```
and combines them with weights 1, 2, 2, 1:
```
yₙ₊₁ = yₙ + (Δt / 6) (k₁ + 2k₂ + 2k₃ + k₄)
```
The slopes at the start, twice in the middle and at the end of the step are averaged. The total error over a fixed time is of order Δt⁴ (fourth order).

## How the methods behave

Euler method: in this simulation, the Euler method introduces a systematic energy error. This causes the numerical trajectory to spiral outward, progressively deviating from the analytical orbit.

Leapfrog centres the update and is symplectic: it preserves the phase-space structure of Hamiltonian motion. As a result its energy error stays bounded instead of drifting. It also conserves angular momentum exactly for a central force, because each kick changes the velocity only along the position vector, which cannot change r × v.

RK4 is much more accurate per step, but it is not symplectic, so its energy error drifts slowly over very long runs.

## Results

Main run: dt = 0.01, 10 orbits.

## Orbital trajectories and animation

Orbital trajectories

The Euler method exhibits an outward spiralling trajectory due to its accumulated numerical errors, whereas Leapfrog and RK4 initially follow the analytical elliptical orbit much more closely. Over longer simulations, numerical deviations accumulate, causing the trajectories to gradually drift away from the analytical solution.

The animation (shown at the top of this page) shows all three methods side by side, each against the exact orbit. The simulation time is shown on the figure. Euler spirals outward, while leapfrog and RK4 stay on the ellipse. The animation also illustrates Kepler's Second Law: the body moves faster near periapsis, where it is closest to the other body, and slower near apoapsis, where it is farthest away. This demonstrates the variation in orbital speed throughout an elliptical orbit.

### Conservation and accuracy (maximum over the run)

| Method | Energy error | Angular momentum error | Position error |
|---|---|---|---|
| Euler | 7.2 × 10⁻¹ | 3.5 × 10⁻¹ | 6.5 |
| Leapfrog | 5.4 × 10⁻⁴ | about 6 × 10⁻¹⁵ | 9.0 × 10⁻² |
| RK4 | 2.1 × 10⁻⁷ | 2.7 × 10⁻⁸ | 2.1 × 10⁻⁵ |


Note on the angular momentum plot. Leapfrog's angular momentum error sits at about 10⁻¹⁵ to 10⁻¹³. This is rounding noise from the computer, not a truncation error, because the method conserves angular momentum exactly for a central force. That is why the leapfrog line is flat in the convergence plot below.


## Convergence study 1: time step

I ran each method over 10 orbits with dt from 0.1 down to 0.001 and plotted the maximum errors on a log-log graph. The slope of each line gives the order of the method.

Convergence with time step

| Method | Energy slope | Position slope | Expected order |
|---|---|---|---|
| Euler | about 0.4 to 0.5 | about 0.4 to 0.6 | 1 |
| Leapfrog | 2.00 | 2.00 (for dt ≤ 0.01) | 2 |
| RK4 | about 4.5 | about 4.4 | 4 |

Why Euler's slope is not 1. Euler's errors are of order 1 even at the smallest time steps used here, so the study is not yet in the small-error regime where the first-order law holds. Smaller time steps or a shorter run would be needed to see a slope close to 1.

Why RK4's slope is a little above 4. RK4 theoretically has a fourth-order global error, O(Δt⁴). The slightly higher slope observed in the convergence plot does not indicate that the method exceeds fourth-order accuracy. It can arise because the tested time steps have not fully reached the asymptotic convergence regime, where the fourth-order error dominates. Higher-order error terms and the finite range of time steps can also influence the fitted slope.

## Convergence study 2: number of orbits

I ran each method with dt = 0.01 for 1, 10, 100, 500 and 1000 orbits and recorded the maximum errors.

Errors against number of orbits

| Orbits | Leapfrog energy error | RK4 energy error |
|---|---|---|
| 1 | 5.4 × 10⁻⁴ | 5.5 × 10⁻⁸ |
| 10 | 5.4 × 10⁻⁴ | 2.1 × 10⁻⁷ |
| 100 | 5.4 × 10⁻⁴ | 1.8 × 10⁻⁶ |
| 500 | 5.4 × 10⁻⁴ | 8.6 × 10⁻⁶ |
| 1000 | 5.4 × 10⁻⁴ | 1.7 × 10⁻⁵ |

**What this shows.**

- Leapfrog's maximum energy error stays the same however many orbits I run. The energy oscillates around the true value and does not drift.
- RK4's error grows steadily with the number of orbits. That is drift.
- At dt = 0.01, RK4 is still more accurate than leapfrog even after 1000 orbits. If the linear growth continues, leapfrog would only become the better choice after tens of thousands of orbits (this is an extrapolation).
- **Euler:** after about 100 orbits its energy error reaches about 1 and its position error keeps growing. This does not mean Euler has become stable. The body has gained so much energy that it leaves the orbit, so the numbers stop being meaningful.
- Position error for leapfrog levels off at about the size of the orbit, because after many orbits the error is mostly a phase error on a bounded path. For long runs, energy error is the better measure.

## Conclusions

The project examines the different numerical properties of the three integration methods.

1. **Euler is not suitable for orbits.** It adds energy every step, and the orbit spirals outward.
2. **Leapfrog conserves angular momentum to rounding error and keeps energy bounded.** It is second order (measured slope 2.00) and gives the same maximum energy error whether I run 1 or 1000 orbits.
3. **RK4 is by far the most accurate per step** (a factor of about 2500 smaller energy error than leapfrog over 10 orbits at dt = 0.01), but its error grows with the number of orbits.
4. **Which method is best depends on the time step and the duration.** For short runs at small steps RK4 wins, and for very long runs leapfrog's bounded error becomes the advantage.
5. **Validation:** the numerical orbits agree with the analytical Kepler solution, and the measured convergence rates match the expected order for leapfrog and, within limits, for RK4.

## Limitations
- The project does not currently include perturbations from additional gravitational bodies, relativistic corrections, adaptive time-step integration, or external astronomical observational data.
- Motion is in 2D only.
- Only one orbit (e = 0.5) was studied, and only one set of masses. Other eccentricities may behave differently.
  
## Next steps

- Extend to an N-body simulator with leapfrog (3 or 4 bodies with different masses)
- Add a symplectic higher-order method and compare it with RK4 and leapfrog
- Use other eccentricities and a longer run at larger time steps to test where RK4 and leapfrog cross over
- A 3D version

## How to run
1. **Install Python and Jupyter Notebook or JupyterLab.**
2. **Install the required libraries:**
3. **pip install numpy matplotlib jupyter**
4. **Clone or download this repository.**
5. **Open a terminal in the project directory.**

   Launch JupyterLab:

   **jupyter lab**
7. **Open two_body_problem.ipynb.**
8. **Select Kernel → Restart Kernel and Run All Cells.**

The notebook will run the numerical simulations, calculate the errors, generate the plots, and save the orbital animation as a GIF. The long-term study (1000 orbits) takes a few minutes.
