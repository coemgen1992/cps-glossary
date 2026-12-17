---
title: "Cite the glossary"
permalink: /cite/
---

If you use the glossary or its definitions in your work, please cite the article that introduces it.

> K. Feichtinger, T. A. Voelk, V. A. Lüntzel, L. Gesmann, F. Urbano, M. Beck, E. Sax, T. Düser, A. Albers, and R. Reussner. "{{ site.paper.title }}." {{ site.paper.venue }}.{% if site.paper.doi != "" %} DOI [{{ site.paper.doi }}](https://doi.org/{{ site.paper.doi }}).{% endif %}

Please also state the version of the glossary that you refer to, so that readers can find the exact wording of a definition even after it has been refined.
The current version is {{ site.glossary_version }}, released on {{ site.glossary_released }}.
Every release is tagged in the [repository](https://github.com/{{ site.repository }}/releases), and the file `CITATION.cff` in the repository contains the citation metadata.

## Machine-readable formats

The glossary is available as a [SKOS vocabulary in Turtle]({{ '/glossary.ttl' | relative_url }}) and as [JSON]({{ '/glossary.json' | relative_url }}).
Tools and models can link to each term through the address of its page, for example [{{ '/terms/version/' | absolute_url }}]({{ '/terms/version/' | relative_url }}).
