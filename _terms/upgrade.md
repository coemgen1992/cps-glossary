---
title: Upgrade
term: Upgrade
permalink: /terms/upgrade/
order: 16
dimension: System evolution
status: contested
glossary_version: 1.0.0
definition: An upgrade is a user-facing change to a system that influences the system hardware. It adds new functions and therefore requires a change in the validation process, such as new tests.
origin: Taken from the KaSPro glossary and the model of upgrades in System Generation Engineering (SGE).
sources:
- label: Glossary of the Karlsruhe School of Product Engineering (KaSPro)
  url: https://www.ipek.kit.edu/11022.php
- label: A. Albers et al., Upgradeable Mechatronic Systems. Definition and Model of Upgrades in the Context of the Model of SGE, FISITA World Congress 2023
  url: https://doi.org/10.46720/fwc2023-sel-009
examples:
- The introduction of new customer features to an existing system
related:
- slug: update
  title: Update
  relation: Both an update and an upgrade are changes to a system.
- slug: validation
  title: Validation
  relation: An upgrade requires a change in the validation process.
- slug: release
  title: Release
  relation: A release may include upgrades.
discussion:
- A hardware change may leave the software untouched, and switching a framework version without user-visible changes may also be called an upgrade. The hardware and software criterion therefore breaks down in both directions.
standards:
- short: UN R156
  source: UN Regulation No. 156, Software update and software update management system (UNECE, 2021)
  relation: different scope
  note: UN R156 regulates software updates of vehicles but does not distinguish an update from an upgrade.
- short: KaSPro
  source: Glossary of the Karlsruhe School of Product Engineering (KaSPro)
  relation: adopted
  note: The definition is taken from KaSPro and the model of upgrades in System Generation Engineering. ISO 24765 has no counterpart.
excerpt: An upgrade is a user-facing change to a system that influences the system hardware. It adds new functions and therefore requires a change in the validation process, such as new tests.
survey:
  n: 19
  mean: '3.47'
  agreement: 53
  mean_computing: '3.38'
  mean_engineering: '3.67'
  answers:
  - label: Strongly agree
    count: 3
    css: a4
  - label: Agree
    count: 7
    css: a3
  - label: Neutral
    count: 5
    css: a2
  - label: Disagree
    count: 4
    css: a1
  - label: Strongly disagree
    count: 0
    css: a0
  - label: Prefer not to answer
    count: 0
    css: a5
---
