---
layout: section
title: Console Sprint Planning — Full archive
section: daily-reports/console-sprint-planning
archive: true
description: All Console Sprint Planning reports, newest first.
---

{% assign dated = site.pages | where: "section", page.section | where: "type", "dated" | sort: "date" | reverse %}

{% if dated.size == 0 %}
<p>No dated articles yet.</p>
{% else %}
{% for p in dated %}
<a class="section-link" href="{{ site.baseurl }}{{ p.url }}">{{ p.date | date: "%Y-%m-%d" }} — {{ p.title }}</a>
{% endfor %}
{% endif %}
