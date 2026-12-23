---
layout: single
title: "Nose Cone Generator"
excerpt: "A MATLAB script that turns the Von Kármán equation into a CSV profile for a Fusion sketch"
context: "Project Daedalus, UCSD Rocket Propulsion Laboratory"
permalink: /portfolio/1-project-daedalus/nose-cone/generator/
parent_url: /portfolio/1-project-daedalus/nose-cone/
parent_title: "Nose Cone"
order: 1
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

The finished shape is checked for drag and strength in the [nose cone analysis](/portfolio/1-project-daedalus/nose-cone/analysis/).
