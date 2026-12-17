---
title: "Glossary"
permalink: /glossary/
sidebar:
  nav: "terms"
---

The harmonized terminology contains {{ site.terms | size }} terms.
Three of them are foundational concepts that the CRC 1608 Convide had already agreed upon.
The other 14 terms were consolidated from the sources of the involved disciplines and validated in a survey among 19 researchers.
Most definitions combine or adapt sources from several disciplines, and 12 of the 14 validated definitions found clear majority support.
The terms marked as contested are where the disciplines still disagree, and their discussion is especially welcome.

The definitions in this glossary are a proposal and not a fixed standard. They remain open to negotiation, and we want the community to discuss, challenge, and refine them. Within the CRC 1608 Convide, the definitions already work well in daily collaboration across disciplines. You are welcome to [contribute]({{ '/contribute/' | relative_url }}).

{% assign sorted = site.terms | sort: "order" %}
{% assign groups = sorted | group_by: "dimension" %}
{% for g in groups %}
## {{ g.name }}

<table class="glossary-table">
  <thead>
    <tr><th>Term</th><th>Definition</th><th>Agreement</th></tr>
  </thead>
  <tbody>
  {% for t in g.items %}
    <tr>
      <td><a href="{{ t.url | relative_url }}">{{ t.title }}</a>{% if t.status == "contested" %}<br><span class="term-badge term-badge--contested">contested</span>{% endif %}</td>
      <td>{{ t.definition }}</td>
      <td class="num">{% if t.survey %}{{ t.survey.agreement }}%<br><small>n = {{ t.survey.n }}</small>{% else %}<small>not surveyed</small>{% endif %}</td>
    </tr>
  {% endfor %}
  </tbody>
</table>
{% endfor %}

## Relation to standards and glossaries

No single standard covers the harmonized terminology.
Only scenario and test case adopt the wording of ISO 24765, and the terms that describe the evolution of a CPS have no counterpart in the standards or one with a different scope.
The symbols mark whether a definition adopts (<span class="dot dot--adopted"></span>), adapts or extends (<span class="dot dot--adapted"></span>), or only relates to (<span class="dot dot--different-scope"></span>) a source, and each term page explains the differences.

{% assign cols = "ISO 24765,ISO 15288,ISO 34503,UN R156,KaSPro,CRC,VVM" | split: "," %}
<table class="standards-matrix">
  <thead><tr><th>Term</th>{% for c in cols %}<th>{{ c }}</th>{% endfor %}</tr></thead>
  <tbody>
  {% for t in sorted %}{% if t.survey %}
    <tr>
      <td><a href="{{ t.url | relative_url }}">{{ t.title }}</a></td>
      {% for c in cols %}{% assign hit = t.standards | where: "short", c | first %}<td>{% if hit %}<span class="dot dot--{{ hit.relation | slugify }}" title="{{ hit.relation }}"></span>{% endif %}</td>{% endfor %}
    </tr>
  {% endif %}{% endfor %}
  </tbody>
</table>

ISO 24765 stands for ISO/IEC/IEEE 24765:2017, ISO 15288 for ISO/IEC/IEEE 15288:2023, ISO 34503 for ISO 34503:2023, and UN R156 for UN Regulation No. 156 on software updates.
KaSPro is the glossary of the Karlsruhe School of Product Engineering, CRC stands for the project glossary of the CRC 1608 Convide, and VVM is the PEGASUS VVM glossary.
None of the terms that describe the evolution of a CPS could be taken from the international vocabulary, whose definitions focus on software configuration items and do not cover hardware or socio-technical aspects.

## Relations stated in the definitions

Some definitions refer to other terms of the glossary.
Over its life cycle, a system generation consists of multiple versions, and it comprises the CPS itself.
Over its life cycle, a version consists of multiple variants.
A release is the version of a CPS published to market, and it may include updates or upgrades.
Both an update and an upgrade are changes to a system, but only an upgrade requires a change in the validation process.
Verification ensures that the product is being built right, whereas validation ensures that the right product is being built.
A test case may be used to verify compliance with a specific requirement.
The glossary lists only these relations, because they are part of the agreed definitions.
Further relations between the terms are open for discussion.
