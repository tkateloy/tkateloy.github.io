---
layout: single
title: "Nose Cone"
excerpt: "A Von Kármán profile generated in MATLAB, modeled in Fusion and checked for drag and shock-cord strength"
context: "Project Daedalus, UCSD Rocket Propulsion Laboratory"
permalink: /portfolio/1-project-daedalus/nose-cone/
parent_url: /portfolio/1-project-daedalus/
parent_title: "Project Daedalus"
order: 2
author_profile: true
share: false
comments: false
---

The nose cone uses a **Von Kármán profile**, 76 mm long with a 41 mm base. That curve is hard to draw accurately by hand in CAD, so I generated it in MATLAB and imported it as a sketch.

From MATLAB to Fusion
======

1. **Set the size.** The script takes the length, base diameter and Haack constant. Setting C = 0 gives the Von Kármán shape.
2. **Calculate the curve.** It works out 50 points from the Haack equation, packed more closely near the tip and base.
3. **Smooth it.** A cubic spline turns those into **250 evenly spaced points**.
4. **Export it.** The points are saved as X, Y, Z columns in a CSV file, with Z = 0 so the sketch stays flat.
5. **Model it.** I imported the CSV into a Fusion sketch and revolved the profile to make the nose cone.

![MATLAB script that calculates the Von Kármán profile and exports it as a CSV](/images/nose-cone-matlab-code.png)

_The MATLAB script, up to the CSV export._

![Nose cone half profile drawn from the CSV points](/images/nose-cone-csv-sketch.png)

_The profile from the CSV points, plotted with the axis it is revolved around._

To change the nose cone, I edit the length or diameter in the script and export a new CSV. Changing the constant gives any other Haack series shape.

Drag at Mach 0.7
======
A CFD simulation in SU2 at Mach 0.7 (238 m/s, sea level) puts the drag on the nose cone at **about 1.1 N**. About 85% of that is skin friction.

![Airflow around the nose cone at Mach 0.7](/images/nose-cone-airflow.png)

The result changed by about 1% between the two finest grids. It covers only the nose cone, flying straight with a smooth surface, and not the body, fins or base.

Shock Cord Strength
======
The shock cord ties around a **6 mm pin** built into the nose cone's 15 mm bulkhead. A stress simulation shows where a 100 N pull loads it.

![Stress in the shock cord pin under a 100 N pull](/images/nose-cone-cord-pin.png)

The highest stress is at the sharp corners where the pin meets the bulkhead. Using published strengths for printed PETG, the estimate is that cracks could start there at **roughly 180–260 N**.

Next Steps
======
- Round the pin's corners and print the bulkhead solid.
- Pull-test a printed part to check the estimate.
