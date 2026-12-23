---
title: "Rocket Propulsion Lab at UCSD - Project Daedalus"
excerpt: "Avionics lead and structures member on Team Centauri, building a G-class rocket with barometric recovery deployment"
context: "UCSD Rocket Propulsion Laboratory, Fall 2026 – Present"
collection: portfolio
listing_image: /images/daedalus-rocket.jpg
listing_video: /images/daedalus-rocket.mp4
listing_image_alt: "Animation of the rocket's fin can, body tube and nose cone sliding together, then the rocket spinning and flying off to the right"
share: false
comments: false
---

At UC San Diego's Rocket Propulsion Laboratory (RPL), I'm on **Project Daedalus** with **Team Centauri**, a 4–6 person team designing and building a G-class model rocket, flying an **AeroTech G80T-7** motor, for a **Spring 2027 launch**. My main responsibility is avionics, but I play a key role in the structures portion. After Daedalus, I plan to move on to **Project Phoenix**.

Avionics
======
I'm building the avionics that tell the rocket when to deploy its recovery system. An **Arduino Nano** reads a **barometer** to calculate the rocket's altitude during flight and triggers the recovery system at the right point.

I also plan to use the same sensor data to **log kinematic data** during the flight, then retrieve and analyze it after recovery.

Structures
======
I'm the original designer of the motor mount and fin can, and I also designed the nose cone:

{% assign subpages = site.pages | where: "parent_url", page.url | sort: "order" %}
<ul class="project-list" style="margin-bottom:2em">
{% for sub in subpages %}<li class="project"><a class="project__link" href="{{ sub.url }}"><span class="project__title" style="display:block">{{ sub.title }}</span><span class="project__summary" style="display:block">{{ sub.excerpt | strip_html }}</span></a></li>
{% endfor %}</ul>

Results
======
_Coming after launch: photos, flight data and lessons learned._
