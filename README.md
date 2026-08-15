# GridSense: Power Grid Demand Forecasting & Risk Signal Analysis

An investigation into forecasting electricity demand across India's regional power grids, and testing whether derived risk indicators can predict real grid shortage events.

## Project Summary

GridSense started as an attempt to build a full decision-support platform for power grid operators: demand forecasting, a composite "Grid Health Index," and rule-based operational recommendations. What it became, through rigorous testing at every stage, is something more specific and more honest: **a validated demand forecasting pipeline, a documented investigation into why simple risk proxies fail to predict real grid shortages, and a decision engine deliberately scoped to the one signal that survived that investigation** — rather than the originally planned 6-factor weighted scoring model.

This README documents the full journey, including the parts that didn't work, because the negative results are as much a finding as the positive ones.

## Data

**Source**: [POSOCO/Grid-India daily demand & generation data](https://robbieandrew.github.io/india/) (CC BY 4.0), a maintained aggregation of Grid-India's daily Power Supply Position reports.

- Daily granularity, 2013–present, ~4,950 days
- 5 regions: Northern, Western, Southern, Eastern, North-Eastern
- Fields used: demand met, peak shortage, maximum demand, wind/solar generation

**Weather**: [Open-Meteo Historical API](https://open-meteo.com/), daily temperature/humidity/precipitation for one representative city per region (Delhi, Mumbai, Chennai, Kolkata, Guwahati), 2014–2026.

### Data quality decisions

- **Cut the dataset to 2014 onward.** 97 of 112 total missing report-days across the full history were concentrated in 2013 alone (POSOCO's reporting pipeline was still stabilizing). 2014 onward has only ~15 missing days per region across 12+ years.
- **Fixed a silent-zero bug**: an early version of the pipeline filled missing renewable generation with 0 instead of leaving it as unreported (`NaN`). This would have taught downstream models a false "renewables often crash to zero" pattern. Fixed to let missingness propagate correctly.
- **Missing days are kept as explicit flagged rows**, not dropped, so lag/rolling features correctly detect gaps rather than silently computing across them.

## Part 1: Demand Forecasting

Five model families were benchmarked on next-day demand forecasting for Northern region, using a chronological (not random) train/test split — trained on data through 2023, tested on 2024 onward — to avoid leaking future information into training.

| Model | MAPE |
|---|---|
| SARIMAX (rolling 1-step, +holiday +lag) | **3.21%** |
| SARIMA (rolling 1-step, no exogenous) | 3.27% |
| Prophet + lag_1 regressor | 3.33% |
| Linear Regression (lag + rolling + calendar features) | 3.37% |
| LSTM (30-day sequence) | 3.96% |
| XGBoost (tuned) | 4.45% |
| XGBoost (default) | 5.21% |
| Prophet (no lag regressor) | 7.67% |
| SARIMA (blind multi-step forecast, no rolling update) | 23.22% |

### Key finding: access to recent real data mattered more than model architecture

Every model that had access to a true recent observed value (via a lag feature, an added regressor, or a rolling 1-step-ahead update) converged to a tight band of **3.2–4.0% MAPE**, regardless of whether the underlying method was a simple linear model or a neural network. Every model that lacked that access (Prophet without a lag regressor, SARIMA forecasting blind many steps ahead) performed dramatically worse (7.7%–23.2%).

**Interpretation**: this forecasting problem is dominated by a strong, near-linear day-to-day persistence in demand. Model sophistication added little once that dominant signal was available; it mattered enormously when it wasn't. Feature importance from the tuned XGBoost model confirms this directly — `demand_lag_1` alone accounted for 58% of total feature importance.

**Production model chosen**: SARIMAX (rolling), deployed across all 5 regions.

| Region | MAPE |
|---|---|
| WR | 2.14% |
| SR | 2.23% |
| ER | 3.16% |
| NR | 3.21% |
| NER | 3.71% |

## Part 2: Risk Signal Investigation

The original plan called for a composite "Grid Health Index" combining six weighted risk factors (peak risk, renewable reliability, weather severity, forecast uncertainty, demand growth, reserve margin) into a single 0–100 score per region, with example weights like "Peak Risk 25%, Renewable Reliability 20%..."

Before building this, each candidate component was tested against **`peak_shortage_mw`** — POSOCO's real, recorded field for days when the grid failed to meet demand. This is ground truth, not a proxy.

### Peak Risk (demand percentile within region)

**First attempt** (percentile vs. full 2014–2026 history) produced a result **backwards** from expectation: higher "peak risk" days had *fewer* real shortages (67% → 26% across risk buckets). Diagnosis: India's grid capacity grew substantially over this period — the shortage rate itself fell from **97% of days in 2014 to ~14% by 2025**. Comparing a day against 12 years of history conflated two different eras of infrastructure.

**Fixed version** (percentile vs. trailing 2-year window only) corrected the direction (44.5% → 51.1% → 48.5% → 54.5% across buckets) but remained a **weak** predictor — a real, consistent signal, but far from a strong one.

### Weather Severity (temperature percentile deviation from regional normal)

Temperature correlates moderately with demand itself (r = 0.22–0.39 across regions, confirmed before building anything on top of it). But tested against real shortages, weather severity showed **no relationship at all** (52.1% → 50.8% → 50.0% → 52.6% across buckets — flat). Splitting into heat-specific and cold-specific extremes also showed no meaningful lift (48.6% hot vs. 56.9% cold vs. 51.1% normal — noise, not signal).

### Forecast Uncertainty (rolling 14-day mean absolute forecast error)

Also flat against real shortages (16.2% → 19.7% → 16.3% → 17.6% — no trend).

### Combined model

A logistic regression predicting real shortage occurrence from all three components together achieved **AUC = 0.598** — barely above the 0.5 random-guessing baseline, and well below the ~0.7+ threshold generally considered a usable predictive signal.

### Conclusion

**None of the three risk components — individually or combined — meaningfully predict documented grid shortages, using only publicly available demand, weather, and forecast-error data.** This is a real, tested finding, not a modeling failure. The most likely explanation: grid shortages are driven predominantly by **supply-side factors** — generation plant outages, fuel/coal supply disruptions, transmission equipment failures — none of which are observable in public demand-side data. Demand level and weather affect *how much power is needed*; they do not capture *whether the supply side can deliver it*.

## Part 3: Decision Engine

Given the Part 2 findings, the Decision Engine was deliberately designed around only the validated signal, rather than the original 6-factor weighted scoring concept.

**Design principle**: `peak_risk_recent` (demand percentile vs. the region's own trailing 2-year window) and short-term demand trend are the only two inputs that *gate* the risk tier, since they're the only components shown to carry real (if weak) predictive relationship with shortages. Weather severity and forecast uncertainty are surfaced only as **contextual explanation** — added to the recommendation text when relevant — never as triggering conditions, since Part 2 showed neither reliably predicts real shortage outcomes on their own.

**Logic**:
- **High**: demand in the top 10% of the region's last 2 years, AND rising >2% over the last 3 days
- **Elevated**: demand in the top 10%, OR (top 25% AND rising >2%)
- **Normal**: otherwise

Each flagged day gets a plain-language explanation (e.g. "demand is in the top 5% of this region's last 2 years; demand has risen 10.7% over the last 3 days; temperatures are unusually high for this region") and a corresponding operational recommendation.

### Validation: does it fire on real, sensible events?

Applied across all 5 regions for the 2024+ test period:

| Tier | Count |
|---|---|
| Normal | 3,200 |
| Elevated | 912 |
| High | 598 |

High-tier days show a clear, sensible seasonal pattern rather than firing arbitrarily:

- **Northern, Eastern, and North-Eastern regions**: High-tier days cluster in **March–May 2024**, India's pre-monsoon heatwave season, and correctly include "temperatures are unusually high" in the explanation.
- **Southern and Western regions**: High-tier days appear mostly in **January 2024**, and correctly *omit* any heat-related explanation, since these are winter dates with no elevated temperature signal.

This — the explanation text only mentioning weather when weather is actually elevated for that specific day and region — is evidence the engine is conditioning on real underlying patterns rather than firing generically.

## Honest Scope of What GridSense Can Claim

- ✅ **Accurate next-day demand forecasting**, validated across 5 regions and multiple model families, with an honest apples-to-apples comparison methodology
- ✅ **A rigorously tested risk-signal investigation**, with a clear, data-backed explanation for why the tested signals don't predict shortages
- ❌ **Not** a shortage/outage prediction system — this was tested and found unsupported by available data
- ❌ Does not incorporate supply-side data (generation outages, fuel logistics), which would likely be necessary for genuine shortage prediction

## What's Not Yet Built

- Interactive dashboard (Streamlit)
- Scenario simulator ("what if tomorrow is 3°C hotter?")

## Tech Stack

Python · pandas · scikit-learn · statsmodels (SARIMAX) · Prophet · XGBoost · TensorFlow/Keras (LSTM) · Open-Meteo API

## Data Sources

- [POSOCO/Grid-India daily dataset](https://robbieandrew.github.io/india/) (CC BY 4.0)
- [Open-Meteo Historical Weather API](https://open-meteo.com/)
