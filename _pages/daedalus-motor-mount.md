---
layout: single
title: "Motor Mount and Fin Can"
excerpt: "One PETG print that holds the motor and fins, redesigned for about 5× less bending stress at nearly the same weight"
context: "Project Daedalus, UCSD Rocket Propulsion Laboratory"
permalink: /portfolio/1-project-daedalus/motor-mount/
parent_url: /portfolio/1-project-daedalus/
parent_title: "Project Daedalus"
order: 1
author_profile: true
share: false
comments: false
---

The motor mount and fin can print as **one PETG part**. It holds the 29 mm motor in the center of the 38 mm body tube, and the fins are built in, so there are none to align or glue on.

In the first version, I cut the upper section into slanted slats to save weight, but it gave up **too much strength**. I redesigned it as a thin ribbed tube.

<img src="/images/fin-can-before.jpg" alt="Before: fin can with a slatted motor mount" width="32%"> <img src="/images/fin-can-v3.jpg" alt="After: motor mount made of a thin ribbed tube" width="32%"> <img src="/images/fin-can-v3-cutaway.jpg" alt="Cutaway of the redesigned motor mount" width="32%">

_Left to right: before, after, and a cutaway of the new version._

Design
======
- **Fins:** three swept fins, 120° apart, that reach about 27 mm out from the base. Each has an airfoil shape up to 3 mm thick.
- **Base ring:** a 41 mm ring at the bottom, with a 38 mm section above it that slides into the body tube.
- **Bolt holes:** six holes for M3 bolts around the motor opening.
- **Windows:** three openings between the fins that cut weight.

Why the Slats Were Weak
======
- The 15 slats were each only about 9 mm² and ran 60 mm with nothing connecting them.
- They all leaned the same way, so the section twisted easily.
- It prints upright in PETG, so bending pulled directly on the bonds between layers.

What Changed
======
- A closed **1 mm tube wall** replaces the slats.
- **Six straight ribs** reach out to the body tube, spaced between the fins.
- **45° cones** spread the load into the rings at each end and print without bridging.
- **Deeper windows** between the fins remove about 1 cm³ of plastic.

Results
======

| Simulated under the same loads | Before | After |
|:--|:--|:--|
| Peak layer stress in the motor mount, bending | baseline | **about 5× lower** |
| Peak layer stress in the posts by the fins, bending | baseline | **about 1.6× lower** |
| Bending stiffness, whole part | baseline | **about 9× higher** |
| Plastic volume, whole part | 32.7 cm³ | 33.1 cm³ |

The simulation compares the two shapes as solid plastic, so it isn't a flight-load rating. The next step is to print the new version, test-fit the motor and test it before launch.
