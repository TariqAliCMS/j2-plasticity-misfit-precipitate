# J2 Plasticity Around a Misfitting Precipitate

A spherical precipitate with a 1 % dilatational misfit strain is embedded in an
elastic–plastic matrix. The misfit stress yields the matrix in a shell around the
precipitate. The full 3D problem is solved with an FFT (spectral) elastic solver
coupled to J2 radial-return plasticity, for three hardening laws:

| Hardening law | Yield stress |
|---|---|
| Perfect plasticity | σ<sub>y</sub>(p) = σ<sub>y0</sub> |
| Linear hardening | σ<sub>y</sub>(p) = σ<sub>y0</sub> + H p |
| Power-law hardening | σ<sub>y</sub>(p) = σ<sub>y0</sub> + K p<sup>n</sup> |

Every case is compared with the analytical solution for a misfitting sphere in an
infinite elastic–plastic matrix.

<p align="center"><img src="https://raw.githubusercontent.com/TariqAliCMS/j2-plasticity-misfit-precipitate/2b42abc479deadc5723eeaf1253db815cc0acca7/figures/perfect_3d.png" width="100%"></p>

**Figure 1.** Perfect plasticity, 3D cut-away. The grey sphere is the precipitate; the bright
shell is the plastic zone, where the von Mises stress reaches the yield stress.

## Contents
1. [Summary of results](#1-summary-of-results)
2. [Model](#2-model)
3. [Perfect plasticity](#3-perfect-plasticity)
4. [Linear hardening](#4-linear-hardening)
5. [Power-law hardening](#5-power-law-hardening)
6. [Effect of hardening](#6-effect-of-hardening)
7. [Data](#7-data)
8. [Code](#code)

---

## 1. Summary of results

512³ grid; errors are measured against the analytical solution.

| | Perfect plasticity | Linear hardening | Power law |
|---|---|---|---|
| Plastic-zone radius, simulation | 1.525 R | 1.525 R | 3.34 R |
| Plastic-zone radius, analytical | 1.540 R | 1.540 R | 3.4 R |
| Stress in the plastic zone (rms) | 0.55 % of σ<sub>y</sub> | 0.55 % of σ<sub>y</sub> | 0.053 σ<sub>y</sub> (σ<sub>rr</sub>), 0.019 σ<sub>y</sub> (σ<sub>θθ</sub>) |
| Plastic strain (rms) | 0.21 % of peak | 0.10 % of peak | 2 % of peak |
| Stress inside the precipitate | 1.9 % | 0.9 % | 4 % |
| Iterations to max\|f\|/σ<sub>y</sub> < 10⁻⁸ | 56 | 25 | 56 |

- The plastic-zone radius matches to within one grid cell.
- The remaining error inside the precipitate comes from the 2-cell diffuse
  interface; it halves every time the grid is doubled (8.8 → 4.3 → 1.9 % for
  perfect plasticity at 128³ → 256³ → 512³).
- The simulation cell is periodic, so the precipitate also feels its periodic
  images. With the cell 12.8 times the precipitate radius this effect is below
  0.5 % of σ<sub>y</sub>.

## 2. Model

- **Elasticity:** isotropic, identical in precipitate and matrix, solved exactly
  in Fourier space (traction-free periodic cell). The eigenstrain is the misfit
  strain in the precipitate plus the plastic strain.
- **Plasticity:** J2 (von Mises) yield with isotropic hardening and associated
  flow. At every voxel the trial stress is returned to the yield surface; the
  elastic field is then recomputed and the two steps are repeated until the
  yield condition holds everywhere.
- **Precipitate:** sphere of radius R with a smooth (tanh) interface 2 cells wide.

| Parameter | Perfect and linear | Power law |
|---|---|---|
| C<sub>11</sub>, C<sub>12</sub>, C<sub>44</sub> (GPa) | 109.3, 55.9, 26.7 | 295.2, 132.6, 81.3 |
| Initial yield stress σ<sub>y0</sub> (GPa) | 0.296 | 0.0813 |
| Misfit strain | 1 % | 1 % |
| Hardening | H = 30.63 GPa (linear) | K = 0.852 GPa, n = 0.5 |
| Grid, precipitate radius | 512³, R = 40 cells | 512³, R = 32 cells |

## 3. Perfect plasticity

<p align="center"><img src="https://raw.githubusercontent.com/TariqAliCMS/j2-plasticity-misfit-precipitate/2b42abc479deadc5723eeaf1253db815cc0acca7/figures/perfect_stress.png" width="100%"></p>

**Figure 2.** Radial and hoop stress along a line through the centre. Inside the plastic zone
the hoop and radial stress differ by exactly σ<sub>y</sub>; outside it they decay
as r⁻³.

<p align="center"><img src="https://raw.githubusercontent.com/TariqAliCMS/j2-plasticity-misfit-precipitate/2b42abc479deadc5723eeaf1253db815cc0acca7/figures/perfect_plastic_strain.png" width="100%"></p>

**Figure 3.** Plastic strain. It is largest at the precipitate surface and falls to zero at the
edge of the plastic zone, r = 1.54 R.

<p align="center"><img src="https://raw.githubusercontent.com/TariqAliCMS/j2-plasticity-misfit-precipitate/2b42abc479deadc5723eeaf1253db815cc0acca7/figures/perfect_maps.png" width="100%"></p>

**Figure 4.** Mid-plane section. Left: von Mises stress, capped at the yield stress in the plastic shell. Right: equivalent plastic strain, confined to the shell between r = R and r = 1.54 R.

## 4. Linear hardening

<p align="center"><img src="https://raw.githubusercontent.com/TariqAliCMS/j2-plasticity-misfit-precipitate/2b42abc479deadc5723eeaf1253db815cc0acca7/figures/linear_stress.png" width="100%"></p>

**Figure 5.** Radial and hoop stress along a line through the centre, linear hardening.

<p align="center"><img src="https://raw.githubusercontent.com/TariqAliCMS/j2-plasticity-misfit-precipitate/2b42abc479deadc5723eeaf1253db815cc0acca7/figures/linear_plastic_strain.png" width="100%"></p>

**Figure 6.** Plastic strain, linear hardening. With hardening, the stress inside the precipitate is more compressive
(−1.86 σ<sub>y</sub> instead of −1.53 σ<sub>y</sub>) and the peak plastic strain is
smaller (0.93 % instead of 1.45 %). The plastic-zone radius is unchanged.

<p align="center"><img src="https://raw.githubusercontent.com/TariqAliCMS/j2-plasticity-misfit-precipitate/2b42abc479deadc5723eeaf1253db815cc0acca7/figures/linear_maps.png" width="100%"></p>

**Figure 7.** Mid-plane section, linear hardening. The von Mises stress now rises above the yield stress at the precipitate surface.

<p align="center"><img src="https://raw.githubusercontent.com/TariqAliCMS/j2-plasticity-misfit-precipitate/2b42abc479deadc5723eeaf1253db815cc0acca7/figures/linear_3d.png" width="100%"></p>

**Figure 8.** Linear hardening, 3D cut-away. The highest stress is in a thin layer at the precipitate surface.

## 5. Power-law hardening

<p align="center"><img src="https://raw.githubusercontent.com/TariqAliCMS/j2-plasticity-misfit-precipitate/2b42abc479deadc5723eeaf1253db815cc0acca7/figures/power_stress.png" width="100%"></p>

**Figure 9.** Radial and hoop stress along a line through the centre, power-law hardening.

<p align="center"><img src="https://raw.githubusercontent.com/TariqAliCMS/j2-plasticity-misfit-precipitate/2b42abc479deadc5723eeaf1253db815cc0acca7/figures/power_plastic_strain.png" width="100%"></p>

**Figure 10.** Plastic strain, power-law hardening. The analytical curves for the power law are the analytical data in
[results/analytical/](results/analytical/). The softer, low-yield matrix gives a
much wider plastic zone, extending to 3.4 R.

<p align="center"><img src="https://raw.githubusercontent.com/TariqAliCMS/j2-plasticity-misfit-precipitate/2b42abc479deadc5723eeaf1253db815cc0acca7/figures/power_maps.png" width="100%"></p>

**Figure 11.** Mid-plane section, power-law hardening. The plastic zone is much wider than for the other two cases.

<p align="center"><img src="https://raw.githubusercontent.com/TariqAliCMS/j2-plasticity-misfit-precipitate/2b42abc479deadc5723eeaf1253db815cc0acca7/figures/power_3d.png" width="100%"></p>

**Figure 12.** Power-law hardening, 3D cut-away. The plastic shell extends to 3.4 times the precipitate radius.

## 6. Effect of hardening

<p align="center"><img src="https://raw.githubusercontent.com/TariqAliCMS/j2-plasticity-misfit-precipitate/2b42abc479deadc5723eeaf1253db815cc0acca7/figures/hardening_comparison.png" width="100%"></p>

**Figure 13.** Von Mises stress for the three hardening laws on the same material (perfect and
linear parameters above; power law with K = 0.286 GPa, n = 0.5). Outside the
plastic zone the three fields are identical: the plastic-zone radius does not
depend on the hardening law.

## 7. Data

| File | Contents |
|---|---|
| [results/error_table.csv](results/error_table.csv) | Errors against the analytical solution for every case and grid (128³, 256³, 512³) |
| `results/profiles/<case>_512_line.txt` | Line profiles through the centre: x/R, interface field, six stress components (GPa), von Mises stress, equivalent plastic strain, three plastic-strain components |
| `results/profiles/<case>_512_parameters.txt` | Input parameters of each run |
| [results/analytical/](results/analytical/) | Analytical power-law stress and plastic-strain curves |

## Code

The source code is not publicly available. This repository contains the results, figures and data only. Access to the code can be requested from the author.
