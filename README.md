# Orbital-Trajectory-Simulator
# Earth-Moon-Orbital-Mechanics-Simulation

**MATLAB Orbital Mechanics Project | Numerical Integration & Astrodynamics**  
**Project:** 2D Earth–Moon Spacecraft Trajectory Simulation

## Overview

Modeled a spacecraft traveling through the Earth–Moon system under Newtonian gravity using MATLAB. Position and velocity are propagated with semi-implicit Euler integration while accounting for gravitational attraction from both Earth and the Moon alongside timed thrust maneuvers[cite: 1, 2, 3].

The simulation illustrates sub-orbital ascent, Earth-orbit insertion, trans-lunar/lunar-encounter burns, return transfer, and Earth-descent deceleration, plotting the resulting trajectory against Earth and Moon circles[cite: 1, 2, 3, 4].

## System Architecture

**Initial State (`y = 6371 km`) → Burn Schedule (`f_T, theta1`) → Two-Body Gravity (`Earth + Moon`) → Euler Propagator → Trajectory Plot**

At each 1 s time step, the loop checks for Earth surface impact, selects the active burn stage, computes gravitational forces from Earth and the Moon, updates velocity and position, and records `(x, y)`[cite: 1, 2, 3].

## Design and Simulation

- Configured physical constants (`G = 6.6743e-11`, `m_cap = 20,000 kg`, `m_earth = 5.972e24 kg`, `m_moon = 7.35e22 kg`, `d_moon = 384,400 km`) and ran `N = 1,204,326` steps with `h = 1 s`[cite: 1, 2, 3].
- Modeled staged thrust profiles across sub-orbit, Earth orbit, lunar encounter, and descent deceleration windows using `cosd`/`sind` and `atan2d`[cite: 1, 2, 3].
- Plotted the spacecraft path (`'g'`) alongside Earth (`'b'`, radius `6,371 km`) and the Moon (`'r'`, radius `1,737 km` at `384,400 km`)[cite: 1, 2, 3, 4].

## Physical Implementation and Testing

Executed in MATLAB as a time-stepped script with `axis equal` and `grid on` visualization of the lunar flyby and return loop[cite: 1, 2, 3, 4].

### Simulation Summary

| Metric | Result |
|---|---|
| Round-trip duration | **13.93 days** (`N = 1,204,326`, `h = 1 s`)[cite: 1] |
| Spacecraft mass | **20,000 kg**[cite: 1] |
| Earth–Moon distance | **384,400 km**[cite: 1, 3] |
| Final burn window | `i <= 1,100,200` (`f_T = 1.4e5`, `theta1 = 90°`)[cite: 2] |

The generated `Lunar Trajectory` plot shows a looping pass past the Moon and a return curve back toward the Earth region[cite: 3, 4].

## Engineering Challenges and Lessons

The main numerical caveat is **first-order Euler accuracy**. Explicit Euler on orbital mechanics can accumulate energy drift over multi-day horizons
