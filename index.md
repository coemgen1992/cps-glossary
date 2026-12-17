---
layout: splash
permalink: /
title: "CPS Engineering Glossary"
header:
  overlay_color: "#2f6fa7"
  actions:
    - label: "Browse the glossary"
      url: "/glossary/"
    - label: "Propose a term"
      url: "/contribute/"
excerpt: "A harmonized development terminology for cyber-physical systems, built across mechanical engineering, electrical engineering, and computer science."
feature_row:
  - title: "17 terms"
    excerpt: "The harmonized terminology starts with three foundational concepts and 14 consolidated definitions in four dimensions. These are engineering activities, the operating environment, system evolution, and engineering artifacts."
    url: "/glossary/"
    btn_label: "Read the terms"
    btn_class: "btn--primary"
  - title: "Validated across disciplines"
    excerpt: "Seven experts rated candidate definitions from the sources of all involved disciplines. After consolidation, 19 researchers rated the definitions in a survey, and 73% of all ratings agreed."
    url: "/about/"
    btn_label: "Learn about the method"
    btn_class: "btn--primary"
  - title: "Open for discussion"
    excerpt: "Every definition is open for discussion. You can propose a new term or refine an existing definition through a GitHub issue, and accepted changes lead to a new versioned release."
    url: "/contribute/"
    btn_label: "Contribute"
    btn_class: "btn--primary"
---

Engineers who build cyber-physical systems (CPS) come from different disciplines, and they often use the same words with different meanings.
A mechanical engineer and a software engineer may both talk about an *upgrade*, a *version*, or *validation* and still mean different things.
Such misunderstandings lead to inconsistent artifacts and, in the end, to failed integration.

This glossary collects development terms whose meaning differs between disciplines and gives each of them a consolidated definition. Together, these definitions form a harmonized terminology for the development of cyber-physical systems.
It was developed in the Collaborative Research Center (CRC) 1608 Convide, where researchers from mechanical engineering, electrical engineering, and computer science work on the consistent view-based development of cyber-physical systems.
We publish it so that other projects can use it, and so that the community can extend it and challenge its definitions.

**The definitions are a proposal.** They remain open to negotiation and are not meant to be adopted without discussion. Within the CRC 1608 Convide, they already work well in daily collaboration between mechanical engineers, electrical engineers, and computer scientists. Whether they also work for other projects, disciplines, and industrial practice is a question that only the community can answer.

{% include feature_row %}

The current release is version {{ site.glossary_version }} from {{ site.glossary_released }}.
The glossary is also available as a machine-readable [SKOS vocabulary]({{ '/glossary.ttl' | relative_url }}) and as [JSON]({{ '/glossary.json' | relative_url }}).

<small>This work was funded by the Deutsche Forschungsgemeinschaft (DFG, German Research Foundation), CRC 1608, project number 501798263.</small>
