---
layout: default
title: Home
---

<h1>{{ site.title }}</h1>

{% assign all_dated = site.pages | where: "type", "dated" | sort: "date" | reverse %}
{% if all_dated.size > 0 %}
<p class="meta">Last updated: {{ all_dated.first.date | date: "%Y-%m-%d" }}</p>
{% else %}
<p class="meta">Last updated: none yet</p>
{% endif %}

<p>Text-only reading for the Kindle browser. Pick a section:</p>

{% for section in site.data.sections %}
<a class="section-link" href="{{ site.baseurl }}{{ section.path }}">{{ section.title }}</a>
{% endfor %}
