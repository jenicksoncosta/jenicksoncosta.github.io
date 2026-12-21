---
title: "Home"
layout: homelay
permalink: /
---

<h1 class="home-hero">{{ site.name }}</h1>
<p class="home-hero-sub">{{ site.title }}, {{ site.institution }}</p>

<div class="chip-container" markdown="0">
<a href="{{ '/research' | relative_url }}" class="chip">Forest Ecophysiology</a>
<a href="{{ '/research' | relative_url }}" class="chip">Plant Water Relations</a>
<a href="{{ '/research' | relative_url }}" class="chip">Xylem Hydraulics</a>
<a href="{{ '/research' | relative_url }}" class="chip">Drought Responses</a>
<a href="{{ '/research' | relative_url }}" class="chip">Ecosystem Multifunctionality</a>
<a href="{{ '/research' | relative_url }}" class="chip">Tropical Forest Restoration</a>
</div>

I am a forest ecophysiologist and ecologist pursuing a Ph.D. in Forest Resources at the University of São Paulo (ESALQ/USP), with a 12-month visiting research fellowship at CIRAD in Montpellier, France. My work investigates plant water relations, xylem hydraulics, drought responses, and how tree diversity and functional traits shape ecosystem multifunctionality in tropical forest restoration. I combine field experiments, multi-site data syntheses, and quantitative modeling in R

<div class="callout callout-success" markdown="0">
<div class="callout-title">{% include icon.html name="award" class="callout-icon" %} Nobel Prize in Physics, 1965</div>
<p>Awarded the Nobel Prize jointly with Julian Schwinger and Shin'ichiro Tomonaga for fundamental work in quantum electrodynamics, with deep-ploughing consequences for the physics of elementary particles.</p>
</div>

<div class="banner-frame" markdown="0">
<img src="{{ '/images/banner.webp' | relative_url }}" alt="Feynman diagrams" width="1400" height="449" loading="lazy">
<div class="banner-caption">Drivers of global forest multifunctionality. Costa J.R.S., <em>Forest Ecosystem Multifunctionality: A Systematic Review of Measures and Drivers. Curr. For. Rep.</em> (2026)</div>
</div>

{% capture selected %}{% bibliography --query @*[selected=true] %}{% endcapture %}
{% if selected contains "pub-entry" %}
## Selected publications

<div class="section-card selected-pubs" markdown="0">
{{ selected }}
<p style="margin: var(--space-4) 0 0;"><a href="{{ '/publications' | relative_url }}">All publications &rarr;</a></p>
</div>
{% endif %}

## About me

I am a forest ecophysiologist and ecologist pursuing a Ph.D. in Forest Resources at the University of São Paulo (ESALQ/USP), with a 12-month visiting research fellowship at CIRAD in Montpellier, France. My work investigates plant water relations, xylem hydraulics, drought responses, and how tree diversity and functional traits shape ecosystem multifunctionality in tropical forest restoration. I combine field experiments, multi-site data syntheses, and quantitative modeling in R
