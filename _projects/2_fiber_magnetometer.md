---
layout: page
title: NV-center magnetometer
description: A fiber-based NV-ensemble magnetometer at Qubiz.team. Optically detected magnetic resonance through a single optical fiber.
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
  CW-ODMR measured with the fiber setup and read out on an oscilloscope, at zero field. Well, zero apart from the Earth's ~50 µT, which the NV centers are too polite to ignore.
</div>

Related pages: the [open-system simulations](/projects/qubiz_nv_simulations/) of the NV center that I use alongside the experiment, and the [microwave delivery](/projects/qubiz_microwave_delivery/) work for hyperpolarization.
