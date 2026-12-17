---
title: Update
term: Update
permalink: /terms/update/
order: 15
dimension: System evolution
status: contested
glossary_version: 1.0.0
definition: An update is a change to a system that influences the system software. It changes existing parts of the system but does not require a change in the validation process.
origin: Combines the CRC 1608 Convide glossary with the KaSPro glossary.
sources:
- label: Project glossary of the DFG CRC 1608 Convide, see R. Reussner et al., Consistency in the View-Based Development of Cyber-Physical Systems (Convide), MODELS-C 2023
  url: https://doi.org/10.1109/MODELS-C59198.2023.00026
- label: R. H. Reussner et al., Consistency management in model-driven engineering for cyber-physical systems. Towards agile design methods, Software and Systems Modeling 25(4), 2026, pp. 961-985
  url: https://doi.org/10.1007/s10270-026-01390-w
- label: Glossary of the Karlsruhe School of Product Engineering (KaSPro)
  url: https://www.ipek.kit.edu/11022.php
examples:
- A bug fix
related:
- slug: upgrade
  title: Upgrade
  relation: Both an update and an upgrade are changes to a system.
- slug: validation
  title: Validation
  relation: An update does not require a change in the validation process.
- slug: release
  title: Release
  relation: A release may include updates.
discussion:
- Respondents questioned both distinguishing criteria. Software changes may add functions and require new regression tests, so an update may well change the validation process.
- In software engineering, update is often the general term that includes feature additions and over-the-air updates.
standards:
- short: UN R156
  source: UN Regulation No. 156, Software update and software update management system (UNECE, 2021)
  relation: different scope
  note: UN R156 regulates software updates of vehicles but does not distinguish an update from an upgrade.
- short: KaSPro
  source: Glossary of the Karlsruhe School of Product Engineering (KaSPro)
  relation: adapted
  note: The definition combines KaSPro with the CRC glossary. ISO 24765 has no counterpart.
- short: CRC
  source: Project glossary of the CRC 1608 Convide (Reussner et al., MODELS-C 2023, and Reussner et al., SoSyM 2026)
  relation: adapted
  note: The definition combines the CRC glossary with KaSPro.
excerpt: An update is a change to a system that influences the system software. It changes existing parts of the system but does not require a change in the validation process.
survey:
  n: 19
  mean: '3.21'
  agreement: 42
  mean_computing: '3.00'
  mean_engineering: '3.67'
  answers:
  - label: Strongly agree
    count: 1
    css: a4
  - label: Agree
    count: 7
    css: a3
  - label: Neutral
    count: 7
    css: a2
  - label: Disagree
    count: 3
    css: a1
  - label: Strongly disagree
    count: 1
    css: a0
  - label: Prefer not to answer
    count: 0
    css: a5
---
