# Data Wrangling — World Happiness Report 2015–2025

End-to-end data-wrangling project: gather two related real-world datasets
using two different methods, assess them for quality and tidiness issues,
clean, store, and answer a research question with the cleaned panel.

## Datasets

| # | Source | Method | Years | Rows |
| - | ------ | ------ | ----- | ---- |
| 1 | GitHub mirror of WHR per-year CSVs (`raw.githubusercontent.com/DerenToy/WorldHappinessReport`) | **Programmatic file download** | 2015–2019 | 782 |
| 2 | Wikipedia article *World Happiness Report* (parsed wikitables) | **Web scraping with BeautifulSoup** | 2020, 2023, 2024, 2025 | 580 |

## Issues addressed

**Quality**

1. *Country-name discrepancies* across years and sources — Macedonia/North
   Macedonia, Hong Kong S.A.R., China/Hong Kong, Swaziland/Eswatini, etc.
   Fixed with a canonical-name map applied to every file before merging.
2. *Numeric columns coming back as strings* — Wikipedia footnote refs and
   stray whitespace blocked direct numeric coercion. Fixed by stripping
   `[…]` ref tags and trailing `*`, then `pd.to_numeric(..., errors='coerce')`.

**Tidiness**

1. *Per-year fragmentation* — the same observational unit (`country, year`)
   was split across nine separate tables. Fixed by stacking everything into
   a single long panel after schema harmonisation.
2. *Schema heterogeneity* — the same variable appeared under up to four
   different names (`Happiness Score`, `Happiness.Score`, `Score`, etc.).
   Fixed by renaming to a canonical schema *before* concatenation.

## Final cleaned panel

* **1,225 rows × 12 columns** (169 countries, 8 years available)
* Variables: `country, year, source, rank, happiness_score, gdp_per_capita,
  social_support, life_expectancy, freedom, corruption, generosity, region`

## Headline findings

* **Top of the leaderboard is mostly stable** but with reshuffling — Finland
  separated to the top (7.41 → 7.74), Switzerland and Norway noticeably
  declined.
* **Biggest gainers (+1.1 to +1.4):** Guinea, Serbia, Kosovo, Ivory Coast,
  Bulgaria.
* **Biggest losers (–1.1 to –2.1):** Lebanon, Afghanistan, Sierra Leone,
  Eswatini, Zambia — every entry corresponds to a major economic, political,
  or security shock during the panel.

## What's in this repo

* `data_wrangling_project.ipynb` — the executed notebook with every cell
  run and 14 plots inlined.
* `data_wrangling_project.html` — HTML export with all outputs.
* `data/raw/` — 9 raw CSVs (5 GitHub-CSV years + 4 Wikipedia-scraped years).
* `data/cleaned/` — 3 cleaned CSVs (combined panel + per-source).

## Running it

```bash
pip install pandas numpy beautifulsoup4 lxml html5lib requests \
            matplotlib seaborn jupyter
jupyter notebook data_wrangling_project.ipynb
```

The notebook fetches both datasets over HTTP at runtime, so you don't need
to pre-download anything.
