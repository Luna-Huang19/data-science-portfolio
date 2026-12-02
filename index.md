# Huang Ziqi — Data Science Portfolio

## About Me

Hi! I am **Huang Ziqi** (MC641033), a graduate student at the University of Macau
studying Data Science. I enjoy turning raw data into clear, meaningful stories
through exploratory analysis and visualization.

## Technical Skills

- **Languages & Tools:** Python, Pandas, NumPy, Matplotlib, Jupyter Notebook, Git/GitHub
- **Data Analysis:** data cleaning, exploratory data analysis (EDA), time-series trends, correlation analysis
- **Visualization:** Matplotlib, Seaborn, Plotly, Dash (learning)
- **Others:** SQL basics, statistics fundamentals

## Project Showcase

### Xiamen Shared-Bicycle Morning Tide (Semester Project, Team 02)

**Research question:** In a dockless bike-share city, is the morning imbalance a
*people* problem or a *bicycle* problem — and can it be measured fence by fence
instead of city by city?

**Data:** 441,350 lock events parsed from 12 source files, 10,517 electronic
fences, 2.85 M GPS pings and 52,933 bicycles, over five weekday mornings
(21–25 Dec 2020, 06:00–10:00).

**My part in the team:** project tracker (task board, risk log, and the "number
freeze" rule — no figure entered a slide unless it existed in a stored artefact
and a second member had reproduced it), plus the front half of the pipeline:
data inventory, trip reconstruction, fence matching and the fence × half-hour
panel that every later analysis reads.

![Eight half-hour frames of one morning](./assets/fig3_xiamen_tidal_evolution.png)

*Figure 5 — eight 30-minute frames of one morning. One shared diverging scale
for all panels: red = net source of bicycles, blue = net sink. The tide does not
"flip" in the middle of the morning; it slides west to east, and the source
fences stop giving before the sink fences stop taking.*

**Findings:**

- 212,680 trips reconstructed from the lock events (+0.02% against the published
  study), with **67.07%** of the 425,360 origin/destination points snapped to a
  fence within 50 m.
- The imbalance is structural, not random: **1,075 fences are net sources and
  1,049 are net sinks**, and the tidal index ω stays below its balanced value in
  **73.5%** of the 1,738 fence × half-hour cells (mean 1.493, median 1.299).
- Source and sink zones form two weakly connected communities — Louvain
  modularity 0.0225, affinity propagation 0.0871 — which is why a single
  city-wide rebalancing rule cannot serve both.
- Demand is forecastable at fence level (r = 0.849) *except* when it matters: on
  the rainy day (23 Dec) the model's R² collapses to −1.47 while trips fall 61.86%.

![Source and sink fences in the morning peak](./assets/fig4_xiamen_source_sink_map.png)

*Source (red) and sink (blue) fences at the morning peak. The pattern is a ring,
not a gradient: the historic centre gives bicycles away and the employment edge
takes them.*

![Tidal index by hour](./assets/fig5_xiamen_omega_by_hour.png)

*Tidal index ω by hour across the five mornings; the dashed line is the balanced
value. The spread between mornings is as informative as the mean.*

![Forecast validation](./assets/fig6_xiamen_forecast_validation.png)

*Fence × half-hour forecast against observed pickups (leave-one-day-out
validation, five folds). The diagonal is perfect prediction; the vertical spread
at the high end is where the model — and the rebalancing decision — is weakest.*

**What the analysis cannot say:** the 50 m snap is a stated choice, not a hidden
one (at 25 m the match rate falls to 53.36%, at 100 m it rises to 76.89%); 47.99%
of trips are matched at both ends, so fence-level counts are lower bounds; and
one week of December in one city is a case study, not a law.

- **Team archive (code, artefacts, report):** available on request — the
  submitted archive contains `run_pipeline.py`, the notebooks, and every figure
  and CSV used above.
- **Demo video (3 min 33 s, pipeline walkthrough):** [watch the member demo](./demo/)
- **Status:** Completed (CISC7204 Semester Project, Class B – Team 02)

### London Housing Market Analysis (1995 - 2020)

**Research question:** How have average house prices in London evolved from 1995 to 2020, and how do price levels differ across boroughs?

![London average house price trend](./assets/fig1_london_price_trend.png)

**Findings:** London's average house price rose from about GBP 76k in 1995 to
GBP 463k in early 2020 (+511%), with a visible dip during the 2008 financial
crisis. The most expensive borough in 2018 was Kensington and Chelsea
(GBP ~1.36M) while the least expensive was North East (GBP ~128k). A mild
positive correlation (r ~ 0.29) exists between borough-level house prices and
monthly crime counts.

![Top 10 London boroughs by average house price (2018)](./assets/fig2_top10_areas.png)

- **Project repository:** [github.com/Luna-Huang19/data-science-project](https://github.com/Luna-Huang19/data-science-project)
- **Status:** Completed

## Repositories

- **Assignment 01 — foundations in practice** (Modules 01–06: acquisition, wrangling, EDA,
  regression, model refinement): [github.com/Luna-Huang19/CISC7204-Assignment01](https://github.com/Luna-Huang19/CISC7204-Assignment01)
- **Assignment 02 — project** (London housing analysis): [github.com/Luna-Huang19/data-science-project](https://github.com/Luna-Huang19/data-science-project)
- **This portfolio** (source of the page you are reading): [github.com/Luna-Huang19/data-science-portfolio](https://github.com/Luna-Huang19/data-science-portfolio)

## Contact

- University of Macau, CISC7204 Data Science and Data Visualization
- Email: mc64103@um.edu.mo
