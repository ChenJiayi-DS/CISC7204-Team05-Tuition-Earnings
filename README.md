# Team 05 project: tuition and graduate earnings

CISC7204 Data Science and Data Visualization, Class F Team 05 (University of Macau, 2026/27 Semester 1).

**Research question:** Is higher published college tuition associated with higher median earnings seven years after completion at U.S. predominantly bachelor's institutions, and does the association differ between public and private nonprofit colleges? Four sub-questions: Q1 main relationship, Q2 student background (SAT, family income), Q3 regional prices (BEA RPP), Q4 field of study.

**Team:** Peng Yuanyuan (MC66362), Chen Jiayi (MC660592), Liu Haiyue (MC649231), Li Waicheng (MC660061), Zhao Hanxi (MC659963), Lin Chak Kai (MC659517).

**Public GitHub repository:** `https://github.com/ChenJiayi-DS/CISC7204-Team05-Tuition-Earnings`

## What this submission contains

`cisc7204-Class_F-Team_05-FinalProjectArchive.zip` extracts to this folder. It contains:

| Requirement | Where |
|---|---|
| README with install and run guide | this file (sections *How to run* and *Dashboard*) |
| Complete datasets with short descriptions | `dataset/` (raw, unedited) and `data_clean/` (cleaned); see *Datasets* below and `data_clean/source_log.csv` |
| Jupyter Notebook | `notebook/Team05_Analysis.ipynb` (executed, outputs embedded) |
| Codebook / variable definitions | `data_clean/data_dictionary.csv` (every original and constructed variable, units and rules) |
| Charts that explain the results | `figures/` (Figures 1-8 and a diagnostic plot) and the interactive dashboard `dashboard/app.py` |
| Chart design explanation (effective design, truthful, functional, beautiful, insightful) | Markdown cells *Chart design explanation* after each figure group in the notebook |
| Result tables and findings | `results/` (CSV tables, `findings_summary.md`, `reproducibility_check.json`) |
| Other materials | `run_notebook.py` (one-command rebuild), `requirements.txt` |

## Datasets

| File (`dataset/`) | Source | Used for |
|---|---|---|
| `MERGED2011_12_PP.csv` to `MERGED2015_16_PP.csv` | U.S. Department of Education, College Scorecard institution files | In-state and out-of-state tuition for the five study years; SAT; family income; institution type and state |
| `MERGED2022_23_PP.csv` | College Scorecard | `MD_EARN_WNE_7YR`, median earnings 7 years after completion (Q1-Q3 outcome) |
| `FieldOfStudyData2122_2223_PP.csv` | College Scorecard field-of-study file | `EARN_MDN_7YR` by bachelor's program (Q4 outcome) |
| `SARPP_STATE_2008_2024.csv` | U.S. Bureau of Economic Analysis | All-items state Regional Price Parities 2022-2023 (Q3) |
| `CPI_2011-2024(1).xlsx` | U.S. Bureau of Labor Statistics | CPI-U annual averages, converts dollars to 2024 values |
| `us-states.json` | State boundary GeoJSON | State maps (Figure 6 and dashboard) |

Links, roles and file sizes are in `data_clean/source_log.csv`. `PrivacySuppressed` values are treated as missing, never as zero.

## Folders

| Folder | Contents |
|---|---|
| `dataset/` | All raw data: College Scorecard files, BEA RPP, BLS CPI-U (`CPI_2011-2024(1).xlsx`) and the state boundary file. Never edited. |
| `notebook/Team05_Analysis.ipynb` | Full pipeline: cleaning, merging, Q1-Q4 analysis, figures and interpretation. |
| `data_clean/` | Cleaned and merged data created by the notebook (see below). |
| `results/` | Result tables (CSV) and `findings_summary.md`. |
| `figures/` | Static figures 1-8 and a diagnostic plot (PNG, 200 dpi). |
| `dashboard/app.py` | Plotly Dash dashboard. |

### Cleaned data (`data_clean/`)

| File | Rows | Description |
|---|---:|---|
| `institution_clean.csv` | 2,098 | Every PREDDEG = 3 institution in the 50 states and DC, with tuition, SAT, family income, earnings, RPP and sample flags (`in_q1_sample`, `in_main_sample`, `in_nested_sample`) |
| `field_clean.csv` | 22,614 | Bachelor's program earnings linked to institution tuition (main sample); `top8_field` marks the same eight common fields in both sectors; sector counts, common-field eligibility and combined-coverage ranks are included |
| `state_rpp.csv` | 51 | BEA all-items RPP, 2022, 2023 and their mean |
| `cpi_annual.csv` | 14 | CPI-U annual averages 2011-2024 |
| `sample_flow.csv`, `field_sample_flow.csv` | | Counts after each sample rule |
| `data_dictionary.csv`, `source_log.csv` | | Variable definitions and data sources |

## How to run

Needs Python 3.11 or newer (tested with 3.11 and 3.14; results are identical). Keep the folder structure as it is: every path is relative to this folder.

1. Download [the complete final project ZIP](https://github.com/ChenJiayi-DS/CISC7204-Team05-Tuition-Earnings/releases/download/v1.0-submission/cisc7204-Class_F-Team_05-FinalProjectArchive.zip), then extract it and open the project folder. The ZIP contains the full raw datasets in `dataset/`.

2. Install the packages once, from inside this folder:

   ```bash
   pip install -r requirements.txt
   ```

   With Anaconda, most of them are already installed; usually only `plotly` and `dash` are missing.

3. Optional: rebuild everything from the raw data (about 10 seconds). The cleaned data, results and figures are already included, so this step is only needed after changing the notebook.

   ```bash
   cd notebook
   jupyter nbconvert --to notebook --execute --inplace Team05_Analysis.ipynb
   ```

   or run `python run_notebook.py` from this folder, or open `notebook/Team05_Analysis.ipynb` in Jupyter or VS Code and choose *Run All*. The notebook checks merge keys, sample alignment, conversions and model counts, and records the environment in `results/reproducibility_check.json`.

4. Start the dashboard from this folder:

   ```bash
   python dashboard/app.py
   ```

   then open http://127.0.0.1:8051 in a browser and stop it with Ctrl+C. The state maps load their base map from the Plotly CDN, so they need an internet connection. Without internet, use the static map `figures/fig6_q3_maps.png`. If port 8051 is busy, run `PORT=8052 python dashboard/app.py` on macOS or Linux, or `$env:PORT="8052"` then `python dashboard/app.py` in PowerShell.

## Dashboard

- **Institutions (Q1-Q2):** filter by institution type, state and sample; shows counts, median earnings and a scatter plot. Lines appear only for groups with at least 10 institutions and at least two distinct tuition values; empty selections show a message.
- **State prices (Q3):** published and RPP-adjusted state medians side by side on one colour scale; states with fewer than 5 institutions of the selected type are grey. DC is included in the analysis but has no polygon in the boundary file.
- **Fields of study (Q4):** 16 panels for eight common fields, plus a shared field selector for the two sectors. Require at least 30 reporting institutions in each sector, then rank by combined coverage (ties by CIP code). Lines use the pooled interaction models; grey bands describe same-field tuition overlap.
- **Model results:** coefficient plots for Q1 sensitivity checks, Q2-Q3 and Q4; one combined Q4 plot pairs public (beta) and private nonprofit (beta + phi) slopes within each common field, with 95% confidence intervals from eight pooled interaction models. A table reports within-field slope differences (phi) with unadjusted p-values.
- **Methods:** data construction and limitations.

## Q4 common fields and interaction models

Require at least 30 reporting institutions in each sector, rank eligible fields by the combined number of valid institution-program observations (descending, ties by CIP code), and select eight common fields. Graduate counts do not determine the ranking. `results/q4_top8_fields.csv` records one shared list with counts for both sectors.

For each field, fit `log_earn ~ log_tuition + private + log_tuition:private`, with HC1 covariance. Public slope is beta; private nonprofit slope is beta + phi. The private confidence interval includes the beta/phi covariance. Eight models yield 16 sector slopes, not 16 separate regressions. The interaction phi directly tests the within-field private-minus-public slope difference; its eight p-values are unadjusted and exploratory. Q4 does not add SAT, family income or RPP controls.

`results/q4_field_slopes.csv` contains the 16 derived slopes and intercepts; `q4_slope_differences.csv` contains eight interaction tests; `q4_model_coefficients.csv` contains all 32 fitted coefficients. The combined `model_coefficients.csv` also includes these eight Q4 models.

Figure 7 retains its 4 x 4 panel layout, with adjacent public/private panels for the same field. Figure 8 (`figures/fig8_q4_coefficients.png`) uses blue circles and orange diamonds pair both sector slopes within each common field, with aligned estimate and sample-size columns. Re-running the notebook rebuilds these figures, tables, report summary and embedded outputs.

## Coefficient chart styles

Q1 sensitivity checks use a compact white-background forest plot with light row gridlines and aligned numerical columns. Q2 uses a before/after dumbbell with both 95% confidence intervals and point-estimate percentage reductions. Q3 follows Model 1 to Model 2 to Model 3 on the same nested sample, with connecting lines and 95% confidence intervals. These connections indicate specification changes, not time or causal decomposition. Q4 uses one paired sector forest plot with wrapped labels and estimate/N columns. Blue always denotes public; orange denotes private nonprofit. The dashboard uses the same chart roles.

Q4 parameter notation follows the proposal: beta is the public tuition slope, gamma multiplies Private, and phi multiplies log(tuition) x Private; the private nonprofit slope is beta + phi. Delta is reserved for SAT, theta for family income and lambda for RPP in Q1-Q3.

Coefficient figures omit redundant introductory subtitles. Notebook Figures 2 and 8 show only point estimates and institution counts in their numeric columns; error bars retain the full 95% confidence intervals. The dashboard's Q1 and Q4 forest plots omit the right-hand numeric columns; exact estimates, interval bounds and institution counts remain available on hover. Notebook result tables and CSV exports retain the full numerical results.

Notebook figure titles use one shared style: 13 pt bold, top-left aligned at the same figure-relative position. Main labels and legends use about 11 pt, and ticks use 10.5 pt. Figures 2 and 8 use compact 10-inch canvases with 11 pt estimate/N labels and column headings. Figure 7 panel titles use 10 pt with wrapped field names. Footnotes use 9 pt and wrap within the canvas to avoid widening the exported image.

Dashboard typography uses 19 px chart titles, 15 px chart/legend/hover text, 14 px axis ticks, 16 px body and option text, and 15 px notes and control headings. The 16-panel field overview uses 13 px panel titles and 12 px ticks with more vertical space and wrapped field names. Q1/Q4 exact estimates, confidence bounds and N remain on hover.
