---
title: "Terms"
permalink: /terms/
sitemap: false
sidebar:
  nav: "terms"
---

{% assign sorted = site.terms | sort: "order" %}
The glossary contains the following {{ sorted | size }} terms. The [glossary page]({{ '/glossary/' | relative_url }}) shows them with their definitions and survey results.

{% for t in sorted %}
- [{{ t.title }}]({{ t.url | relative_url }})
{%- endfor %}
