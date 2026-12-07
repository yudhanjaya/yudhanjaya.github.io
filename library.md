---
title: Library
layout: default
nav_order: 8
permalink: /library/
---

# Library
{: .no_toc }

Works that have truly struck me. Think of a meteorite falling on a moon; there are craters in my mind.

---

## Books

{% include library-grid.html items=site.data.library %}

{%- if site.data.film.size > 0 %}

## Film

{% include library-grid.html items=site.data.film %}
{%- endif %}

{%- if site.data.games.size > 0 %}

## Games

{% include library-grid.html items=site.data.games %}
{%- endif %}
