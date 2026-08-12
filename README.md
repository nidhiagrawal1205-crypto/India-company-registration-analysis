🏢 New Company Registration Analysis — India

An end-to-end data pipeline that identifies newly registered companies across 5 Indian states, enriches them using a GenAI API, and surfaces registration trends — built on real government data from the Ministry of Corporate Affairs.

Overview :
1. Identified 26,476 new companies registered in India (Jan–Jun 2026) across 5 states, using MCA's official Corporate Data Management portal
2.Built a Python/pandas pipeline to collect, clean, and filter ~700K+ rows of government company data
3.Used the Google Gemini API to enrich a sample of companies with public details (website, industry, news)
4.Delivered findings as a presentation with 4 visualizations covering geographic, temporal, industry, and structural trends
5.Documented every data quality issue found along the way, rather than hiding them.


🎯 Problem

Identify newly registered companies in India, build a pipeline to track them, enrich the data with additional public information, and present actionable insights — all from scratch, with no ready-made "new company" dataset available anywhere.

🔍 Approach

1. Data Collection MCA's main portal doesn't offer a bulk, date-filtered list of new companies — only single-company lookups. After investigating, I found the CDM (Corporate Data Management) portal — MCA's own analytics arm — offers exportable, state-wise company master data including registration dates.

2. Pipeline:
   Export (CDM portal, per state)
   → Load & combine (pandas)
   → Clean (standardize state names, parse dates)
   → Filter (registered ≥ Jan 1, 2026 → "new" companies)
   → Save (CSV, 26,476 rows)


3. Enrichment:
 Queried the Google Gemini API for a sample of new companies, asking it to surface publicly available details — website, industry summary, and recent news — demonstrating a GenAI-based enrichment workflow within free-tier API constraints.

4. Analysis Explored the dataset across four dimensions using pandas + matplotlib:
Geographic distribution (by state)
Time trend (by month)
Industry classification
Company category (shares vs. guarantee)

📈 Key Findings
Insight	Detail
🏆 Top state	Uttar Pradesh — 13,093 new companies, >2× the next state
📊 Top industry	Community, Personal & Social Services — ~7,100 companies
🏢 Company structure	97.2% are "limited by shares" (standard private company format)
📅 Registration pace	Stable at ~4,900–5,600/month, no major spikes



🛠️ Tech Stack
Language: Python
Data wrangling: pandas
Visualization: matplotlib
GenAI: Google Gemini API (gemini-flash-latest)
Environment: Google Colab
Data source: MCA CDM Portal:


⚠️ Known Limitations

Scope: Covers 5 states, not all of India — MCA's CDM portal requires a manual, CAPTCHA-verified export per state, which blocks full automation. A production version would need a paid data feed or partnership access.

Data quality: Found and handled an anomalous registration date (year 1857, likely a system placeholder), inconsistent state-name casing, and row-parsing issues in one state's export.

Enrichment scale: Gemini's free tier (20 requests/minute) limited enrichment to a proof-of-concept sample rather than the full dataset. The base model also lacks live web search, so results reflect training data only — a paid tier or a dedicated company-data API (e.g. Tofler) would be needed to scale this.
