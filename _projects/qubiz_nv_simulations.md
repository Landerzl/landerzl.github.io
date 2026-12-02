---
layout: page
title: NV-center simulations
description: Open-system simulations of the NV center with a seven-level Lindblad model (CW-ODMR, Ramsey, GSLAC and ESLAC), and quantum-chemistry calculations with PySCF.
img: assets/img/nv-sim/cw_odmr_sim.png
importance: 3
category: qubiz.team
github: https://github.com/Landerzl/NV-Centers-Code
---

<style>
  article p,
  article li,
  .caption {
    text-align: justify;
    hyphens: auto;
  }
</style>

<p style="font-size: 1.1rem">
  <a href="https://github.com/Landerzl/NV-Centers-Code" target="_blank" rel="noopener"><i class="fa-brands fa-github"></i> <b>Simulation code</b></a>
</p>

Alongside the [fiber magnetometer](/projects/2_fiber_magnetometer/), I wrote simulations of NV centers in two directions.

## Open-system dynamics (QuTiP)

A 7-level model of the NV center (ground and excited spin triplets plus the metastable singlet) under continuous laser driving, with Lindblad decay. It reproduces CW-ODMR spectra, Ramsey fringes, and the photoluminescence around the ground- and excited-state level anticrossings (GSLAC and ESLAC) as a function of magnetic and electric field, including the response to an oscillating electric field through the Stark effect.

<div class="row mt-3">
  <div class="col-sm mt-3 mt-md-0">
    {% include figure.liquid loading="eager" path="assets/img/nv-sim/cw_odmr_sim.png" class="img-fluid rounded z-depth-1" zoomable=true %}
  </div>
  <div class="col-sm mt-3 mt-md-0">
    {% include figure.liquid loading="eager" path="assets/img/nv-sim/eslac_gslac_E.png" class="img-fluid rounded z-depth-1" zoomable=true %}
  </div>
</div>
<div class="caption">
  Simulations with the 7-level model. Left: CW-ODMR spectrum under a bias magnetic field, with the two spin transitions split. Right: photoluminescence versus magnetic field across the ESLAC region for several axial electric fields; the GSLAC position (dashed) does not move.
</div>

## Quantum chemistry (PySCF)

DFT calculations on diamond clusters containing NV centers (with and without hydrogen passivation, single and pairs of NVs) to compute the zero-field splitting parameters D and E, their Stark shift under an applied electric field, the excited state, and the molecular orbitals. This grew into a larger study of the DC Stark effect, including the excited state: see [Electric fields on the NV center](/projects/4_nv_efield_dft/).

Code: [github.com/Landerzl/NV-Centers-Code](https://github.com/Landerzl/NV-Centers-Code)
