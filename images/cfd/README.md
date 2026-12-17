# CFD example animations

Animations embedded by the Portfolio child pages. `/portfolio/` itself is a hub
page and embeds no media — each group below lives on exactly one child page.

| Page | Source file |
|---|---|
| `/portfolio/frontier/taylor-green/`     | `_pages/portfolio-frontier-taylor-green.md` |
| `/portfolio/frontier/ldc2d/`            | `_pages/portfolio-frontier-ldc2d.md` |
| `/portfolio/cloud-chamber/particle-2d/` | `_pages/portfolio-cloud-chamber-particle-2d.md` |
| `/portfolio/cloud-chamber/taylor-green/`| `_pages/portfolio-cloud-chamber-taylor-green.md` |
| `/portfolio/cloud-chamber/rayleigh-benard/` | `_pages/portfolio-cloud-chamber-rayleigh-benard.md` |
| `/portfolio/cloud-chamber/chamber/` | `_pages/portfolio-cloud-chamber-chamber.md` |
| `/portfolio/cloud-chamber/bnl-case3-ra1e7/` | `_pages/portfolio-cloud-chamber-bnl-case3-ra1e7.md` |

## Taylor–Green Vortex (3D) — serial vs. parallel

Page: `/portfolio/frontier/taylor-green/`

| File | Run | Field |
|---|---|---|
| `TG-3d-serial-velocity.mp4`   | serial   | velocity |
| `TG-3d-serial-pressure.mp4`   | serial   | pressure |
| `TG-3d-parallel-velocity.mp4` | parallel | velocity |
| `TG-3d-parallel-pressure.mp4` | parallel | pressure |

## Lid-Driven Cavity (2D) — FronTierCpp serial vs. parallel

Page: `/portfolio/frontier/ldc2d/`

FS = FronTierCpp serial, FP = FronTierCpp parallel, FPH = FronTierCpp parallel
on BNL's hpc1 cluster. The FS and FP runs advanced to step 10000 and wrote 708
output frames. Each run shows the velocity vector field alongside the pressure
field; FPH contributes a velocity field only.

| File | Config | Field |
|---|---|---|
| `ldc2d_FS_velocity_vector.mp4` | FronTierCpp serial        | velocity vector field |
| `ldc2d_FS_pressure.mp4`        | FronTierCpp serial        | pressure |
| `ldc2d_FP_velocity_vector.mp4` | FronTierCpp parallel      | velocity vector field |
| `ldc2d_FP_pressure.mp4`        | FronTierCpp parallel      | pressure |
| `ldc2d_FPH_velocity.mp4`       | FronTierCpp parallel/hpc1 | velocity field |

## Cloud Chamber (ported from the climate PR-DNS code)

Pages: `/portfolio/cloud-chamber/taylor-green/` (TG2d + TG3d),
`/portfolio/cloud-chamber/particle-2d/` (particle2d), and
`/portfolio/cloud-chamber/rayleigh-benard/` (rbconv).

| File | Case | Field |
|---|---|---|
| `TG2d_xvel.gif`        | Taylor–Green 2D | x-velocity |
| `TG2d_yvel.gif`        | Taylor–Green 2D | y-velocity |
| `TG2d_vort.gif`        | Taylor–Green 2D | vorticity |
| `TG2d_temperature.gif` | Taylor–Green 2D | temperature |
| `TG2d_supersat.gif`    | Taylor–Green 2D | supersaturation |
| `TG2d_cloud.gif`       | Taylor–Green 2D | cloud |
| `particle2d_vort.gif`        | Particles 2D | vorticity |
| `particle2d_temperature.gif` | Particles 2D | temperature |
| `particle2d_supersat.gif`    | Particles 2D | supersaturation |
| `TG3d_CC_velocity_vector.mp4` | Taylor–Green 3D | velocity vector field |
| `rbconv_xvel.mp4`        | Rayleigh–Bénard convection 2D | x-velocity |
| `rbconv_yvel.mp4`        | Rayleigh–Bénard convection 2D | y-velocity |
| `rbconv_temperature.mp4` | Rayleigh–Bénard convection 2D | temperature |
| `rbconv_velocity_vector.mp4` | Rayleigh–Bénard convection 2D | velocity vector field |
| `rb_3d_serial_velocity.mp4`            | Rayleigh–Bénard convection 3D serial   | velocity vector field |
| `rb_3d_parallel_velocity.mp4`          | Rayleigh–Bénard convection 3D parallel | velocity vector field |
| `rb_3d_serial_Yslice_temperature.mp4`  | Rayleigh–Bénard convection 3D serial   | temperature (Y-slice) |
| `rb_3d_parallel_Yslice_temperature.mp4`| Rayleigh–Bénard convection 3D parallel | temperature (Y-slice) |
| `rb_3d_serial_Zslice_temperature.mp4`  | Rayleigh–Bénard convection 3D serial   | temperature (Z-slice) |
| `rb_3d_parallel_Zslice_temperature.mp4`| Rayleigh–Bénard convection 3D parallel | temperature (Z-slice) |

## Chamber (Dirichlet walls)

Page: `/portfolio/cloud-chamber/chamber/`. The 2D chamber has every boundary
at prescribed temperature (bottom 270.75 K, top 269.25 K, other walls 270 K);
max time 300, max steps 5000, serial vs. parallel per field. `chamber3d` is
the 0.5 m cubic convection cloud chamber Case 3 (Ra ≈ 4.5×10⁷, Pr ≈ 0.79, frames every
5 s to t = 300 s), run at two resolutions: 128³ (64 ranks, 1 Perlmutter node)
and 256³ (512 ranks, 8 nodes).

| File | Run | Field |
|---|---|---|
| `chamber2d_xvel_serial.mp4`            | 2D serial   | x-velocity |
| `chamber2d_xvel_parallel.mp4`          | 2D parallel | x-velocity |
| `chamber2d_yvel_serial.mp4`            | 2D serial   | y-velocity |
| `chamber2d_yvel_parallel.mp4`          | 2D parallel | y-velocity |
| `chamber2d_temperature_serial.mp4`     | 2D serial   | temperature |
| `chamber2d_temperature_parallel.mp4`   | 2D parallel | temperature |
| `chamber2d_vector_velocity_serial.mp4`   | 2D serial   | velocity vector field |
| `chamber2d_vector_velocity_parallel.mp4` | 2D parallel | velocity vector field |
| `chamber3d128_velocity.mp4`              | 3D 128³ | velocity |
| `chamber3d128_temperature_xslice.mp4`   | 3D 128³ | temperature (X-slice) |
| `chamber3d128_temperature_yslice.mp4`   | 3D 128³ | temperature (Y-slice) |
| `chamber3d128_temperature_zslice.mp4`   | 3D 128³ | temperature (Z-slice) |
| `chamber3d256_velocity.mp4`              | 3D 256³ | velocity |
| `chamber3d256_temperature_xslice.mp4`   | 3D 256³ | temperature (X-slice) |
| `chamber3d256_temperature_yslice.mp4`   | 3D 256³ | temperature (Y-slice) |
| `chamber3d256_temperature_zslice.mp4`   | 3D 256³ | temperature (Z-slice) |

Scaling-study figures on the same page: `chamber3d_scaling_strong.png`,
`chamber3d_scaling_weak.png`, `chamber3d_scaling_per_routine.png` (Perlmutter,
64 ranks/node). The full per-routine timing table lives at
`files/chamber3d-scaling-table.csv`.

## BNL convection cloud chamber Case 3 at Ra = 1e7 (256³)

Page: `/portfolio/cloud-chamber/bnl-case3-ra1e7/`. Case 3 with the viscosity
and the thermal diffusivity both raised 21.7 times. One run on hpc1; the
videos are 301 frames at 15 fps, 1200 x 1200. The numbers on the page are
copied from the run's `summary.md`.

| File | Kind | Shows |
|---|---|---|
| `bnl3_ra1e7_velocity_arrows.mp4`         | video | velocity arrows, whole box |
| `bnl3_ra1e7_temperature_xslice.mp4`      | video | temperature (X-slice) |
| `bnl3_ra1e7_temperature_yslice.mp4`      | video | temperature (Y-slice) |
| `bnl3_ra1e7_temperature_zslice.mp4`      | video | temperature (Z-slice) |
| `bnl3_ra1e7_temperature_isosurfaces.mp4` | video | temperature isosurfaces, 282 K and 286 K |
| `bnl3_ra1e7_setup.png`             | figure | the six wall temperatures, cube in two 3-D views |
| `bnl3_ra1e7_nusselt_walls.png`     | figure | wall Nusselt numbers over time |
| `bnl3_ra1e7_edges_and_strip.png`   | figure | Nusselt number near the edges and against strip width |
| `bnl3_ra1e7_heat_balance.png`      | figure | heat flow per wall and their sum |
| `bnl3_ra1e7_temperature_drift.png` | figure | mean air temperature over time |

To add or swap an animation, drop the file here and reference it from a
`<video><source src="/images/cfd/NAME.mp4" type="video/mp4"></video>` block (or
an `<img>` for a GIF) in the relevant child page above. Keep files small for
fast loading (these range ~0.2–8 MB).
