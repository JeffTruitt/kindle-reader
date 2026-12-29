---
layout: section
title: Daily Reports
description: Reports that publish every weekday. Pick a report.
---

{% assign liq = site.pages | where: "section", "daily-reports/liquidity-news" | where: "type", "dated" | sort: "date" | reverse %}
<a class="section-link" href="{{ site.baseurl }}/daily-reports/liquidity-news/">Daily Liquidity News Report{% if liq.size > 0 %} (latest {{ liq.first.date | date: "%Y-%m-%d" }}){% endif %}</a>
