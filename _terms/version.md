---
title: Version
term: Version
permalink: /terms/version/
order: 12
dimension: System evolution
status: validated
glossary_version: 1.0.0
definition: A version is a coherent set of views of a CPS or of one model of it. Together, these views form one instance of a CPS that is ready for deployment. Over its life cycle, one version consists of multiple variants. Versions differ in functionality, underlying infrastructure, removed defects, and other changes.
origin: Adapted from the project glossary of the CRC 1608 Convide.
sources:
- label: Project glossary of the DFG CRC 1608 Convide, see R. Reussner et al., Consistency in the View-Based Development of Cyber-Physical Systems (Convide), MODELS-C 2023
  url: https://doi.org/10.1109/MODELS-C59198.2023.00026
- label: R. H. Reussner et al., Consistency management in model-driven engineering for cyber-physical systems. Towards agile design methods, Software and Systems Modeling 25(4), 2026, pp. 961-985
  url: https://doi.org/10.1007/s10270-026-01390-w
examples:
- The progress of a connected brake system through different software releases, for example for the uploaded control system
- The progress of a connected brake system through the addition or removal of physical functions or components
related:
- slug: system-generation
  title: System generation
  relation: Over its life cycle, a system generation consists of multiple versions.
- slug: variant
  title: Variant
  relation: Over its life cycle, one version consists of multiple variants.
- slug: release
  title: Release
  relation: A release is the version of a CPS published to market.
discussion:
- One respondent proposed to define a version as a fixed state of all artifacts that together define a system.
standards:
- short: ISO 24765
  source: ISO/IEC/IEEE 24765:2017, Systems and software engineering, Vocabulary
  relation: different scope
  note: ISO 24765 defines a version as the initial release or re-release of a software configuration item. This definition applies to the whole CPS and its models and relates versions to variants.
- short: CRC
  source: Project glossary of the CRC 1608 Convide (Reussner et al., MODELS-C 2023, and Reussner et al., SoSyM 2026)
  relation: adapted
  note: The definition adapts the project glossary of the CRC.
excerpt: A version is a coherent set of views of a CPS or of one model of it. Together, these views form one instance of a CPS that is ready for deployment. Over its life cycle, one version consists of multiple variants. Versions differ in functionality, underlying infrastructure, removed defects, and other changes.
survey:
  n: 16
  mean: '3.75'
  agreement: 69
  mean_computing: '3.73'
  mean_engineering: '3.80'
  answers:
  - label: Strongly agree
    count: 3
    css: a4
  - label: Agree
    count: 8
    css: a3
  - label: Neutral
    count: 3
    css: a2
  - label: Disagree
    count: 2
    css: a1
  - label: Strongly disagree
    count: 0
    css: a0
  - label: Prefer not to answer
    count: 3
    css: a5
---
