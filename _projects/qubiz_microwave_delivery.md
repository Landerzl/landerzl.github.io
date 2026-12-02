---
layout: page
title: Microwave delivery for hyperpolarization
description: Designing Ka-band waveguides in Ansys HFSS to bring ~28.5 GHz microwaves to a sample in a capillary, and characterizing the WR-28 waveguides with a VNA.
img: assets/img/hfss/waveguide_hfield.png
importance: 2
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

At [Qubiz.team](https://qubiz.team) I work on the microwave side of a hyperpolarization setup: microwaves around 28.5 GHz have to reach a sample held in a thin capillary. The design was done in simulation, and then I measured the real waveguides.

## Waveguide design

I design and simulate microwave waveguides in Ansys HFSS and COMSOL RF. The waveguide has to deliver a strong magnetic field component at the sample and lose as little power as possible in the bends, where it turns into heat. I iterated on the waveguide geometry, the capillary size and its angle of incidence, comparing the field at the sample and the power absorbed along the way.

<div class="row mt-3">
  <div class="col-sm mt-3 mt-md-0">
    {% include figure.liquid loading="eager" path="assets/img/hfss/waveguide_hfield.png" class="img-fluid rounded z-depth-1" zoomable=true %}
  </div>
  <div class="col-sm mt-3 mt-md-0">
    {% include figure.liquid loading="eager" path="assets/img/hfss/waveguide_bend_capillary.png" class="img-fluid rounded z-depth-1" zoomable=true %}
  </div>
</div>
<div class="caption">
  Ansys HFSS simulations at 28.5 GHz. Left: magnetic field (H) of the waveguide mode. Right: H-field magnitude in a waveguide bend with the sample capillary running through it.
</div>

## Characterizing the waveguides

The line is built from WR-28 rectangular waveguide sections (Ka band, 26–40 GHz). I measured them with a two-port vector network analyzer (Signal Hound VNA400) from 26 to 40 GHz, after a coaxial SOLT calibration, so the two coax-to-waveguide transitions are included in every measurement. One section, WR28-1, is machined with a 3.9 mm hole through which the sample capillary passes.

- **Intact sections** (WR28-2 and WR28-3) transmit about 95 % of the power across the band ($$S_{21} \approx -0.2$$ to $$-0.3$$ dB, transitions included).
- **The machined section** behaves the same up to about 37.5 GHz ($$S_{21} \approx -0.45$$ dB) and then loses more, about 1.2 dB at 40 GHz. The hole is itself a short circular waveguide, with a cutoff near 45 GHz for a 3.88 mm diameter; the closer the frequency gets to that cutoff, the more the field leaks through it. This is the most likely cause, still to be confirmed by covering the hole and measuring again.
- **With the capillary in place, filled with CPG**, transmission drops to $$-4.3$$ dB at 26–30 GHz and $$-10.5$$ dB at 38.5–40 GHz. The power balance $$1 - \lvert S_{11}\rvert^2 - \lvert S_{21}\rvert^2$$ shows where it goes: 60–88 % of the power is absorbed in the filled capillary, and the absorbed fraction grows with frequency. Reflections stay small.
- **Adding two elbows** leaves the absorbed fraction unchanged within about 5 percentage points. Between 30 and 36 GHz about 1 dB less is transmitted, but because more is reflected at the input, not because more is lost. The elbows' own loss could not be separated from these data, since the capillary was also repositioned between the two measurements.

<div class="row mt-3">
  <div class="col-sm-12 mx-auto">
    {% include figure.liquid loading="eager" path="assets/img/wr28/wr28_vna_cpg.png" class="img-fluid rounded z-depth-1" zoomable=true %}
  </div>
</div>
<div class="caption">
  VNA measurements of the WR-28 sections, 26–40 GHz. (a) Transmission of the three empty sections. (b) Transmission of the machined section with the CPG-filled capillary, without and with two elbows. (c) Fraction of the power that is neither reflected nor transmitted. Curves are smoothed with a 0.7 GHz moving median; most were digitized from the VNA screen.
</div>

One lesson from the measurement itself: the first capillary sweep used about 1000 points on a calibration taken at 201. The VNA interpolated the calibration between points and produced unphysical values, such as reflections above 0 dB. Repeated at the same 201 points as the calibration, the measurement came out clean, with $$S_{21}$$ and $$S_{12}$$ agreeing within 0.1 dB.
