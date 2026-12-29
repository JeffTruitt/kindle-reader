---
layout: section
title: Daily Reports
description: Reports that publish every weekday. Pick a report.
---

{% assign liq = site.pages | where: "section", "daily-reports/liquidity-news" | where: "type", "dated" | sort: "date" | reverse %}
<a class="section-link" href="{{ site.baseurl }}/daily-reports/liquidity-news/">Daily Liquidity News Report{% if liq.size > 0 %} (latest {{ liq.first.date | date: "%Y-%m-%d" }}){% endif %}</a>

{% assign ilst = site.pages | where: "section", "daily-reports/ilst-sprint-planning" | where: "type", "dated" | sort: "date" | reverse %}
<a class="section-link" href="{{ site.baseurl }}/daily-reports/ilst-sprint-planning/">ILST Sprint Planning{% if ilst.size > 0 %} (latest {{ ilst.first.date | date: "%Y-%m-%d" }}){% endif %}</a>

{% assign con = site.pages | where: "section", "daily-reports/console-sprint-planning" | where: "type", "dated" | sort: "date" | reverse %}
<a class="section-link" href="{{ site.baseurl }}/daily-reports/console-sprint-planning/">Console Sprint Planning{% if con.size > 0 %} (latest {{ con.first.date | date: "%Y-%m-%d" }}){% endif %}</a>
