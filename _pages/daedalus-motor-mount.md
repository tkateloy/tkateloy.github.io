---
layout: single
title: "Motor Mount"
excerpt: "Replacing slanted slats with a thin ribbed tube, for about 5× less bending stress at nearly the same weight"
context: "Project Daedalus, UCSD Rocket Propulsion Laboratory"
permalink: /portfolio/1-project-daedalus/motor-mount/
parent_url: /portfolio/1-project-daedalus/
parent_title: "Project Daedalus"
order: 2
author_profile: true
share: false
comments: false
---

The motor mount is the upper part of the [fin can](/portfolio/1-project-daedalus/fin-can/). It holds the 29 mm motor in the center of the 38 mm body tube. In the first version, I cut it into slanted slats to save weight, but it gave up **too much strength**.

<img src="/images/fin-can-before.jpg" alt="Before: motor mount made of slanted slats" width="32%"> <img src="/images/fin-can-v3.jpg" alt="After: motor mount made of a thin ribbed tube" width="32%"> <img src="/images/fin-can-v3-cutaway.jpg" alt="Cutaway of the redesigned motor mount" width="32%">

_Left to right: before, after, and a cutaway of the new version._

Why It Was Weak
======
- The 15 slats were each only about 9 mm² and ran 60 mm with nothing connecting them.
- They all leaned the same way, so the section twisted easily.
- It prints upright in PETG, so bending pulled directly on the bonds between layers.

What Changed
======
- A closed **1 mm tube wall** replaces the slats.
- **Six straight ribs** reach out to the body tube, spaced between the fins.
- **45° cones** spread the load into the rings at each end and print without bridging.

Results
======

| Simulated under the same loads | Before | After |
|:--|:--|:--|
| Peak layer stress in the motor mount, bending | baseline | **about 5× lower** |
| Bending stiffness, whole part | baseline | **about 9× higher** |
| Plastic volume, whole part | 32.7 cm³ | 33.1 cm³ |

The simulation compares the two shapes as solid plastic, so it isn't a flight-load rating. The next step is to print and test the new version.
