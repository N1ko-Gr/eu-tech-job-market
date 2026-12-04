# European Tech Job Market

Everyone says that tech jobs are the jobs of the future. But in the last few years I have also read a lot about layoffs and fewer job ads for developers. In this project I use open data to check what really happened with the tech job market in Europe since 2020: which roles are growing, which are not, and what they pay. At the end I compare what I found with a published forecast for the next years.

## Motivation
I worked as a database support engineer and moved into development not so long ago. Today I work as a Junior Data Aggregation Developer. I often read different opinions about the future of IT, AI and which jobs and skills will be in demand. I wanted to look at real data instead of just reading other people's opinions. I also wanted to understand which direction the market is going and what skills I should focus on in the future.

## Data sources
| Source | What I use it for | License |
|---|---|---|
| [Indeed Hiring Lab](https://github.com/hiring-lab/job_postings_tracker) | How the number of job postings changed since February 2020, by sector (DE, FR, GB) and by country | CC BY 4.0 |
| [Stack Overflow Developer Survey](https://survey.stackoverflow.co/) 2022–2026 | Roles, salaries, remote work, languages and AI use of developers in Europe | ODbL 1.0 |
| [Eurostat](https://ec.europa.eu/eurostat) | ICT specialists in employment, hard-to-fill ICT vacancies, price levels and exchange rates | © European Union, reuse with acknowledgement |
| [GitHub Innovation Graph](https://github.com/github/innovationgraph) | Programming languages used on GitHub, by country | CC0 1.0 |

Versions, filters and license details for every file are in [data/SOURCES.md](data/SOURCES.md).

## Methods
1. **Validation and cleaning** (notebook section 3): every source is checked with `assert` statements, for example no missing days, shares between 0 and 100, and unique IDs. No value is changed; rows are only removed or renamed, and every removal is counted.
2. **Consolidation** (section 4): all sources get the same keys, a two-letter country code and a year. Survey roles are grouped into six role groups, and pay is made comparable between countries with Eurostat price levels.
3. **Statistics** (section 5): index numbers, the chi-square test with Cramér's V, the Kruskal–Wallis test with ε², Spearman's correlation with a permutation test, bootstrap intervals and the Holm correction. Each method has a formula, a small example checked by hand and my own Python function, compared with SciPy.
4. **Pre-registration:** the four tests (H3–H6) and all pay rules were committed to Git before any analysis ([commit 1384fca](https://github.com/N1ko-Gr/eu-tech-job-market/commit/1384fca)). Extra checks added later are reported separately.

## Project structure
```
├── eu_tech_job_market.ipynb  # the main notebook: analysis, math and results
├── download_data.py          # downloads the raw files into data/raw/ (about 730 MB, not in Git)
├── build_snapshot.py         # keeps European countries and the needed columns
├── dvc.yaml                  # the data pipeline: download -> snapshot
├── dvc.lock                  # MD5 hashes of the exact files used
├── data/                     # the snapshot the notebook reads (13 files, about 6 MB)
│   └── SOURCES.md            # sources, versions and licenses
└── requirements.txt
```

## How to run
Requires Python 3.12.

```bash
python -m venv .venv
source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook eu_tech_job_market.ipynb
```

The notebook reads only the files in `data/`, so it works offline.

### Rebuild the snapshot (optional)
The steps that make `data/` are described as a [DVC](https://dvc.org/) pipeline. To run them again:

```bash
pip install dvc==3.67.1
dvc repro
```

This downloads the raw files, builds the snapshot and writes the MD5 hash of every file to `dvc.lock`. After that, `dvc status` tells you if something differs from the saved version. The GitHub sources are pinned to fixed commits, but Eurostat sometimes revises its numbers, so its files can change.

## Results
| Question | Answer |
|---|---|
| Q1: How did tech job ads change? | In Germany, France and the United Kingdom, every tech sector on Indeed fell more from its highest month (in 2022 or early 2023) than all job ads. *Software Development* in Germany is 71.3% below its peak, all ads 39.2% |
| Q2: Do ICT jobs and job ads move together? | No. From 2022 to 2025, ICT employment grew by 11.9% (Germany) and 17.5% (France), while *Software Development* ads fell by 61.0% and 52.9% |
| Q3: Did the mix of roles change? (H3) | Yes (p < 0.001, V = 0.152), but mostly because the survey added new answers in 2025. Without the new *Architect* answer, V = 0.054 |
| Q4: Do some role groups earn more? (H4) | Yes (p < 0.001), but the effect is small (ε² = 0.058). *Architecture & management* has the highest median real pay, 78 888 EUR in 2025 |
| Q5: Did remote work become less common? (H5) | Yes, a little. *In-person* grew from 11.9% to 16.8% between 2022 and 2024 (V = 0.071) |
| Q6: Do countries with a stronger ICT shortage pay more? (H6) | No relationship was found in 24 countries (ρ = −0.182, p = 0.395) |
| Q7: Do GitHub and the survey agree on languages? | Yes, very well (ρ = 0.923 for 36 languages). The top five are the same, in the same order |
| Q8: Do the results agree with the WEF forecast? | Partly. ICT employment and the shortage fit the forecast; job ads and survey roles do not show its fast growth, at least until November 2026 |

H3, H4 and H5 stay significant after the Holm correction. All significant effects are small. The limitations are listed in section 10 of the notebook.

## Self-assessment
| Criterion | Points | Max | Why |
|---|---|---|---|
| Problem understanding, formulation and significance | 14 | 15 | A clear main question, eight research questions, four hypotheses fixed before the analysis, scope, assumptions and a short review of what others found (section 1). |
| Writing layout | 18 | 20 | Numbered sections with a table of contents, a summary at the end of each part, and every number taken from a printed output. The notebook is long (about 12 000 words). |
| Mathematical understanding and research | 14 | 15 | 18 numbered formulas with every symbol explained, assumptions, small examples checked by hand, my own functions compared with SciPy, effect sizes and the Holm correction (section 5). |
| Code quality | 14 | 15 | Documented functions, `assert` checks, a fixed random seed, pinned versions, a DVC pipeline and a notebook that runs offline in about 11 seconds. Most code lives in the notebook, not in a package. |
| Methods; data handling / analysis / processing | 19 | 20 | Four independent sources, validation and cleaning before joining, pre-registered tests, extra checks, honest limitations (sections 3, 4, 8 and 10). |
| Communication | 14 | 15 | A clear conclusion with next steps, a README with the main results, colour-blind friendly charts and a transparent note on the use of AI tools. |
| **Total** | **93** | **100** | |

## References
The full list (25 sources) is at the end of the notebook. The main ones:

1. Indeed Hiring Lab. *Indeed Job Postings Index*. https://github.com/hiring-lab/job_postings_tracker
2. Stack Overflow. *Annual Developer Survey*, 2022–2026. https://survey.stackoverflow.co/
3. Eurostat. Datasets `isoc_sks_itspt`, `isoc_ske_itrcrn2`, `prc_ppp_ind_1` and `ert_bil_eur_a`. https://ec.europa.eu/eurostat
4. GitHub. *Innovation Graph*. https://github.com/github/innovationgraph
5. World Economic Forum (2025). *The Future of Jobs Report 2025*. https://www3.weforum.org/docs/WEF_Future_of_Jobs_Report_2025.pdf
6. Virtanen, P. et al. (2020). SciPy 1.0: fundamental algorithms for scientific computing in Python. *Nature Methods*, 17, 261–272.

## Tools used
- Python 3.12 with pandas, NumPy, SciPy, Matplotlib, requests and Jupyter (versions in `requirements.txt`)
- [DVC](https://dvc.org/) 3.67.1 for the optional data pipeline
- PyCharm and Git
- AI tools were used throughout the project. Claude (Anthropic) wrote most of the code and the first drafts of the text, following my plan and decisions. ChatGPT (OpenAI) was used for extra reviews of the methodology, the statistics and the exam criteria. Both tools also helped me draft and edit the Abstract, Motivation and Conclusion. I chose the topic and the questions, reviewed every section, ran all checks and made all commits. Every number in the text comes from a printed output of the notebook.
