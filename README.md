# Xavier Chen | Investment research and FP&A

[Portfolio website](https://xiaowen-chen-learner.github.io/Personal-Website/) · [LinkedIn](https://www.linkedin.com/in/xiaowen-chen/) · [GitHub](https://github.com/Xiaowen-CHEN-Learner)

I worked in audit and group FP&A in Hong Kong before moving to New York to study finance at Fordham. I’m a graduate research assistant at Gabelli and I’m looking for a summer 2027 internship in fixed income, equity research or FP&A.

## Three projects to start with

- **Would a 2-year Treasury beat bills?** Our Fordham group tracked a hypothetical note for six weeks. It returned 0.65%, including 0.54 percentage points of carry. Bills earned 0.48% over the same period. The homepage chart starts at zero and plots the weekly results. [Read the graded call](https://github.com/Xiaowen-CHEN-Learner/Headhunt_FixedIncome/blob/main/TRACK_RECORD.md#2-buy-the-2-year-treasury-note-at-474).
- **How do testing companies measure profit?** I checked the source figures for the November 24 snapshot of a dashboard covering seven testing, inspection and certification companies. You can compare five years of results and see where the companies use different definitions of profit. [Compare the companies](https://xiaowen-chen-learner.github.io/TIC-Dashboard/).
- **When does finance automation pay back?** I modeled an $18,000 investment for a fictional finance team. Payback stretches from 10.5 to 25.1 months if fewer hours come off the supplier’s bill. [Read the case and its assumptions](https://github.com/Xiaowen-CHEN-Learner/AI-for-Finance-Department/blob/main/examples/ai-implementation-business-case/README.md).

The homepage also has my one-page résumé and eight more projects. Use the filters to find the work that interests you. The [Fordham research collection](https://github.com/Xiaowen-CHEN-Learner/Fordham-research-project-2026-2027) has 17 presentations from Financial Markets and Investment with AI. Group presentations list the authors on the cover.

## Run the site locally

```bash
git clone https://github.com/Xiaowen-CHEN-Learner/Personal-Website.git
cd Personal-Website
python -m http.server 8000 --bind 127.0.0.1
```

Open `http://localhost:8000/`. The homepage uses HTML, CSS and local assets, so it runs without JavaScript or a build step.

| Path | Contents |
| --- | --- |
| `index.html` | Portfolio, project filters, résumé link and course reports |
| `assets/` | Styles, photos, Treasury chart and résumé PDF. Instrument Serif and Source Sans 3 are self-hosted under the SIL Open Font License in `assets/type/`. |
| `library.html` | Earlier writing archive. Articles and figures retain their original dates. |
| `Personal website/` | An earlier version of the homepage |

## Check a change

[![Portfolio checks](https://github.com/Xiaowen-CHEN-Learner/Personal-Website/actions/workflows/portfolio-checks.yml/badge.svg)](https://github.com/Xiaowen-CHEN-Learner/Personal-Website/actions/workflows/portfolio-checks.yml)

```bash
python -m unittest discover -s tests -v
python -m pip install playwright==1.57.0
python -m playwright install chromium
python tools/check_browser.py
```

The tests check project counts, local assets and the links to all 17 course PDFs. The browser checks exercise the filters and keyboard navigation at widths from 320 to 1440 pixels, including a pass with JavaScript disabled. They check for horizontal overflow and save screenshots. GitHub Actions keeps the screenshots and JSON report in the `portfolio-browser-evidence` artifact for 30 days. [Test scope and local results](docs/PORTFOLIO_VALIDATION.md).

## Profile setup

[Draft profile README](docs/PROFILE_README.md) · [Project README template](docs/PROJECT_README_TEMPLATE.md) · [Account setup instructions](docs/FINISH_GITHUB_SETUP.md)

`tools/finish_github_setup.py` previews profile changes by default. Its `--apply` option requires an authenticated GitHub CLI.

## Feedback and credits

To report a site issue, include the page, browser, window width and steps that reproduce it. Please keep credentials, confidential information and restricted datasets out of public issues.

I used AI to help with code and research. Each project credits its contributors. The research is educational and does not constitute investment advice. Third-party materials have their own reuse terms. This repository has no project-wide license.
