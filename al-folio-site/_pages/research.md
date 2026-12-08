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
<figcaption>{{ d.caption }}<span>{{ d.ref }}{% unless d.original %} · <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a>{% endunless %}</span></figcaption>{% if d.key %}<div class="publications figure-citation">{% bibliography --query @*[key={{ d.key }}] %}</div>{% endif %}</figure>
</section>
{% if d.id == 'complex' %}
<section class="direction" id="wave-propagation" aria-labelledby="wave-propagation-heading">
<div>
<h3 id="wave-propagation-heading">Wave Propagation in Complex Media</h3>
<p>My doctoral research explored wave propagation in heterogeneous porous media. In a more recent study, we asked how arrays of electrostatic barriers and wells in graphene steer Dirac electron wave packets. The systems are physically different, but the question connects them: how does the geometry of a medium shape the way waves spread and transmit?</p>
<p><a href="https://doi.org/10.1103/b5bd-z893">Geometry-controlled electron wave-packet transmission in graphene ↗</a></p>
</div>
<figure><a href="{{ '/assets/img/research/graphene.webp' | relative_url }}"><img src="{{ '/assets/img/research/graphene.webp' | relative_url }}" alt="Three arrays of electrostatic barriers and wells in graphene, with opposing propagation arrows." loading="lazy"></a>
<figcaption>Square, staggered and triangular arrays of electrostatic barriers and wells. Published schematic, not a simulated wave-packet density.<span>Rakhimov et al. · Phys. Rev. B 114, 245412 (2026) · Fig. 1 · extracted and resized · <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a></span></figcaption><div class="publications figure-citation">{% bibliography --query @*[key=vaez2026_245412] %}</div></figure>
</section>
{% endif %}
{% endfor %}
<section class="info-panel"><p class="eyebrow">ACROSS ALL FOUR DIRECTIONS</p><h2>Methods</h2><p>We use first-principles calculations to establish physical baselines, molecular dynamics to follow motion and rearrangement, and statistical and continuum models to explain collective behavior. Machine learning supports search and screening; AI-assisted methods complement, rather than replace, physical validation.</p></section>
