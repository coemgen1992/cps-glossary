---
title: Variant
term: Variant
permalink: /terms/variant/
order: 13
dimension: System evolution
status: validated
glossary_version: 1.0.0
definition: A variant is one specific configuration of a parameterized CPS or of one model of it. Multiple variants may factor into a single version of a CPS.
origin: Adapted from the project glossary of the CRC 1608 Convide.
sources:
- label: Project glossary of the DFG CRC 1608 Convide, see R. Reussner et al., Consistency in the View-Based Development of Cyber-Physical Systems (Convide), MODELS-C 2023
  url: https://doi.org/10.1109/MODELS-C59198.2023.00026
- label: R. H. Reussner et al., Consistency management in model-driven engineering for cyber-physical systems. Towards agile design methods, Software and Systems Modeling 25(4), 2026, pp. 961-985
  url: https://doi.org/10.1007/s10270-026-01390-w
examples:
- A set of connected brake systems that differ in their spatial dimensions but share the same architecture, the same functionality, and the same software releases
- A set of similar connected brake systems that differ in their software configuration, for example because different versions of the control software are deployed at the same time
related:
- slug: version
  title: Version
  relation: Multiple variants may factor into a single version of a CPS.
discussion: []
standards:
- short: ISO 24765
  source: ISO/IEC/IEEE 24765:2017, Systems and software engineering, Vocabulary
  relation: different scope
  note: ISO 24765 understands a variant as an alternative that realizes a variation point in a product line or as a program version that results from software diversity. This definition describes one configuration of a parameterized CPS.
- short: CRC
  source: Project glossary of the CRC 1608 Convide (Reussner et al., MODELS-C 2023, and Reussner et al., SoSyM 2026)
  relation: adapted
  note: The definition adapts the project glossary of the CRC.
excerpt: A variant is one specific configuration of a parameterized CPS or of one model of it. Multiple variants may factor into a single version of a CPS.
survey:
  n: 19
  mean: '3.95'
  agreement: 84
  mean_computing: '3.92'
  mean_engineering: '4.00'
  answers:
  - label: Strongly agree
    count: 2
    css: a4
  - label: Agree
    count: 14
    css: a3
  - label: Neutral
    count: 3
    css: a2
  - label: Disagree
    count: 0
    css: a1
  - label: Strongly disagree
    count: 0
    css: a0
  - label: Prefer not to answer
    count: 0
    css: a5
---
