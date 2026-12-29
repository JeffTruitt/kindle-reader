---
layout: section
title: Console Sprint Planning
section: daily-reports/console-sprint-planning
description: Daily Explorer and Console sprint and team status from Linear, every weekday.
---

{% assign dated = site.pages | where: "section", page.section | where: "type", "dated" | sort: "date" | reverse %}
{% assign evergreen = site.pages | where: "section", page.section | where: "type", "evergreen" | sort: "title" %}

{% if dated.size > 0 %}
{% assign latest = dated | first %}
<a class="section-link" href="{{ site.baseurl }}{{ latest.url }}">Latest: {{ latest.date | date: "%Y-%m-%d" }} — {{ latest.title }}</a>
{% endif %}

<h2>Evergreen</h2>
{% if evergreen.size == 0 %}
<p>No evergreen pages yet.</p>
{% else %}
{% for p in evergreen %}
<a class="section-link" href="{{ site.baseurl }}{{ p.url }}">{{ p.title }}</a>
{% endfor %}
{% endif %}

<h2>Archive</h2>
{% assign archive_limit = 30 %}
{% if dated.size == 0 %}
<p>No dated articles yet.</p>
{% else %}
{% for p in dated limit: archive_limit %}
<a class="section-link" href="{{ site.baseurl }}{{ p.url }}">{{ p.date | date: "%Y-%m-%d" }} — {{ p.title }}</a>
{% endfor %}
{% if dated.size > archive_limit %}
<a class="section-link" href="{{ site.baseurl }}/{{ page.section }}/archive/">Full archive ({{ dated.size }} articles)</a>
{% endif %}
{% endif %}
