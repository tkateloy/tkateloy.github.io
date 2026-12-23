---
title: "Rocket Propulsion Lab at UCSD - Project Daedalus"
excerpt: "Avionics lead and structures member on Team Centauri, building a G-class rocket with barometric recovery deployment"
context: "UCSD Rocket Propulsion Laboratory, Fall 2026 – Present"
collection: portfolio
share: false
comments: false
---

At UC San Diego's Rocket Propulsion Laboratory (RPL), I'm on **Project Daedalus** with **Team Centauri**, a 4–6 person team designing and building a G-class model rocket, flying an **AeroTech G80T-7** motor, for a **Spring 2027 launch**. My main focus is avionics, and I'm also part of the structures group. After Daedalus, I plan to move on to **Project Phoenix**.

Avionics
======
I'm building the avionics that tell the rocket when to deploy its recovery system. An **Arduino Nano** reads a **barometer** to calculate the rocket's altitude during flight and triggers the recovery system at the right point.

I also plan to use the same sensor data to **log kinematic data** during the flight, then retrieve and analyze it after recovery.

Structures
======
- **Fin can & motor mount:** Designed the fin can and motor mount for the rocket.
- **Nose cone generator:** Wrote a MATLAB script that generates spline profiles for custom **Von Kármán (or any Haack series) nose cones**. It exports the profiles as CSV files that import straight into Fusion for modeling.

Fin Can Redesign
======
The fin can holds the 29 mm motor inside the 38 mm body tube, and the fins are part of the same print. In the first version, the upper section was cut into slanted slats to save weight, but it gave up **too much strength**.

<img src="/images/fin-can-before.jpg" alt="Before: fin can with a slanted-slat upper section" width="32%"> <img src="/images/fin-can-after.jpg" alt="After: fin can with a thin ribbed tube as the upper section" width="32%"> <img src="/images/fin-can-cutaway.jpg" alt="Cutaway of the redesigned fin can" width="32%">

_Left to right: before, after, and a cutaway of the new version._

**Why it was weak**

- The 15 slats were each only about 9 mm² and ran 60 mm with nothing connecting them.
- They all leaned the same way, so the section twisted easily.
- It prints upright in PETG, so bending pulled directly on the bonds between layers.

**What changed**

- A closed **0.9 mm tube wall** replaces the slats and prints as solid perimeters.
- **Six straight ribs** reach the body tube, with three of them in line with the fins.
- **45° cones** spread the load into the rings at each end and print without bridging.

| Simulated under the same loads | Before | After |
|:--|:--|:--|
| Peak layer stress in the upper section, bending | baseline | **about 5× lower** |
| Bending stiffness, whole part | baseline | **about 10× higher** |
| Plastic volume | 32.7 cm³ | 33.4 cm³ |

The simulation compares the two shapes as solid plastic, so it isn't a flight-load rating. The next step is to print and test the new version.

Results
======
_Coming after launch: photos, flight data and lessons learned._
