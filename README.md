# uas-2802434655-nyc311-service-analysis
# From Complaints to Decisions: NYC 311 Service Analytics

**Enterprise Analytics (ISYS6933003) – Final Exam (UAS) Take-Home Project**

| | |
|---|---|
| **Name** | Kingbert Novrian Suwono |
| **NIM** | 2802434655 |
| **Class** | LA18 |
| **Report** | [`report/Report_2802434655_Kingbert_Novrian_Suwono.pdf`](report/Report_2802434655_Kingbert_Novrian_Suwono.pdf) |
| **Notebook** | [`notebook/2802434655_analysis.ipynb`](notebook/2802434655_analysis.ipynb) |

## Case summary

New York City's 311 line received **7,106,212** non-emergency service requests in 2024–2025, and **18.5%** of them were resolved after their SLA deadline. This project takes the view of the 311 service operations manager, who has to find where service breaks down, anticipate next weeks' workload and decide how to split a fixed field workforce across the five boroughs. The pipeline pulls the data from the NYC Open Data API, cleans it into a SQLite star schema, and runs three kinds of analytics. **Descriptive:** HPD handles 21.2% of requests but causes 41.7% of all late ones. **Predictive:** a classifier flags 89.7% of late requests at creation, and weekly borough forecasts reach 9.7% MAPE. **Prescriptive:** a linear program reallocates 1,000 staff and removes a weekly backlog of 1,311 requests by moving 40 staff out of the Bronx. The results are published in a public dashboard.

## Dataset

| | |
|---|---|
| **Dataset** | 311 Service Requests from 2020 to Present (NYC Open Data, ID `erm2-nwe9`) |
| **URL** | https://data.cityofnewyork.us/Social-Services/311-Service-Requests-from-2010-to-Present/erm2-nwe9 |
| **Catalog entry** | https://catalog.data.gov/dataset/311-service-requests-from-2010-to-present |
| **License** | No specific license is listed in the dataset metadata; use is governed by the [NYC Open Data Terms of Use](https://opendata.cityofnewyork.us/overview/#termsofuse) |
| **Period used** | 1 Jan 2024 – 31 Dec 2025, extracted 30 Nov 2026 |
| **Size** | 7,113,356 raw rows × 14 columns → 7,106,212 clean rows × 33 columns |
| **Supporting data** | 2020 Census population per borough (NYC Department of City Planning) |

Other pages consulted about this dataset: [WiMLDS Smart Cities data sources](https://github.com/wimlds/smart_cities/wiki/Data-Sources) and [MotherDuck NYC 311 sample data](https://motherduck.com/docs/getting-started/sample-data-queries/nyc-311-data/).

## Key questions

| # | Type | Question |
|---|---|---|
| KQ1 | Descriptive | Which complaint types, agencies and boroughs have the highest volume and the worst lateness and resolution time, and when does demand peak? |
| KQ2 | Predictive | (a) What will weekly request volume per borough be over the next 8 weeks? (b) Can requests at risk of being late be identified when they are created? |
| KQ3 | Prescriptive | How should 1,000 field staff be allocated across boroughs to minimise the weekly backlog while balancing coverage? |

## Dashboard (public, no login)

- **Interactive HTML dashboard:** https://afterveils.github.io/uas-2802434655-nyc311-service-analysis/ (source: [`dashboard/dashboard.html`](dashboard/dashboard.html), served from [`index.html`](index.html))
- **Power BI (Publish to web):** https://app.powerbi.com/view?r=eyJrIjoiM2M1OGVkMTUtYzA1MS00ZDM0LTk0NTktNmYyMGY0OGQ2MDlhIiwidCI6IjM0ODViOTYzLTgyYmEtNGE2Zi04MTBmLWI1Y2MyMjZmZjg5OCIsImMiOjEwfQ%3D%3D
- **Screenshots:** [`dashboard/screenshots/`](dashboard/screenshots/) (Overview, SLA Performance, Predictive, Prescriptive)

| Page | Answers |
|---|---|
| Overview | KQ1: KPI cards, monthly trend, top categories, requests per 1,000 residents |
| SLA Performance | KQ1: late rate by agency and category, day × hour heatmap |
| Predictive | KQ2: weekly forecast with 95% interval, forecast accuracy, classifier metrics, risk levels |
| Prescriptive | KQ3: staff scenario selector, backlog and coverage, baseline vs optimal allocation |

## Repository structure

```
uas-2802434655-nyc311-service-analysis/
├── README.md
├── index.html                  # GitHub Pages entry (copy of dashboard/dashboard.html)
├── requirements.txt
├── report/
│   ├── Report_2802434655_Kingbert_Novrian_Suwono.pdf
│   └── Report_2802434655_Kingbert_Novrian_Suwono.docx
├── notebook/
│   └── 2802434655_analysis.ipynb
├── dashboard/
│   ├── dashboard.html
│   └── screenshots/
├── data/
│   ├── raw/                    # full monthly Parquet files are git-ignored; see data/raw/README.md
│   └── processed/
│       └── powerbi/            # CSV tables used by the dashboards
└── pipeline/
    └── data_pipeline.png
```

## How to run the notebook

The notebook follows the guide's Step 1–5 headings, uses relative paths (`../data/raw`, `../data/processed`) and a fixed seed (`RANDOM_STATE = 42`).

**Google Colab (recommended)**

1. Open [`notebook/2802434655_analysis.ipynb`](notebook/2802434655_analysis.ipynb) in Colab (File → Open notebook → GitHub, paste this repository URL).
2. Run the first cell. It clones this repository, moves into `notebook/`, installs PuLP and, if a raw snapshot exists in Google Drive at `MyDrive/UAS_EA_311/raw`, copies it into `data/raw/`.
3. Choose **Runtime → Restart session and run all**. If `data/raw/` is empty, Step 2.1 downloads all 24 months from the NYC Open Data API (about 7.1 million rows, so this can take a while) and skips months already present.

**Local Jupyter**

```bash
git clone https://github.com/afterveils/uas-2802434655-nyc311-service-analysis.git
cd uas-2802434655-nyc311-service-analysis
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
cd notebook
jupyter notebook 2802434655_analysis.ipynb          # then Kernel → Restart & Run All
```

Outputs: cleaned data and the SQLite warehouse in `data/processed/`, dashboard tables in `data/processed/powerbi/`, figures in `notebook/figures/`, and an exact-version `requirements.txt` written by Step 5.

Full data-processing run in Colab (original working copy): https://colab.research.google.com/drive/1buNHRbJkFyiCRweeguNHmO9sZ3-WNknF

## Large data

The full raw extract is far larger than GitHub's 100 MB file limit, so `data/raw/*.parquet`, `data/processed/*.parquet` and the `.db` warehouse are git-ignored. The notebook re-creates them (Step 2.1 and Step 3.6) and writes a seeded raw sample to `data/raw/sample_raw_311_2024_2025.csv`. The dashboard tables in `data/processed/powerbi/` are committed (largest file about 23 MB).

## AI use statement

Claude (Anthropic) was used to restructure the notebook to the UAS guide, build and theme the Power BI and HTML dashboards, translate and revise the final report into English, and draft this README. All numbers come from the notebook run by the author; AI was not used to create data. Every output was checked by the author. Tools, example prompts and what was changed are listed in Appendix A of the report.
