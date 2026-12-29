---
layout: section
title: ILST Sprint Planning — Full archive
section: daily-reports/ilst-sprint-planning
archive: true
description: All ILST Sprint Planning reports, newest first.
---

{% assign dated = site.pages | where: "section", page.section | where: "type", "dated" | sort: "date" | reverse %}

{% if dated.size == 0 %}
<p>No dated articles yet.</p>
{% else %}
{% for p in dated %}
<a class="section-link" href="{{ site.baseurl }}{{ p.url }}">{{ p.date | date: "%Y-%m-%d" }} — {{ p.title }}</a>
{% endfor %}
{% endif %}
