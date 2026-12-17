# CPS Engineering Glossary

This repository contains an open glossary with a harmonized development terminology for cyber-physical systems (CPS) engineering.
It is published as a GitHub Pages website with the [Minimal Mistakes](https://mmistakes.github.io/minimal-mistakes/) Jekyll theme.

The glossary starts with 17 terms from the DFG Collaborative Research Center (CRC) 1608 Convide.
Three of them are foundational concepts that the CRC had already defined, namely cyber-physical system, consistency, and change.
The other 14 terms were consolidated from expert interviews and validated in a survey among 19 researchers of the CRC.
The terms, the method, and the survey results are described in the article "Harmonizing Development Terminology in Cyber-Physical Systems Engineering".

The definitions in this glossary are a proposal and not a fixed standard. They remain open to negotiation, and we want the community to discuss, challenge, and refine them. Within the CRC 1608 Convide, the definitions already work well in daily collaboration across disciplines.
Everyone is invited to propose new terms and to refine the existing definitions through GitHub issues.
See [CONTRIBUTING.md](CONTRIBUTING.md) for the process.

## Publish the site

You need a GitHub account and git on your computer.
The steps below assume that the repository is called `cps-glossary`.
You can choose any other name, but then you have to use it everywhere below.

### 1. Set your repository name in the configuration

Before the first push, replace the placeholder `OWNER` with your GitHub user name or organization in four files.

- In `_config.yml`, set `url` to `https://OWNER.github.io`, `baseurl` to `/cps-glossary`, `repository` to `OWNER/cps-glossary`, and the GitHub link in the footer.
- In `.github/ISSUE_TEMPLATE/config.yml`, set the link to the contribution page.
- In `CITATION.cff`, set `repository-code` and `url`.
- In `CONTRIBUTING.md`, set the link to the contribution page.

On Linux or macOS, the command `grep -rn OWNER .` lists every place that still contains the placeholder.

If you use a custom domain, set `url` to that domain and leave `baseurl` empty.

### 2. Create the repository on GitHub

1. Open <https://github.com/new>.
2. Enter `cps-glossary` as the repository name and choose **Public**. GitHub Pages for private repositories requires a paid plan.
3. Do not add a README, a license, or a `.gitignore`, because this folder already contains them.
4. Click **Create repository**.

### 3. Push the files

Open a terminal in the unzipped folder and run the following commands.
Replace `OWNER` with your GitHub user name or organization.

```bash
git init
git add .
git commit -m "Initial release of the CPS engineering glossary (v1.0.0)"
git branch -M main
git remote add origin https://github.com/OWNER/cps-glossary.git
git push -u origin main
```

### 4. Enable GitHub Pages

1. On GitHub, open the repository and go to **Settings**, then **Pages**.
2. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
3. Choose the branch `main` and the folder `/ (root)`, and click **Save**.
4. After one or two minutes, the site is available at `https://OWNER.github.io/cps-glossary/`. The **Actions** tab shows the progress of the build.

The site uses `remote_theme`, which GitHub Pages supports without further setup.

### 5. Prepare the discussion

1. Go to **Settings**, then **General**, and make sure that **Issues** is enabled under **Features**.
2. Go to **Issues**, then **Labels**, and create the labels `new-term`, `refine-definition`, `needs-review`, and `contested`. The issue templates assign the first three automatically.
3. Open one issue for each contested term, namely update, upgrade, system generation, and scenario, with the template "Refine a definition". The term pages list the points that respondents raised in the survey, which you can use as a starting point.
4. Create a release with the tag `v1.0.0` under **Releases**, so that papers can refer to a stable version.
5. Optionally, add the website address to the **About** section of the repository.

Once the site is online, replace the placeholder URL `\glossaryurl` in the paper with the address of the site.

## Preview the site locally

You only need this if you want to see changes before you push them.
Install Ruby 3 and Bundler, then run the following commands in this folder.

```bash
bundle install
bundle exec jekyll serve
```

The site is then available at <http://localhost:4000/cps-glossary/>.

## Structure of the repository

| Path | Content |
| --- | --- |
| `_terms/` | One file per term. The front matter holds the definition, examples, origin, sources, related terms, and survey results. |
| `_layouts/term.html` | The layout that renders a term page from its front matter. |
| `_pages/` | The glossary overview and the pages about the method, contributing, and citing. |
| `_data/navigation.yml` | The top navigation and the term sidebar. Add a new term here as well. |
| `index.md` | The home page. |
| `glossary.ttl`, `glossary.json` | Templates that export all terms as a SKOS vocabulary and as JSON. |
| `assets/css/main.scss` | Styles for the definition box, the badges, and the survey bars. |
| `.github/ISSUE_TEMPLATE/` | The issue forms "Propose a new term" and "Refine a definition". |
| `CHANGELOG.md`, `CITATION.cff` | Release notes and citation metadata. |

## License

The content of the glossary is licensed under CC BY 4.0, as stated in [LICENSE](LICENSE).
The Minimal Mistakes theme is distributed under the MIT License by its author.

## Funding

This work was funded by the Deutsche Forschungsgemeinschaft (DFG, German Research Foundation) as part of the Collaborative Research Center 1608 Convide, project number 501798263.
