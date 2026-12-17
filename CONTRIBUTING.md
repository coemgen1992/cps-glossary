# Contributing to the CPS Engineering Glossary

Thank you for helping to build a shared terminology for cyber-physical systems engineering.
The website explains the process for contributors on its [contribution page](https://www.kevin-feichtinger.at/cps-glossary/contribute/).
This file summarizes it and describes how maintainers turn an accepted proposal into a change of the glossary.

The definitions in this glossary are a proposal and not a fixed standard. They remain open to negotiation, and we want the community to discuss, challenge, and refine them. Within the CRC 1608 Convide, the definitions already work well in daily collaboration across disciplines.

## For contributors

1. Open an issue with the template **Propose a new term** or **Refine a definition**.
2. State the source of your proposal and your discipline, so that the origin of each definition remains transparent.
3. Discuss the proposal with others in the issue. Comments that describe how a discipline or an application domain uses the term are especially valuable.

Please open an issue before you open a pull request, because every change of a definition needs a discussion first.

## Review rules

- Maintainers from at least two different disciplines review each proposal. A proposal is accepted when they agree and no open objection remains.
- Proposals that remain contested get the label `contested`. They are collected and rated in a recurring survey, similar to the original validation survey.
- The survey results of a definition belong to its exact wording. When the wording of a validated definition changes, the maintainers move the old results into the discussion section of the term file and mark the definition as not yet validated, until a new survey has rated it.

## How maintainers change the glossary

Each term is one Markdown file in `_terms/`. The file name is the address of the term page, for example `_terms/digital-twin.md` becomes `/terms/digital-twin/`.
The page content comes from the front matter, which has the following fields.

```yaml
---
title: Digital twin            # shown as the page title, with an abbreviation if there is one
term: Digital twin             # the term itself
abbreviation: DT               # optional
permalink: /terms/digital-twin/
order: 18                      # position in the glossary and in the exports
dimension: Engineering artifacts
status: proposed               # foundational, validated, contested, or proposed
definition: A digital twin is ...
origin: Proposed in issue #12 by a contributor from mechanical engineering.
sources:
  - label: Name of a standard or publication
    url: https://doi.org/...   # optional
examples:
  - First example
related:
  - slug: version              # file name of the related term without .md
    title: Version
    relation: A digital twin represents one version of a CPS.  # only relations that the definition states
discussion:
  - Open points that are still being discussed.
excerpt: A digital twin is ...  # same text as the definition, used by the search
# survey: only for definitions that were rated in a survey, see _terms/update.md
---
```

List under `related` only relations that the definition itself states, so that the glossary does not imply relations that nobody has agreed upon.
After you add a term, also add it to the sidebar in `_data/navigation.yml`.
Then add an entry to `CHANGELOG.md`, increase `glossary_version` and `glossary_released` in `_config.yml` and `version` in `CITATION.cff`, and create a GitHub release with the new version tag.
