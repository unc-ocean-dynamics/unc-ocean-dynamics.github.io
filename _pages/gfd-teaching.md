---
title: GFD Teaching Tools
description: "Interactive geophysical fluid dynamics simulators that run in the browser: rotating shallow water, two-layer, quasi-geostrophic, 2D and 3D turbulence, each with guided classroom experiments."
header:
  image: /assets/images/Banner.png
permalink: /teaching/
---

Five linked simulators for teaching geophysical fluid dynamics, in the spirit of haxiomic's [GPU Fluid Experiments](https://haxiomic.github.io/GPU-Fluid-Experiments/html5/?q=Medium) but solving the equations of rotating, stratified flow. They run on the graphics card of whatever computer opens them, right in the browser, with nothing to install. Students push the water with the cursor and watch rotation, stratification and viscosity take over.

Each 2D page opens on a sandbox: a dark Flow view where tens of thousands of particles ride the current, so you can push the water with the cursor and watch rotation take over. Behind it is a ladder of guided experiments. Every experiment starts with something to predict, then says what to look for and what to try, and has its own link (for example [oceans.unc.edu/gfd/qg.html#lesson=3](/gfd/qg.html#lesson=3)) that you can put on a slide or a course page. A Text button (or the P key) steps the text up to 200% for lectures, and each page can save a captioned image or record a video of the run.

[Start here: overview and suggested paths](/gfd/start.html){: .btn .btn--primary .btn--large}

---------------------

### Try it

<iframe src="/gfd/index.html?embed#lesson=0" width="100%" height="600" style="border:0;border-radius:6px" loading="lazy" allow="fullscreen" title="1.5-layer rotating shallow water simulator: sandbox"></iframe>

The 1.5-layer sandbox: drag to push the water, click to drop a mound, and watch the particles ride the flow as rotation takes over. Open the full page for all the controls and the guided experiments.

---------------------

### The five simulators

<a href="/gfd/index.html"><img src="/gfd/thumbs/index.jpg" alt="A mound of water spinning up into an eddy" width="180" style="float:right;margin:0 0 1em 1em;border-radius:6px"></a>

#### 1. One moving layer: 1.5-layer rotating shallow water

A single active layer over a deep, resting ocean. Gravity waves radiating out through open edges, inertial oscillations, geostrophic adjustment, coastal Kelvin waves, a front and the Bickley jet going unstable, eddies drifting west on the β-plane, equatorial waves, the Gill response to heating, and wind-driven gyres with a live comparison to Munk and Stommel theory.

[Open the 1.5-layer model](/gfd/index.html){: .btn .btn--primary}
<div style="clear:both"></div>

<a href="/gfd/two-layer.html"><img src="/gfd/thumbs/two-layer.jpg" alt="Two eddies in a two-layer ocean" width="180" style="float:right;margin:0 0 1em 1em;border-radius:6px"></a>

#### 2. Two moving layers

Light water over dense water, with both layers interactive. Barotropic and baroclinic waves, baroclinic instability of a front, eddy-driven jets, two-layer wind-driven gyres, and deep water formation: a sinking patch in the north drives a deep western boundary current and a Stommel-Arons abyssal circulation, a two-layer cartoon of the overturning circulation.

[Open the two-layer model](/gfd/two-layer.html){: .btn .btn--primary}
<div style="clear:both"></div>

<a href="/gfd/qg.html"><img src="/gfd/thumbs/qg.jpg" alt="Quasi-geostrophic turbulence" width="180" style="float:right;margin:0 0 1em 1em;border-radius:6px"></a>

#### 3. Quasi-geostrophic flow

Balanced flow only, with the gravity waves filtered out. Two-dimensional turbulence, the effect of a deformation radius, lone eddies on the β-plane, hetons, zonal jets, and the two-layer Phillips model of baroclinic turbulence.

[Open the quasi-geostrophic model](/gfd/qg.html){: .btn .btn--primary}
<div style="clear:both"></div>

<a href="/gfd/ns2d.html"><img src="/gfd/thumbs/ns2d.jpg" alt="Two-dimensional turbulence" width="180" style="float:right;margin:0 0 1em 1em;border-radius:6px"></a>

#### 4. 2D Navier-Stokes flow

No rotation and no free surface: the Reynolds number decides everything. Flow past a cylinder with a live Strouhal number and drag, Kolmogorov flow going unstable, Kelvin-Helmholtz roll-up, decaying 2D turbulence, and the Taylor-Green vortex.

[Open the 2D Navier-Stokes model](/gfd/ns2d.html){: .btn .btn--primary}
<div style="clear:both"></div>

<a href="/gfd/ns3d.html"><img src="/gfd/thumbs/ns3d.jpg" alt="Three-dimensional turbulence in a periodic cube" width="180" style="float:right;margin:0 0 1em 1em;border-radius:6px"></a>

#### 5. 3D turbulence

The same equations in a periodic cube, so students can compare 3D eddies with the 2D ones. The Taylor-Green vortex becoming turbulent, a 2D flow breaking down once a third dimension is allowed, the energy cascade, and turbulence under rotation (Taylor columns), stratification (pancakes and internal waves) or both, set by Rossby and Froude number knobs, and convection: heating below and cooling above drive rising plumes, buoyancy-driven turbulence to contrast with the stratified pancakes.

[Open the 3D turbulence model](/gfd/ns3d.html){: .btn .btn--primary}
<div style="clear:both"></div>

---------------------

### For instructors

- **Links to one experiment.** Add `#lesson=N` to any page address, for example [/gfd/ns2d.html#lesson=1](/gfd/ns2d.html#lesson=1) for flow past a cylinder. Some knobs can be set in the link too, such as `#lesson=5&re=1600` on the 2D page.
- **Fair comparisons.** Reset always gives the same starting field, and the previous run stays on the energy chart in grey, labeled with the setting you changed.
- **Measuring.** Hover over the field for position and values, use the scale bar, hover over the charts for numbers, and copy any chart's data as CSV for homework.
- **Requirements.** A recent desktop browser (Chrome, Edge, Firefox or Safari) on a computer with a graphics card made in the last several years. Phones and tablets work for the 2D models; the 3D model wants a laptop or desktop.

Source code and license: [github.com/zhazorken/rotating-shallow-water-simulation](https://github.com/zhazorken/rotating-shallow-water-simulation)
