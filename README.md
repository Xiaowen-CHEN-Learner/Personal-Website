# Xavier Chen — Investment Research and FP&A

A portfolio of fixed-income research, equity analysis, FP&A cases and interactive tools. The [Fordham research project 2026–2027](https://github.com/Xiaowen-CHEN-Learner/Fordham-research-project-2026-2027) contains 17 reports across two tracks, Financial Markets and Investment with AI.

[![Portfolio checks](https://github.com/Xiaowen-CHEN-Learner/Personal-Website/actions/workflows/portfolio-checks.yml/badge.svg)](https://github.com/Xiaowen-CHEN-Learner/Personal-Website/actions/workflows/portfolio-checks.yml)

**[Portfolio website](https://xiaowen-chen-learner.github.io/Personal-Website/)** · **[LinkedIn](https://www.linkedin.com/in/xiaowen-chen/)** · **[GitHub](https://github.com/Xiaowen-CHEN-Learner)**

## What is here

The homepage provides a one-page résumé, a chart of the Fordham Treasury group’s cumulative model returns, and three hiring-team work samples in fixed income, equity research and FP&A. It also links to eight additional projects, experience and education, three featured reports and the full 17-presentation archive. Use the keyboard-accessible project filters to browse all eleven samples by focus. The course report lists expand in place.

`library.html` preserves the previous research-library homepage byte-for-byte, including its existing article index. Archived statements and figures retain their original dates and were not revalidated in this update. The earlier `Personal website/` version is also retained.

## Tech stack

The homepage uses semantic HTML and local CSS. Instrument Serif and Source Sans 3 are self-hosted under the SIL Open Font License in `assets/type/`. The Treasury chart uses the weekly returns from the [graded call](https://github.com/Xiaowen-CHEN-Learner/Headhunt_FixedIncome/blob/main/TRACK_RECORD.md#2-buy-the-2-year-treasury-note-at-474), including zero at inception. The résumé PDF and chart are static assets. The homepage runs without a build step or JavaScript.

## Installation and usage

```bash
git clone https://github.com/Xiaowen-CHEN-Learner/Personal-Website.git
cd Personal-Website
python -m http.server 8000 --bind 127.0.0.1
```

Open `http://localhost:8000/`. Use the selected-work cards to open project repositories, or choose Writing archive for the earlier article index. The GitHub Pages project path and repository name have not changed.

## Tests and visual evidence

```bash
python -m unittest discover -s tests -v
python -m pip install playwright==1.57.0
python -m playwright install chromium
python tools/check_browser.py
```

The structural tests also verify that the research section lists exactly 17 report links, each a space-free URL to a PDF in the research repository. The browser script tests the homepage at 320, 390, 768, and 1440 pixels, checks keyboard navigation and horizontal overflow, and captures full-page screenshots. It also checks each filter, the keyboard-only path to all eleven samples and the report archive without JavaScript.

Open **Actions → Portfolio checks → a completed run → portfolio-browser-evidence** for its screenshots and JSON report. Artifacts are retained for 30 days. The badge reflects actual workflow status, not a static claim of success.

[Validation scope and local results](docs/PORTFOLIO_VALIDATION.md). Tests do not establish full accessibility compliance, correctness of investment research, or the availability of external destinations.

## Repository structure

```text
index.html                     Research-focused homepage (17 report links + 11 project cards)
assets/portfolio.css           Responsive styles and print/reduced-motion rules
library.html                   Preserved earlier writing archive
Personal website/              Earlier HTML iteration
tests/test_homepage.py         Homepage structural checks
tools/check_browser.py         Chromium checks and screenshot generation
docs/PORTFOLIO_VALIDATION.md    Scope, results, and limitations
```

## Profile setup and reusable documentation

[Prepared profile README](docs/PROFILE_README.md) · [Project README template](docs/PROJECT_README_TEMPLATE.md) · [Account setup instructions](docs/FINISH_GITHUB_SETUP.md)

The existing `tools/finish_github_setup.py` previews changes by default and requires your own authenticated GitHub CLI for `--apply`. This website update does not apply account settings, create a profile repository, or change pins, photos, topics, repository names, visibility, or licenses.

## Contributing and attribution

Open an issue with the affected page, browser, viewport, and reproduction steps. Do not upload credentials, confidential information, or restricted datasets. Code and documentation include AI-assisted work; personal background is supplied by Xavier Chen, and research credit belongs with each linked project.

No project-wide license has been added. Third-party content retains its own rights and restrictions. Educational research only, not investment advice.
