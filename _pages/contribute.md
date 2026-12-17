---
title: "Contribute"
permalink: /contribute/
toc: true
toc_label: "On this page"
---

A single research center cannot settle the meaning of development terms in cyber-physical systems engineering alone.
The contested terms in particular show that the discussion needs more disciplines, more application domains, and practitioners from industry.
We therefore invite researchers and practitioners to propose new terms and to refine the existing definitions.

All definitions in this glossary are a proposal that remains open to negotiation, including the well-accepted ones.
They work well within the CRC 1608 Convide, but we want to find out together whether they also work for other projects, disciplines, and industrial practice.
Your proposal does not have to start from a contested term. Any definition can be discussed.

## Ways to contribute

<p>
  <a class="btn btn--primary btn--large" href="https://github.com/{{ site.repository }}/issues/new?template=propose-term.yml">Propose a new term</a>
  <a class="btn btn--primary btn--large" href="https://github.com/{{ site.repository }}/issues/new?template=refine-definition.yml">Refine a definition</a>
  <a class="btn btn--inverse btn--large" href="https://github.com/{{ site.repository }}/issues">Join a discussion</a>
</p>

You can **propose a new term** that is understood differently across the disciplines involved in cyber-physical systems engineering.
You can **refine a definition** by suggesting a different wording, an additional example, a better source, or a comment from the perspective of your discipline.
You can also **join an existing discussion** and say whether a proposal matches the way your discipline uses the term.

You need a free GitHub account to open or comment on an issue.
If you prefer not to use GitHub, you can send your proposal to the maintainers, who will post it on your behalf.

## What a good proposal contains

Each proposal should state its source and the discipline of the proposer, so that the origin of each definition remains transparent.
A good definition names the term, states its next more general concept, and delimits the term from related terms.
It should follow established vocabularies such as ISO/IEC/IEEE 24765 or VDI guidelines where possible, and it should explain where and why it deviates from them.
An example from practice helps others understand what the definition includes and what it excludes.

## How proposals are decided

The glossary follows the same process that was used to derive it.

1. A proposal is opened as an issue with one of the templates.
2. Everyone can comment on it. Comments that describe how a discipline or an application domain uses the term are especially valuable.
3. Maintainers from at least two different disciplines review each proposal. This rule ensures that no single discipline imposes its view on the others.
4. Proposals that remain contested are collected and rated in recurring surveys, similar to the original validation survey.
5. Accepted changes are merged and published as a new, versioned release of the glossary, so that projects and papers can refer to a stable version.

## Starting points

The terms with the lowest agreement in the validation survey are the first open questions.
These are [update]({{ '/terms/update/' | relative_url }}), [upgrade]({{ '/terms/upgrade/' | relative_url }}), [system generation]({{ '/terms/system-generation/' | relative_url }}), and [scenario]({{ '/terms/scenario/' | relative_url }}).
Their pages list the points that respondents raised in the survey.
The definitions of [verification]({{ '/terms/verification/' | relative_url }}) and [validation]({{ '/terms/validation/' | relative_url }}) still lack examples.

Projects that adopt the glossary can extend it with their own terms.
We encourage them to report their extensions and their experiences back, so that the glossary can grow beyond a single research center.

## Code of conduct

Please argue about definitions and not about people.
Every discipline has good reasons for its vocabulary, and the aim of the discussion is to understand these reasons and to find wording that works across disciplines.
