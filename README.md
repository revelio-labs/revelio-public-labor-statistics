# Revelio Public Labor Statistics (RPLS)

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24942756.svg)](https://doi.org/10.5281/zenodo.24942756)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC_BY_4.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
[![Interactive Reports](https://img.shields.io/badge/Interactive_Reports-reveliolabs.com-1c293f)](https://www.reveliolabs.com/public-labor-statistics)
[![Hugging Face US](https://img.shields.io/badge/Hugging_Face-RPLS_US-ffd21e)](https://huggingface.co/datasets/RevelioLabs/revelio-public-labor-statistics)
[![Hugging Face Global](https://img.shields.io/badge/Hugging_Face-RPLS_Global-ffd21e)](https://huggingface.co/datasets/RevelioLabs/revelio-public-labor-statistics-global)

Monthly release of U.S. and global labor market statistics covering employment, job openings, hiring and attrition, advertised salaries, and mass-layoff notices, published by **[Revelio Labs](https://www.reveliolabs.com)** under **[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)**.

RPLS Global covers more than 170 countries: job postings for 169, and employment and advertised salaries for about 70 each. It provides the only timely, like-for-like snapshot of labor markets around the world.

- **Interactive reports & charts:** [reveliolabs.com/public-labor-statistics](https://www.reveliolabs.com/public-labor-statistics)
- **Methodology:** [reveliolabs.com/public-labor-statistics/methodology](https://www.reveliolabs.com/public-labor-statistics/methodology)
- **Hugging Face (U.S. release):** [RevelioLabs/revelio-public-labor-statistics](https://huggingface.co/datasets/RevelioLabs/revelio-public-labor-statistics)
- **Hugging Face (Global release):** [RevelioLabs/revelio-public-labor-statistics-global](https://huggingface.co/datasets/RevelioLabs/revelio-public-labor-statistics-global)
- **Zenodo permanent archive (DOI):** [10.5281/zenodo.24942756](https://doi.org/10.5281/zenodo.24942756)
- **Official press release:** [PR Newswire](https://www.prnewswire.com/news-releases/revelio-labs-launches-first-ever-global-labor-market-monthly-report-302952348.html)
- **Workforce data & products:** [reveliolabs.com/data](https://www.reveliolabs.com/data)

---

## About Revelio Labs

Revelio Labs delivers the most comprehensive workforce database in the world: data, analytics, and intelligence on companies, markets, and talent.

Revelio Labs uses advanced data science and statistical modeling to transform public employment records into clean, reliable workforce data. By ingesting the universe of public profiles, job postings, sentiment reviews, and layoff notices, we've built a standard structure that unifies occupations and job titles, skills and activities, and companies and other organizations. Our team corrects for sampling bias, adjusts for reporting lags, and embeds corporate structures to build a complete picture of the labor market.

---

## Latest Releases Included

- **United States (RPLS US):** November 2026 (`2026-11`), released December 3, 2026 (next release: January 7, 2027). Includes 38 CSV tables across 5 report categories.
- **Global (RPLS Global):** October 2026 (`2026-10`). Includes stacked multi-country panels covering 171 countries.

### November 2026 U.S. Release Highlights (`2026-11`)

- **Employment:** Revelio Public Labor Statistics (RPLS) shows the economy added 37.6k jobs in November 2026, marking the fourth consecutive month of job gains after mostly negative readings earlier in the year. Job growth was driven by Public Administration, Health Care and Social Assistance, and Construction. Meanwhile, Leisure and Hospitality, Information, and Educational Services saw the largest losses.
- **Job Openings:** Active job postings were essentially flat in November, edging up 0.1% to roughly 19.5 million, and are up 6.6% from a year ago. Gains in Information, Transportation and Warehousing, and Manufacturing roughly offset a sharp monthly decline in Leisure and Hospitality.
- **Hiring and Separations:** Both hiring and attrition edged down in November, with the hiring rate slipping 0.1 pp to 20.2% and the attrition rate falling 0.3 pp to 19.9%, after both rose in October. The labor market continues to be defined by low churn: both rates remain near the bottom of our series, well below their 2021-2022 peaks above 30%.
- **Salaries:** Salaries from new job postings edged up about 0.4% in November 2026 compared to October, and are up 8.4% from a year ago. Information posted the largest month-over-month gain (+2.4%), followed by Other Services (+1.2%) and Financial Activities (+1.2%).
- **Mass-layoff Notices:** WARN layoff notices fell further in November. The number of employees notified of layoffs dropped from about 26k in October to roughly 15k in November, among the lowest monthly totals of 2026 and well below the 25k-40k range that prevailed for most of the year.

---

## Quick Start

### Python (`pandas`)
```python
import pandas as pd

# U.S. national monthly employment timeseries
us_emp = pd.read_csv(
    "https://raw.githubusercontent.com/revelio-labs/revelio-public-labor-statistics/main/data/us/employment/employment_national.csv"
)

# Harmonized global employment panel across 67 countries
global_emp = pd.read_csv(
    "https://raw.githubusercontent.com/revelio-labs/revelio-public-labor-statistics/main/data/global/global_employment_national.csv"
)
```

### Python (`datasets` on Hugging Face)
```python
from datasets import load_dataset

us_emp = load_dataset(
    "RevelioLabs/revelio-public-labor-statistics", "employment_national"
)["train"].to_pandas()

global_emp = load_dataset(
    "RevelioLabs/revelio-public-labor-statistics-global", "global_employment_national"
)["train"].to_pandas()
```

### R (`readr`)
```r
library(readr)

us_emp <- read_csv(
  "https://raw.githubusercontent.com/revelio-labs/revelio-public-labor-statistics/main/data/us/employment/employment_national.csv"
)
```

---

## Global Multi-Country Panels (`data/global/`)

| Panel File | Countries | Rows | Size (KB) | Contents |
|---|---:|---:|---:|---|
| `data/global/global_employment_national.csv` | 67 | 4,690 | 166.9 | National monthly employment series by country |
| `data/global/global_job_openings_national.csv` | 168 | 7,528 | 287.8 | National monthly job postings by country |
| `data/global/global_salaries_national.csv` | 69 | 3,028 | 210.8 | National monthly advertised salaries by country |
| `data/global/country_catalog.csv` | 171 | 171 | 48.3 | Country directory with links to country pages and granular downloads |

## United States Tables (`data/us/`)

| Category | File | Rows | Size (KB) |
|---|---|---:|---:|
| `employment` | `data/us/employment/bls_revisions.csv` | 703 | 19.2 |
| `employment` | `data/us/employment/employment_foreign_domestic_workers.csv` | 142 | 5.5 |
| `employment` | `data/us/employment/employment_naics.csv` | 1,207 | 62.4 |
| `employment` | `data/us/employment/employment_national.csv` | 71 | 2.0 |
| `employment` | `data/us/employment/employment_national_history.csv` | 2,496 | 107.3 |
| `employment` | `data/us/employment/employment_soc.csv` | 1,562 | 86.3 |
| `employment` | `data/us/employment/employment_state.csv` | 3,621 | 117.2 |
| `employment` | `data/us/employment/table_b_naics.csv` | 19 | 1.2 |
| `employment` | `data/us/employment/table_b_soc.csv` | 24 | 1.6 |
| `employment` | `data/us/employment/table_b_state.csv` | 53 | 2.5 |
| `hiring_and_attrition` | `data/us/hiring_and_attrition/attrition_occupation_summary.csv` | 23 | 1.5 |
| `hiring_and_attrition` | `data/us/hiring_and_attrition/attrition_sector_summary.csv` | 18 | 1.1 |
| `hiring_and_attrition` | `data/us/hiring_and_attrition/attrition_state_summary.csv` | 52 | 2.3 |
| `hiring_and_attrition` | `data/us/hiring_and_attrition/hiring_and_attrition_by_occupation.csv` | 1,562 | 180.7 |
| `hiring_and_attrition` | `data/us/hiring_and_attrition/hiring_and_attrition_by_sector.csv` | 1,207 | 135.5 |
| `hiring_and_attrition` | `data/us/hiring_and_attrition/hiring_and_attrition_by_state.csv` | 3,621 | 339.1 |
| `hiring_and_attrition` | `data/us/hiring_and_attrition/hiring_and_attrition_total_us.csv` | 71 | 6.1 |
| `hiring_and_attrition` | `data/us/hiring_and_attrition/hiring_occupation_summary.csv` | 23 | 1.5 |
| `hiring_and_attrition` | `data/us/hiring_and_attrition/hiring_sector_summary.csv` | 18 | 1.1 |
| `hiring_and_attrition` | `data/us/hiring_and_attrition/hiring_state_summary.csv` | 52 | 2.3 |
| `job_openings` | `data/us/job_openings/occupation_summary.csv` | 25 | 1.6 |
| `job_openings` | `data/us/job_openings/postings_by_occupation.csv` | 1,416 | 93.0 |
| `job_openings` | `data/us/job_openings/postings_by_sector.csv` | 1,003 | 63.4 |
| `job_openings` | `data/us/job_openings/postings_by_state.csv` | 3,068 | 137.5 |
| `job_openings` | `data/us/job_openings/postings_total_us.csv` | 59 | 2.3 |
| `job_openings` | `data/us/job_openings/sector_summary.csv` | 18 | 1.1 |
| `job_openings` | `data/us/job_openings/state_summary.csv` | 53 | 2.3 |
| `mass_layoff_notices` | `data/us/mass_layoff_notices/layoffs_by_naics.csv` | 1,074 | 56.7 |
| `mass_layoff_notices` | `data/us/mass_layoff_notices/layoffs_by_state.csv` | 2,826 | 92.4 |
| `mass_layoff_notices` | `data/us/mass_layoff_notices/total_layoffs.csv` | 71 | 2.0 |
| `salaries` | `data/us/salaries/salaries_naics.csv` | 944 | 58.2 |
| `salaries` | `data/us/salaries/salaries_national.csv` | 59 | 2.1 |
| `salaries` | `data/us/salaries/salaries_soc.csv` | 1,357 | 88.2 |
| `salaries` | `data/us/salaries/salaries_state.csv` | 3,068 | 130.4 |
| `salaries` | `data/us/salaries/salary_overview_naics.csv` | 17 | 2.0 |
| `salaries` | `data/us/salaries/salary_overview_soc.csv` | 24 | 2.8 |
| `salaries` | `data/us/salaries/salary_overview_state.csv` | 54 | 4.8 |
| `salaries` | `data/us/salaries/salary_overview_total.csv` | 1 | 0.2 |

> **Granular cross-tab files (>45 MB):** Multi-dimensional cross-tabs (such as `sector x occupation x state`) are indexed with direct download links in `data/us/large_granular_downloads.csv`. Full U.S. file index: `data/us/manifest.csv`.

---

## Citation & License

This dataset is released under **[Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/)**. Any academic paper, chart, article, or derivative model using these files must include attribution:

> **Source:** Revelio Labs Public Labor Statistics (RPLS), https://www.reveliolabs.com/public-labor-statistics

```bibtex
@dataset{reveliolabs_rpls_2026,
  author       = {{Revelio Labs}},
  title        = {Revelio Public Labor Statistics (RPLS): US and Global Monthly Labor Market Indicators},
  year         = {2026},
  publisher    = {Zenodo},
  doi          = {10.5281/zenodo.24942756},
  url          = {https://doi.org/10.5281/zenodo.24942756}
}
```

Looking for firm-level headcount, turnover, skills, compensation, or individual career histories mapped to public and private companies? Explore **[Revelio Labs Workforce Intelligence](https://www.reveliolabs.com/data)** or **[Academic Data Access](https://www.reveliolabs.com/solutions/academic)**.
