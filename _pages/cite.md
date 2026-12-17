---
title: "Cite the glossary"
permalink: /cite/
---

If you use the glossary or its definitions in your work, please cite the article that introduces it.

> K. Feichtinger, T. A. Voelk, V. A. Lüntzel, L. Gesmann, F. Urbano, M. Beck, E. Sax, T. Düser, A. Albers, and R. Reussner. "{{ site.paper.title }}." {{ site.paper.venue }}.{% if site.paper.doi != "" %} DOI [{{ site.paper.doi }}](https://doi.org/{{ site.paper.doi }}).{% endif %}

## BibTeX

The first entry cites the article, and the second entry cites the version of the glossary that you used. Please update the year and add the DOI once the article is published.

{% assign lb = "{" %}{% assign rb = "}" %}

<div class="language-bibtex highlighter-rouge"><div class="highlight"><pre class="highlight" id="bibtex-entry"><code>@article{{ lb }}feichtinger2026harmonizing,
  author  = {{ lb }}Feichtinger, Kevin and Voelk, Thomas A. and L{\"u}ntzel, Vitus A. and Gesmann, Lars and Urbano, Francesco and Beck, Maximilian and Sax, Eric and D{\"u}ser, Tobias and Albers, Albert and Reussner, Ralf{{ rb }},
  title   = {{ lb }}{{ site.paper.title }}{{ rb }},
  journal = {{ lb }}IEEE Access{{ rb }},
  year    = {{ lb }}2026{{ rb }},{% if site.paper.doi != "" %}
  doi     = {{ lb }}{{ site.paper.doi }}{{ rb }},{% else %}
  note    = {{ lb }}{{ site.paper.venue }}{{ rb }},{% endif %}
{{ rb }}

@misc{{ lb }}cpsglossary,
  title   = {{ lb }}{{ site.title }}, Version {{ site.glossary_version }}{{ rb }},
  author  = {{ lb }}Feichtinger, Kevin and others{{ rb }},
  year    = {{ lb }}{{ site.glossary_released | slice: 0, 4 }}{{ rb }},
  url     = {{ lb }}{{ '/' | absolute_url }}{{ rb }}
{{ rb }}</code></pre></div></div>

<button class="btn btn--primary" type="button" onclick="navigator.clipboard.writeText(document.getElementById('bibtex-entry').innerText).then(() => { this.textContent = 'Copied'; setTimeout(() => { this.textContent = 'Copy BibTeX'; }, 2000); })">Copy BibTeX</button>

Please also state the version of the glossary that you refer to, so that readers can find the exact wording of a definition even after it has been refined.
The current version is {{ site.glossary_version }}, released on {{ site.glossary_released }}.
Every release is tagged in the [repository](https://github.com/{{ site.repository }}/releases), and the file `CITATION.cff` in the repository contains the citation metadata.

## Machine-readable formats

The glossary is available as a [SKOS vocabulary in Turtle]({{ '/glossary.ttl' | relative_url }}) and as [JSON]({{ '/glossary.json' | relative_url }}).
Tools and models can link to each term through the address of its page, for example [{{ '/terms/version/' | absolute_url }}]({{ '/terms/version/' | relative_url }}).
