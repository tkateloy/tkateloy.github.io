---
layout: single
title: "Nose Cone Analysis"
excerpt: "Simulated drag at Mach 0.7 and the strength of the shock cord pin"
context: "Project Daedalus, UCSD Rocket Propulsion Laboratory"
permalink: /portfolio/1-project-daedalus/nose-cone/analysis/
parent_url: /portfolio/1-project-daedalus/nose-cone/
parent_title: "Nose Cone"
order: 2
author_profile: true
share: false
comments: false
---

Two checks on the 76 mm Von Kármán nose cone made with the [nose cone generator](/portfolio/1-project-daedalus/nose-cone/generator/): how much drag it adds, and how hard the shock cord can pull on it.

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
