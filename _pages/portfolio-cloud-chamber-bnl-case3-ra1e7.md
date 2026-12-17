---
layout: single
title: "BNL Convection Cloud Chamber Case 3 at Ra = 1e7 (viscosity and diffusivity raised 21.7 times)"
permalink: /portfolio/cloud-chamber/bnl-case3-ra1e7/
author_profile: true
toc: true
toc_label: "Contents"
toc_sticky: true
---

[← Back to Portfolio](/portfolio/)

**BNL convection cloud chamber Case 3** with the **viscosity and the thermal
diffusivity both raised 21.7 times**, which brings the Rayleigh number down
from the chamber's **4.7e9** to **1e7**. The box, the six wall temperatures
and the Prandtl number are unchanged. This makes the flow resolvable on a
**256³** grid; the Nusselt numbers and the flow structure are those of
Ra = 1e7 and must not be read as the chamber's. Computed with the
**Cloud-Chamber** solver on BNL's hpc1 cluster.

- **Walls:** hot — xlo 297.65 K, yhi 296.55 K, floor (zlo) 299.55 K; cold —
  xhi 271.15 K, ylo 269.15 K, ceiling (zhi) 269.35 K; floor minus ceiling
  ΔT = 30.2 K
- **Air:** ν = 0.00032615 m²/s, κ = 0.00041313 m²/s → **Ra = 1.00001×10⁷**,
  **Pr = 0.789** (free-fall speed 1.0649 m/s, free-fall time 1.0235 s); dry,
  no droplets, no vapor; started at rest
- **Output:** one frame per second of flow, t = 0 to 300 s (293.1 free-fall
  times)

---

## Set-up

|  | **This run** |
|---|---|
| Box | 1.09 x 1.09 x 1.09 m, rigid no-slip walls on all six sides |
| Grid | 256 x 256 x 256 cells, uniform; cell size h = 4.2578 mm |
| Gravity | 0 0 -9.8 m/s², along -z: zlo is the floor, zhi the ceiling |
| Reference temperature | 284.45 K, the initial temperature; equal to the mean of floor and ceiling |
| Rayleigh number of the real chamber | 4.728×10⁹, with ν = 1.5×10⁻⁵ and κ = 1.9×10⁻⁵ m²/s; viscosity and diffusivity of this run are both 21.7436 times larger |
| Numerics | Crank-Nicolson, Van Kan projection, CFL factor 0.75 |
| Code | Cloud-Chamber commit 1989aac |

<div style="display:flex;flex-wrap:wrap;gap:1rem;margin:1rem 0;justify-content:center;">
  <figure style="flex:1 1 320px;max-width:640px;margin:0;">
    <a href="/images/cfd/bnl3_ra1e7_setup.png">
      <img src="/images/cfd/bnl3_ra1e7_setup.png" alt="The cube in two views from the corner x = y = z = L, with the temperature of each of the six walls"
           style="width:100%;border:1px solid #ddd;border-radius:6px;">
    </a>
    <figcaption style="text-align:center;"><strong>The six wall temperatures</strong> — the cube seen from the same corner as the isosurface animation</figcaption>
  </figure>
</div>

## Animations

Each video has 301 frames at 15 frames per second: 20 s per video, 15 s of
flow per second of video. The frames are 1 s apart, about one free-fall time,
so the motion between frames is not resolved in time.

- **Velocity:** 2,000 arrows in the whole box, seen along x (y to the right,
  z up); length 0.22 m per m/s, colour = speed, 0 to 0.5 m/s. One large
  circulation, up along the hot side walls xlo and yhi, down along xhi and ylo
- **Temperature slices:** the centre planes x = L/2, y = L/2 and z = L/2;
  colour range 276 to 292 K. The layers at the walls (269.15 to 299.55 K) are
  outside it and show the end colours
- **Isosurfaces:** 282 K (blue) and 286 K (red); the bulk mean is 284 K

**Velocity and temperature (X-slice)**

<div style="display:flex;flex-wrap:wrap;gap:1rem;margin:1rem 0;">
  <figure style="flex:1 1 320px;max-width:480px;margin:0;">
    <video controls autoplay loop muted playsinline preload="metadata" style="width:100%;border:1px solid #ddd;border-radius:6px;">
      <source src="/images/cfd/bnl3_ra1e7_velocity_arrows.mp4" type="video/mp4">
      Your browser does not support the video tag.
    </video>
    <figcaption style="text-align:center;"><strong>Velocity</strong></figcaption>
  </figure>
  <figure style="flex:1 1 320px;max-width:480px;margin:0;">
    <video controls autoplay loop muted playsinline preload="metadata" style="width:100%;border:1px solid #ddd;border-radius:6px;">
      <source src="/images/cfd/bnl3_ra1e7_temperature_xslice.mp4" type="video/mp4">
      Your browser does not support the video tag.
    </video>
    <figcaption style="text-align:center;"><strong>Temperature (X-slice)</strong></figcaption>
  </figure>
</div>

**Temperature — Y- and Z-slices**

<div style="display:flex;flex-wrap:wrap;gap:1rem;margin:1rem 0;">
  <figure style="flex:1 1 320px;max-width:480px;margin:0;">
    <video controls autoplay loop muted playsinline preload="metadata" style="width:100%;border:1px solid #ddd;border-radius:6px;">
      <source src="/images/cfd/bnl3_ra1e7_temperature_yslice.mp4" type="video/mp4">
      Your browser does not support the video tag.
    </video>
    <figcaption style="text-align:center;"><strong>Temperature (Y-slice)</strong></figcaption>
  </figure>
  <figure style="flex:1 1 320px;max-width:480px;margin:0;">
    <video controls autoplay loop muted playsinline preload="metadata" style="width:100%;border:1px solid #ddd;border-radius:6px;">
      <source src="/images/cfd/bnl3_ra1e7_temperature_zslice.mp4" type="video/mp4">
      Your browser does not support the video tag.
    </video>
    <figcaption style="text-align:center;"><strong>Temperature (Z-slice)</strong></figcaption>
  </figure>
</div>

**Temperature isosurfaces**

<div style="display:flex;flex-wrap:wrap;gap:1rem;margin:1rem 0;">
  <figure style="flex:1 1 320px;max-width:480px;margin:0;">
    <video controls autoplay loop muted playsinline preload="metadata" style="width:100%;border:1px solid #ddd;border-radius:6px;">
      <source src="/images/cfd/bnl3_ra1e7_temperature_isosurfaces.mp4" type="video/mp4">
      Your browser does not support the video tag.
    </video>
    <figcaption style="text-align:center;"><strong>Isosurfaces, 282 K and 286 K</strong> — the 10 cm next to the three walls nearest the camera (xhi, yhi, zhi) is cut away</figcaption>
  </figure>
</div>

## Results

Averaged over **100 to 300 s** (195 free-fall times; velocity statistics are
steady from about 40 s, wall heat flows from about 30 s).

### Nusselt number of each wall

Nu = (L / ΔT) x mean wall-normal temperature gradient at the wall, with
L = 1.09 m and ΔT = 30.2 K for all six walls. Magnitudes are given. A strip of
**3.4 cm** (8 cells) along every edge of each wall is left out; the part kept
is 87.9% of the wall.

<div style="overflow-x:auto;" markdown="1">

| Wall | Kind | T wall [K] | Nu, strip of 3.4 cm excluded | Nu, strip of 6.8 cm excluded | Nu, whole wall | Whole wall: second half minus first half |
|---|---|---|---|---|---|---|
| xlo | hot | 297.65 | **11.49 ± 0.14** | 11.58 ± 0.15 | 14.41 ± 0.07 | -0.06 ± 0.13 |
| xhi | cold | 271.15 | **10.48 ± 0.09** | 10.48 ± 0.10 | 13.29 ± 0.05 | +0.07 ± 0.11 |
| ylo | cold | 269.15 | **12.58 ± 0.11** | 12.61 ± 0.13 | 16.07 ± 0.06 | -0.28 ± 0.11 |
| yhi | hot | 296.55 | **10.28 ± 0.12** | 10.39 ± 0.14 | 12.82 ± 0.07 | 0.00 ± 0.13 |
| zlo | hot | 299.55 | **21.81 ± 0.15** | 21.27 ± 0.14 | 24.94 ± 0.06 | -0.01 ± 0.12 |
| zhi | cold | 269.35 | **20.03 ± 0.17** | 19.49 ± 0.18 | 22.84 ± 0.07 | +0.24 ± 0.13 |

</div>

The strip-excluded values are means over 21 saved fields (one every 10 s);
their uncertainty is the standard error over those fields and contains no
estimate of grid or drift effects.

<div style="display:flex;flex-wrap:wrap;gap:1rem;margin:1rem 0;justify-content:center;">
  <figure style="flex:1 1 320px;max-width:640px;margin:0;">
    <a href="/images/cfd/bnl3_ra1e7_nusselt_walls.png">
      <img src="/images/cfd/bnl3_ra1e7_nusselt_walls.png" alt="Nusselt number of the six walls over time, edge strip excluded and whole wall"
           style="width:100%;border:1px solid #ddd;border-radius:6px;">
    </a>
    <figcaption style="text-align:center;"><strong>Wall Nusselt numbers</strong> — edge strip excluded (top) and whole wall (bottom)</figcaption>
  </figure>
</div>

<div style="display:flex;flex-wrap:wrap;gap:1rem;margin:1rem 0;justify-content:center;">
  <figure style="flex:1 1 320px;max-width:640px;margin:0;">
    <a href="/images/cfd/bnl3_ra1e7_edges_and_strip.png">
      <img src="/images/cfd/bnl3_ra1e7_edges_and_strip.png" alt="Local Nusselt number against distance from a wall edge, and wall Nusselt number against the width of the excluded strip"
           style="width:100%;border:1px solid #ddd;border-radius:6px;">
    </a>
    <figcaption style="text-align:center;"><strong>Why the edge strip is left out</strong> — Nusselt number near the edges and against strip width</figcaption>
  </figure>
</div>

### Heat balance of the six walls

- **Heat passing through:** 0.7097 K m³/s, 52.19 in Nu units (hot walls in
  52.17, cold walls out 52.20)
- **Sum of the six walls:** -0.0005 K m³/s, standard error 0.0016 — that is
  -0.07 % of the heat passing through, standard error 0.23; zero within the
  uncertainty

<div style="display:flex;flex-wrap:wrap;gap:1rem;margin:1rem 0;justify-content:center;">
  <figure style="flex:1 1 320px;max-width:640px;margin:0;">
    <a href="/images/cfd/bnl3_ra1e7_heat_balance.png">
      <img src="/images/cfd/bnl3_ra1e7_heat_balance.png" alt="Mean heat flow through each of the six walls, and their sum over time"
           style="width:100%;border:1px solid #ddd;border-radius:6px;">
    </a>
    <figcaption style="text-align:center;"><strong>Heat balance</strong> — heat flow through each wall, and their sum over time</figcaption>
  </figure>
</div>

## Run statistics

|  | **256³** |
|---|---|
| Grid | 256 x 256 x 256 cells |
| Decomposition | 4 x 8 x 8, 256 MPI ranks on 8 hpc1 nodes (32 ranks per node) |
| Time step | mean 0.0035035 s |
| Steps | 85628 at 5.54 s/step |
| Cost | 131.78 h wall, 1054.2 node-hours |

## Limits

- **Ra is 1e7, not the real chamber.** The Rayleigh number of this run is
  1.0e7. The real chamber with these wall temperatures is at 4.7e9. Viscosity
  and thermal diffusivity were both raised 21.7-fold to make the flow
  resolvable on 256³; Pr is 0.789, not 0.71. Nu and the flow structure are
  those of Ra = 1e7 and must not be read as the chamber's.
- **One grid only.** There is one 256³ run and no second grid, so grid
  convergence is not demonstrated. By the criterion of Shishkina et al.
  (2010), with the whole-wall Nu, the thermal boundary layers hold 5 to 10
  cells against 3 to 4 required; on the floor and ceiling the margin is only a
  factor 1.3 to 1.5. The Kolmogorov length is 8.2 mm against a cell size of
  4.26 mm.
- **Hot-cold edges and the strip.** Six of the twelve edges join a hot wall to
  a cold wall (jump 25.4 to 30.4 K); every wall has two. Next to them heat is
  conducted straight from one wall into the other. The first row of cells
  there carries 8% (floor, ceiling) to 13% (side walls) of the whole-wall Nu,
  and this part grows as the grid is refined. The Nu values quoted leave out a
  strip of 3.4 cm (8 cells) along every edge. On the four side walls the
  result hardly depends on the strip width (at most 2.4% between 1.7 and
  6.8 cm). On the floor and ceiling it does: with 6.8 cm they are 21.27 and
  19.49, with 13.6 cm 19.06 and 17.79, so for these two walls the value is
  tied to the stated strip width.
- **Slow drift.** The volume-mean temperature has not levelled off: it rises
  by about 0.15 K over 100-300 s (0.5% of ΔT) and is still rising at about
  4e-4 K/s in the last 100 s. Inside the window the whole-wall Nu of ylo grows
  by 1.7% and that of zhi falls by 1.1% between the two halves. The sum of the
  six wall heat flows, the kinetic energy and the dissipation rate show no
  significant trend. When the drift ends cannot be said from this run.

<div style="display:flex;flex-wrap:wrap;gap:1rem;margin:1rem 0;justify-content:center;">
  <figure style="flex:1 1 320px;max-width:640px;margin:0;">
    <a href="/images/cfd/bnl3_ra1e7_temperature_drift.png">
      <img src="/images/cfd/bnl3_ra1e7_temperature_drift.png" alt="Mean air temperature over time"
           style="width:100%;border:1px solid #ddd;border-radius:6px;">
    </a>
    <figcaption style="text-align:center;"><strong>Slow drift</strong> — mean temperature of the air in the box over time</figcaption>
  </figure>
</div>
