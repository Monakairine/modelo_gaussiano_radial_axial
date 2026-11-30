# Gaussian model for radial and axial dipole lattices

Part of my PhD research on near-field spatial coherence (Physics, UFMG, 2020).
[TwoDipoles](https://github.com/Monakairine/TwoDipoles) explains the physics and shows the main results.

This repository models infinite lattices of dipoles in three arrangements: oriented radially, oriented axially, and with three-fold symmetry.

## The approach

The near field of a dipole at height $z$ contains kernels such as this one, for the radial case:

```math
\frac{3yz}{\left(x^2+y^2+z^2\right)^{5/2}}\,\frac{y}{\sqrt{x^2+y^2}}
= \frac{3y^2}{z^5\left[(x/z)^2+(y/z)^2+1\right]^{5/2}}\,\frac{1}{\sqrt{(x/z)^2+(y/z)^2}}
```

The model needs the two-dimensional Fourier transform of these kernels.
The notebook approximates each kernel with a sum of five Gaussians:

```math
\approx \frac{y^2}{z^5}\sum_{i=1}^{5} a_i\, e^{-b_i (x^2+y^2)/z^2}
```

The ten parameters $`a_i, b_i`$ are fitted with `scipy.optimize.curve_fit` on a 3000 × 3000 grid.
The Fourier transform of a Gaussian is a Gaussian, so the fitted kernel has a closed-form transform.

## What is in this repository

| Path | What it does |
| --- | --- |
| `(Usando curve_fit) Modelo Gaussiano radial-axial .ipynb` | Fits the sums of Gaussians for the radial and axial kernels |
| `Modelo_gaussiano_radial_axial_Mathematica/` | Mathematica notebooks for the radial, axial and three-fold cases, and the plots they produced (PDF) |

Notebooks, comments and file names are in Portuguese.
The code is kept as it was written in 2020.
