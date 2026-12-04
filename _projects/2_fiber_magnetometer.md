---
layout: page
title: NV-center magnetometer
description: A fiber-based NV-ensemble magnetometer at Qubiz.team. Optically detected magnetic resonance through a single optical fiber, now driven by a Qblox Cluster.
img: assets/img/cards/magnetometer.png
importance: 1
category: qubiz.team
---

<style>
  article p,
  article li,
  .caption {
    text-align: justify;
    hyphens: auto;
  }
</style>

At [Qubiz.team](https://qubiz.team) (Bilbao, Sep. 2026 – present) I build and operate a fiber-based optical quantum sensing setup for magnetic field sensing, based on NV centers in diamond. A green laser excites the NV centers through an optical fiber and the photoluminescence returns through the same fiber. When a microwave field hits the spin resonance near 2.87 GHz, the photoluminescence drops: this is optically detected magnetic resonance (ODMR), and the position of the dip tracks the magnetic field.

<div class="row mt-3">
  <div class="col-sm-8 mx-auto">
    {% include figure.liquid loading="eager" path="assets/img/magnetometer/odmr_oscilloscope.png" class="img-fluid rounded z-depth-1" zoomable=true %}
  </div>
</div>
<div class="caption">
  First CW-ODMR (September 2026), measured with the fiber setup and read out on an oscilloscope, at zero field. Well, zero apart from the Earth's ~50 µT, which the NV centers are too polite to ignore.
</div>

## The current setup

In December 2026 the setup moved to a Qblox Cluster, a control system built for qubit experiments, with QCM, QCM-RF and QRM modules. The QCM-RF module now generates the microwaves, which go through an amplifier to the diamond at the end of the fiber, and the laser is switched on and off with TTL modulation. The fiber tip sits at the center of a pair of coils that set the bias magnetic field. The same hardware will run the pulsed sequences for Rabi and $$T_1$$ measurements.

<div class="row mt-3">
  <div class="col-sm mt-3 mt-md-0">
    {% include figure.liquid loading="eager" path="assets/img/magnetometer/setup_table.jpg" class="img-fluid rounded z-depth-1" zoomable=true %}
  </div>
  <div class="col-sm mt-3 mt-md-0">
    {% include figure.liquid loading="eager" path="assets/img/magnetometer/setup_coils.jpg" class="img-fluid rounded z-depth-1" zoomable=true %}
  </div>
</div>
<div class="caption">
  Left: the optical table, with the Qblox Cluster (blue), the laser and the microwave amplifier, and the bias coils on the right. Right: the fiber tip, glowing green, at the center of the coils.
</div>

<div class="row mt-3">
  <div class="col-sm-9 mx-auto">
    {% include figure.liquid loading="eager" path="assets/img/magnetometer/odmr_qblox_2026-12.png" class="img-fluid rounded z-depth-1" zoomable=true %}
  </div>
</div>
<div class="caption">
  CW-ODMR with the new setup (December 2026): microwaves from the Qblox QCM-RF module, laser modulated at 1 kHz, signal recorded with a Moku. Gray: five individual sweeps; blue: their average. The resonance near 2870 MHz is split into two dips about 5 MHz apart, with a contrast of almost 5 %.
</div>

Related pages: the [open-system simulations](/projects/qubiz_nv_simulations/) of the NV center that I use alongside the experiment, and the [microwave delivery](/projects/qubiz_microwave_delivery/) work for hyperpolarization.
