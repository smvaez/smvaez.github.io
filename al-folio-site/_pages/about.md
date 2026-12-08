---
layout: academic
title: Home
permalink: /
description: Computational physics, materials science and statistical physics at the University of Tehran.
---

<section class="hero">
<div class="wrap hero-inner">
<div class="hero-copy">
<p class="eyebrow"><span class="dot"></span> UNIVERSITY OF TEHRAN · DEPARTMENT OF PHYSICS</p>
<h1>S. Mehdi<br>Vaez Allaei</h1>
<p class="identity">Associate Professor of Physics, University of Tehran<br>Resident Researcher, School of Quantum Physics and Matter, Institute for Research in Fundamental Sciences (IPM)</p>
<p class="lede">A central focus of our group is nanoscale heat transport: how phonons carry heat and how interfaces, defects and geometry reshape heat flow. We also study how materials respond to stress and how collective patterns form, using atomistic simulations, first-principles calculations and statistical physics.</p>
<p>I earned my PhD in condensed matter physics at the Institute for Advanced Studies in Basic Sciences (IASBS), studying wave propagation in heterogeneous porous media. I was an ICTP Regular Associate from 2015 to 2021.</p>
<div class="actions"><a class="button" href="#directions">Explore the research <span aria-hidden="true">↓</span></a><a href="https://orcid.org/0000-0002-4713-3818">ORCID</a><a href="https://profile.ut.ac.ir/en/~smvaez/">Contact via University of Tehran</a><a href="https://scholar.google.com/citations?user=ZN7VZN3-O-UC&amp;hl=en">Google Scholar</a></div>
</div>
<aside class="methods" aria-label="Methods used across the research group">
<p class="eyebrow">CROSS-CUTTING METHODS</p>
<h2>From atomistic models to collective behavior.</h2>
<ul><li>Physical and statistical modeling</li><li>Molecular dynamics and first-principles calculations</li><li>Machine learning and AI-assisted research</li></ul>
</aside>
</div>
</section>
<section class="wrap intro" id="directions" aria-labelledby="directions-heading">
<p class="eyebrow">RESEARCH PORTFOLIO</p>
<h2 id="directions-heading">Four scientific directions</h2>
<p class="section-note">Each direction starts with a physical question and an illustration.</p>
<div class="cards">
{% for d in site.data.directions %}
<article class="card {{ d.id }}">
  <a class="card-visual" href="{{ '/research/' | relative_url }}#{{ d.id }}" aria-label="Explore {{ d.title }}"><img src="{{ '/assets/img/research/' | append: d.image | relative_url }}" alt="{{ d.alt }}"></a>
  <div class="card-body"><p class="eyebrow muted">0{{ forloop.index }}</p><h3><a href="{{ '/research/' | relative_url }}#{{ d.id }}">{{ d.title }}</a></h3><p>{{ d.question }}</p><p class="mini">{{ d.ref }}{% unless d.original %} · <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a>{% endunless %}</p></div>
</article>
{% endfor %}
</div>
</section>
<section class="wrap excerpts">
<div class="eyebrow">SELECTED PUBLICATIONS</div>
<h2>Recent papers</h2>
<div class="publications">{% bibliography --query @*[selected=true] %}</div>
<a class="plain-link" href="{{ '/publications/' | relative_url }}">See all selected publications →</a>
</section>

<section class="wrap excerpts" id="international-activities" aria-labelledby="international-heading">
<h2 id="international-heading">International Activities</h2>
<p>I served on the International Advisory Board for Dynamics Days Central Asia and Caucasus (DDCAC) in <a href="https://ddcac8.las.uz/organizers.shtml">Bukhara (2023)</a> and <a href="https://physics-congress.kz/dynamics_days">Astana (2026)</a>. The Bukhara programme lists my invited talk, <a href="https://ddcac8.las.uz/program.shtml">“Anisotropic Nanoscale Heat Transport.”</a></p>
</section>
