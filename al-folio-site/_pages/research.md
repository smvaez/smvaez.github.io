---
layout: academic
title: "Research"
permalink: /research/
nav: true
nav_order: 1
description: "How geometry, interfaces and disorder govern materials and collective behavior."
---


{% for d in site.data.directions %}
<section class="direction" id="{{ d.id }}">
<div><p class="eyebrow">DIRECTION 0{{ forloop.index }}</p><h2>{{ d.title }}</h2><h3>{{ d.question }}</h3><p>{{ d.body }}</p><p><a href="https://doi.org/{{ d.related }}">{{ d.related_label }} ↗</a></p></div>
<figure><a href="{{ '/assets/img/research/' | append: d.image | relative_url }}"><img src="{{ '/assets/img/research/' | append: d.image | relative_url }}" alt="{{ d.alt }}" loading="lazy"></a>
<figcaption>{{ d.caption }}<span>{{ d.ref }} · <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a></span></figcaption><div class="publications figure-citation">{% bibliography --query @*[key={{ d.key }}] %}</div></figure>
</section>
{% endfor %}
<section class="info-panel"><p class="eyebrow">ACROSS ALL FOUR DIRECTIONS</p><h2>Methods</h2><p>We use first-principles calculations to establish physical baselines, molecular dynamics to follow motion and rearrangement, and statistical and continuum models to explain collective behavior. Machine learning supports search and screening; AI-assisted methods complement, rather than replace, physical validation.</p></section>
