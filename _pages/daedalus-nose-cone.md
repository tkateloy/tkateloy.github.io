---
layout: single
title: "Nose Cone"
excerpt: "A Von Kármán nose cone generated in MATLAB, modeled in Fusion and checked for drag and shock cord strength"
context: "Project Daedalus, UCSD Rocket Propulsion Laboratory"
permalink: /portfolio/1-project-daedalus/nose-cone/
parent_url: /portfolio/1-project-daedalus/
parent_title: "Project Daedalus"
order: 2
author_profile: true
share: false
comments: false
---

The nose cone uses a **Von Kármán profile**, 76 mm long with a 41 mm base. I generated the curve in MATLAB and modeled it in Fusion. Simulation puts its drag at about **1.1 N at Mach 0.7**.

{% assign subpages = site.pages | where: "parent_url", page.url | sort: "order" %}
<ul class="project-list" style="margin-bottom:2em">
{% for sub in subpages %}<li class="project"><a class="project__link" href="{{ sub.url }}"><span class="project__title" style="display:block">{{ sub.title }}</span><span class="project__summary" style="display:block">{{ sub.excerpt | strip_html }}</span></a></li>
{% endfor %}</ul>
