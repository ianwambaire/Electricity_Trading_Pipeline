# PowerFlow: Electricity Market Analytics and Price Forecasting

PowerFlow brings electricity-market data, weather, price forecasts, and operational monitoring into one application. It focuses on the **Germany-Luxembourg bidding zone (DE_LU)** and helps analysts explore market conditions, inspect unusual events, and assess forecast reliability.

The project combines a reproducible Python data pipeline with machine-learning models, a read-only FastAPI service, and a React dashboard. A Streamlit dashboard is also retained. Prices are expressed in **EUR/MWh**, and pipeline timestamps use **UTC**.

## Dashboard walkthrough

These screenshots from the AWS deployment on 26 December 2026 are stored in this repository. You can review them offline without an account. The dashboard displays East Africa Time (EAT).

### Market overview

The Germany–Luxembourg market history spans January 2019 to November 2026. The dashboard reports **69,121 hourly observations**, **167 missing hours** and **692 flagged anomalies**. Analysts can filter the history by date.

![Executive Overview showing historical price, mean load, observation count, anomalies and coverage](docs/screenshots/overview.png)

### Next-day price forecast

The primary forecast had expired when this screenshot was taken. PowerFlow labeled the **seasonal fallback** and showed that its price inputs were 1.5 hours old. All 24 forecast hours were still ahead, and analysts could export them as a CSV.

![Forecast Intelligence showing the seasonal fallback, input age and hourly prices in EUR/MWh](docs/screenshots/forecast.png)

### Explore the dashboard

Select a screen to open the full screenshot.

| Screen | What to look for |
|---|---|
| [Market Intelligence](docs/screenshots/market.png) | Compare price, demand, wind output and renewable generation over the same five days. |
| [Anomaly Detection](docs/screenshots/anomalies.png) | The chart retains price extremes when sampling the history and plots all 692 anomaly markers independently. |
| [Model Insights](docs/screenshots/models.png) | The production gradient boosting model predicts 24 hourly prices. The linear regression baseline predicts one hour and uses a different evaluation period. |
| [Pipeline Operations](docs/screenshots/operations.png) | The November run and S3 sync succeeded. The latest 20 checks included 18 passes and two warnings. The primary forecast had expired. |
| [Sign-in](docs/screenshots/mfa.png) | The authenticator app prompt shows the second verification step for the analyst account. |

## Problem and purpose

Electricity-price analysis requires demand, generation, weather, and price observations to be aligned across different publication schedules and time resolutions. Missing intervals and delayed inputs can also make a forecast appear more current than its underlying data.

PowerFlow addresses this practical problem by collecting and validating these sources, producing consistent hourly features, evaluating forecasts against simple baselines, and showing data freshness alongside results. Its contribution is an integrated, inspectable analytics workflow for this market.

### Objectives

1. Collect and align electricity prices, load, generation, and weather in a validated hourly dataset.
2. Engineer forecasting features and compare models using chronological evaluation that protects future observations from training.
3. Present market trends, forecasts, anomalies, and model evidence through an accessible dashboard.
4. Track pipeline health, source freshness, and realized forecast errors to support informed human review.

### Scope

The system supports market research and decision support. Trade execution, automated bidding, and profitability evaluation are outside its scope. Results apply to the studied market and evaluation periods; they do not establish performance in other markets.

## What the application provides

| Area | Purpose |
|---|---|
| Market overview | Summarize price, demand, generation, and recent market conditions |
| Forecasting | Inspect the next 24 hourly price predictions and separate historical one-hour evaluation |
| Market analytics | Explore historical prices, load, generation, and weather |
| Anomaly detection | Review flagged unusual market observations |
| Model insights | Inspect model identity, evaluation metrics, and feature influence |
| Pipeline operations | Review source freshness, quality checks, run history, and incidents |
| Account access | Use configured Cognito sign-in and server-verified roles for protected features |

Availability depends on configured access and the reports present in the deployment. Missing or stale inputs are identified explicitly; a retained forecast is not evidence of a fresh forecast.

## System architecture

[![PowerFlow architecture from ENTSO-E and Open-Meteo through Prefect, S3, validation, feature engineering and forecasting to FastAPI and React](docs/architecture.png)](docs/architecture.png)

Prefect collects market and weather data. The pipeline stores raw observations, cleaned hourly records and model features in S3 in the hosted configuration. FastAPI serves forecasts and analytics to the React dashboard. The local pipeline uses filesystem storage by default.

1. **Ingest:** Retrieve historical data or append newly published observations using a separate timestamp watermark for each source.
2. **Clean and validate:** Align observations in UTC, check duplicates and hourly continuity, and build the Silver dataset. Complete sets of four quarter-hour prices are averaged into hourly prices after the October 2025 market transition.
3. **Engineer features:** Build 31 model inputs covering calendar patterns, recent prices and load, lagged values, rolling statistics, generation, renewable share, and weather.
4. **Predict and report:** Verify frozen model releases, generate forecasts, detect anomalies, and record feature influence and realized errors.
5. **Serve and monitor:** Expose reports through FastAPI and dashboards while recording pipeline runs, quality checks, incidents, and stage durations.

The Prefect deployment is configured for incremental execution at **45 minutes past each hour, UTC**. Routine inference does not retrain the models. Research and model-selection commands run separately.

## Data and methodology

**Market data:** ENTSO-E prices, actual load, and generation by production type for DE_LU. The default historical rebuild covers 1 January 2019 to 30 September 2025; dates are configurable.

**Weather:** Open-Meteo historical hourly weather at Berlin coordinates: temperature, relative humidity, wind speed, cloud cover, and shortwave radiation. This single location is a simplified representation of weather across the market.

**Data layers:** Raw extracts are retained under `data/raw/`, aligned observations under `data/processed/`, engineered features under `data/features/`, and generated outputs under `data/reports/`. See the [data guide](data/README.md) and [artifact policy](artifacts/README.md).

### Forecasting models

| Model release | Role | Evaluation approach |
|---|---|---|
| Ordinary Linear Regression with scaling | Frozen one-hour forecast and historical evaluation | Expanding development folds for 2022-2024; final holdout in 2025 |
| Histogram Gradient Boosting with 24 direct outputs | Separate next-24-hour forecast | Training targets before January 2026; validation before May 2026; test issue times from May 2026 |

Development workflows also compare Random Forest, Gradient Boosting, and XGBoost. Model selection uses development data; final holdout results are reserved for reporting. The 24-hour workflow matches targets by their exact future UTC timestamps and prevents labels from crossing split boundaries.

Operational 24-hour inference checks recent market history and obtains matching issue-hour weather from Open-Meteo's Forecast API. It records weather provenance separately from historical observations. Future weather at horizons +1 to +24 is not used. If required inputs are missing or stale, issuance is withheld and the previous valid report is preserved with its original timestamps.

### Recorded evaluation results

The frozen one-hour release was evaluated on **6,552 hourly targets from 1 January to 30 September 2025**, after training on targets before 2025.

| Approach | MAE (EUR/MWh) | RMSE (EUR/MWh) | R² |
|---|---:|---:|---:|
| Ordinary Linear Regression | 10.79 | 18.89 | 0.879 |
| Persistence: repeat the known price | 14.44 | 23.54 | 0.813 |
| Daily seasonal naive | 26.03 | 40.52 | 0.445 |

The model reduced RMSE by **19.76% against persistence** on this holdout. The separate 24-hour release records test MAE of **31.12 EUR/MWh** and RMSE of **44.18 EUR/MWh**, compared with persistence RMSE of **88.01 EUR/MWh**. These releases use different horizons and test periods, so their scores should be interpreted separately.

MAE measures average absolute error; RMSE gives greater weight to large errors; R² measures explained target variation. Values come from the generated `final_holdout_metrics.csv`, `final_holdout_baselines.csv`, and `next24h_release_manifest.json`. Generated reports and model binaries may be absent from a fresh clone. These are recorded offline evaluation results, not a claim about current production accuracy.

## Technology

- **Data and models:** Python 3.14, pandas, scikit-learn, XGBoost, MLflow.
- **Application:** React, TypeScript, Vite, Tailwind CSS, Recharts, FastAPI; retained Streamlit and Plotly dashboard.
- **Operations:** Prefect 3, SQLite, Amazon S3, EC2, Nginx, and Cognito.
- **Development:** pytest, frontend tests, GitHub Actions, and Docker Compose.

## Run locally

### 1. Install and configure

```bash
git clone https://github.com/ianwambaire/Electricity_Trading_Pipeline.git
cd Electricity_Trading_Pipeline
python3.14 -m venv venv
source venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements-dev.txt
cp .env.example .env
```

On Windows PowerShell, activate with `venv\Scripts\Activate.ps1`.

Set `ENTSOE_API_KEY` in `.env` before ingestion. Use the template for optional S3 storage, alerts, and authentication settings. Keep credentials out of version control. The React application also needs the public Cognito configuration described in the [frontend guide](frontend/README.md); public client settings do not replace backend authorization.

A fresh clone does not include working datasets, operational databases, or every trained model. Ingestion needs network access and an ENTSO-E key. The recurring flow also requires the approved frozen models and feature contracts described in the [artifact policy](artifacts/README.md). Restore approved release artifacts before running inference; collecting data alone does not create those releases.

### 2. Prepare data and run the pipeline

Start Prefect in one terminal:

```bash
source venv/bin/activate
prefect server start --host 127.0.0.1
```

In another terminal with the virtual environment active:

```bash
export PREFECT_API_URL=http://127.0.0.1:4200/api
python src/orchestration/run_entsoe_pipeline.py --mode historical
```

The historical command uses the configured date range. For subsequent updates:

```bash
python src/orchestration/run_entsoe_pipeline.py --mode incremental
```

Local storage is the default. Optional `--start-date`, `--end-date`, and `--storage-backend local|s3` arguments are documented in the [technical reference](docs/technical_reference.md).

### 3. Start the application

Run the read-only API from the repository root:

```bash
PYTHONPATH=src python -m uvicorn api.app:app --host 127.0.0.1 --port 8000
```

Use the [API authentication guide](docs/api_authentication.md) to configure protected endpoints. In a separate terminal:

```bash
cd frontend
npm ci
npm run dev -- --host localhost --port 5175 --strictPort
```

Open [localhost:5175](http://localhost:5175). The development server proxies `/api` requests to FastAPI. Reports must exist for their corresponding views to show data.

To use the retained Streamlit dashboard instead:

```bash
streamlit run src/dashboard.py
```

## Testing

Run backend checks from the repository root with the virtual environment active:

```bash
python -m pytest -q --release-gating
```

Run frontend checks from `frontend/`:

```bash
npm test
npm run lint
npm run build
```

## Continuous integration and release checks

The [project repository](https://github.com/ianwambaire/Electricity_Trading_Pipeline) uses `main` as its release source. [GitHub Actions](.github/workflows/ci.yml) checks pushes to `main` and pull requests targeting it. The [run history](https://github.com/ianwambaire/Electricity_Trading_Pipeline/actions) ties each result to a commit.

- **Python release gate** verifies model files against recorded SHA-256 hashes, runs the release tests and checks production imports. This catches accidental changes to the trained models.
- **Isolated environments** check the API and orchestration dependencies separately so missing runtime dependencies surface before deployment.
- **Frontend checks** cover React tests, the production build and a dependency audit.
- **Historical verification** runs on demand through a [separate workflow](.github/workflows/historical-verification.yml). Reproducing the full suite requires archived evidence and fixtures outside the public checkout.

[CI run 30](https://github.com/ianwambaire/Electricity_Trading_Pipeline/actions/runs/51930609853) passed the Python, API and orchestration jobs but failed the frontend dependency audit. The subsequent lockfile update passed the local frontend tests, lint, production build and audit with zero reported vulnerabilities.

**All four jobs passed in [GitHub Actions run 31](https://github.com/ianwambaire/Electricity_Trading_Pipeline/actions/runs/51931062724)** for commit `7d568ee` on `main`. The Python 3.14 release gate, isolated API runtime and security checks, production orchestration import checks, and React tests and production build all passed. The frontend job also passed `npm audit --audit-level=high`.

## Deployment and reproducibility

PowerFlow was deployed at [powerflowenergy.dev](https://powerflowenergy.dev). The AWS server is stopped. The [dashboard walkthrough](#dashboard-walkthrough) is available offline. The repository includes EC2/Nginx deployment configuration, separate API and orchestration dependencies, and backup and recovery procedures.

- [API deployment](docs/api_ec2_deployment.md): installation, service configuration, HTTPS routing, validation, and rollback.
- [Production recovery](docs/production_recovery_runbook.md): backups, restoration, and presentation evidence.
- [API authentication](docs/api_authentication.md): identity settings and server-side access rules.
- [Technical reference](docs/technical_reference.md): extended pipeline, storage, model-development, and operational commands retained from the previous README.

### Release preparation and delivery

The [release preparation guide](deploy/preflight/LOCAL-RELEASE.md) describes how to validate the React build, public settings and API dependencies before packaging. The tool defaults to a dry run. Deployment requires a separate operator step. The repository includes scripts for [staging activation](deploy/staging/activate-staging.sh) and [rollback](deploy/staging/rollback-staging.sh).

The [production publisher](deploy/production-publication/README.md) checks forecast inputs and run records before publishing snapshots for the read-only API. It verifies all 24 target hours and tracks forecast expiry independently of pipeline success. This explains how the dashboard can show a successful historical run alongside an expired forecast.

### Version evidence

The [October stable tag](https://github.com/ianwambaire/Electricity_Trading_Pipeline/tree/powerflow-stable-2026-10) identifies the historical baseline at `f3e7b60`. The exact commit deployed for the December screenshots remains unverified. The [one-hour model manifest](artifacts/models/final_model_release_manifest.json) and [24-hour model manifest](artifacts/models/releases/next24h/next24h_release_manifest.json) record the model releases used for offline evaluation.

## Repository layout

```text
frontend/             React application and frontend tests
src/api/              Read-only FastAPI service
src/ingestion/        ENTSO-E and Open-Meteo collection
src/processing/       Silver and Gold dataset construction
src/models/           Research, frozen-model inference, and reports
src/monitoring/       Operational monitoring
src/scheduled_pipeline.py  Primary Prefect flow
data/                 Data layers, samples, and generated reports
artifacts/            Model releases, manifests, and artifact policy
database/             SQLite schema
tests/                Backend and pipeline tests
docs/                 Setup, security, deployment, and recovery guides
deploy/               Deployment configuration and review records
notebooks/            Optional Colab training workflow
```

Legacy EIA/California code remains under `src/legacy/` for reference. It is separate from the active DE_LU pipeline.

## Limitations and future work

Forecast errors are larger during extreme-price events. Source gaps and publication delays can prevent fresh issuance. Operational issue-hour weather differs from the historical weather used in development, and Berlin weather provides limited geographic coverage. Feature influence describes model associations rather than causal effects.

Future work should evaluate extreme-price performance, wider weather coverage, and issue-time weather forecasts under controlled chronological comparisons. Longer production monitoring should assess realized error and weather-source calibration before any model replacement. Model review and promotion remain controlled steps.

## Access and licence

The walkthrough is available without credentials. Reproducing the full system requires approved data and model artifacts and an authorized account for protected features. No repository-wide licence file is currently included; reuse permissions should be clarified with the author. Upstream data remains subject to its providers' terms.

## Author Oversight and Use of AI-Assisted Tools

OpenAI Codex assisted with restructuring and refining this README. Project descriptions and numerical results were checked against repository code, configuration, reports, and model manifests. The project author remains responsible for reviewing the documentation and the submitted work.
