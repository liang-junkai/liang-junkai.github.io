---
layout: archive
title: "Selected Publications"
permalink: /publications/
author_profile: true
show_avatar: false
description: "Publications and preprints by Junkai Liang on AI security, privacy, hardware security, and zero-knowledge proofs."
---

{% assign preprints = site.data.papers | where: "type", "preprint" %}
{% assign published = site.data.papers | where_exp: "entry", "entry.type != 'preprint'" | group_by: "year" | sort: "name" | reverse %}

<nav class="paper-nav" aria-label="Publication years">
  {% for group in published %}<a href="#year-{{ group.name }}">{{ group.name }}</a>{% endfor %}
  {% if preprints.size > 0 %}<a href="#preprints">Preprints ({{ preprints.size }})</a>{% endif %}
</nav>

{% for group in published %}
<h2 class="paper-year" id="year-{{ group.name }}">{{ group.name }}</h2>
{% include paper-list.html papers=group.items %}
{% endfor %}

{% if preprints.size > 0 %}
<h2 class="paper-year" id="preprints">Preprints</h2>
{% include paper-list.html papers=preprints %}
{% endif %}
