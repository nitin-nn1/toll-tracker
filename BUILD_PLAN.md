# Build Plan: DFW Toll Tracker & Commute Optimizer

## Goal

Every weekday, answer one question: **what's the cheapest sensible way to drive from work to home right now, and would leaving a little later save money?**

The system will:

1. Collect real toll prices: published NTTA rates for Dallas, and live dynamic prices from Washington State (WSDOT) until a source for Dallas TEXpress prices is found.
2. Store that history in a database, and land the raw data in a lakehouse, using **Data Factory in Microsoft Fabric** to ingest and orchestrate, **Azure Databricks** to transform, and **Fabric** with **Power BI** for analytics.
3. Use a model to **predict** dynamic toll prices for the next hour.
4. Compare candidate routes on **total cost** (tolls plus the value of your time) and recommend one.
5. Show the recommendation on a web dashboard and on an **Arduino LCD** on the desk.

## Two versions

| Version | Phases | Result |
|---|---|---|
| **Version 1: ship this first** | 1 to 3, plus "Ship version 1" | A scheduled, monitored, tested data pipeline on Fabric and Databricks with a Power BI report. It's a complete data engineering project on its own. |
| **Version 2: extras** | 4 to 7 | Route optimizer, price prediction, web app and Arduino display. |

Don't start version 2 until version 1 is published.

## Architecture

```
WSDOT toll API ───┐
NTTA rate tables ─┴─> Fabric Data Factory pipelines (scheduled ingest, orchestration, alerts)
                         │                                   │
                         ▼                                   ▼
            ADLS Gen2 (raw JSON, bronze)        Database (serving: latest prices)
                         │                                   │
                         ▼                                   │
            Azure Databricks (PySpark, Delta Lake)           │
            bronze ─> silver (clean) ─> gold (features)      │
                 │                          │                │
                 ▼                          ▼                ▼
      Fabric mirrored catalog        Predictor (PyTorch) + Route Optimizer
      (SQL analytics endpoint,                    │
       Power BI reports)                          │
                              ┌───────────────────┼──────────────┐
                              ▼                   ▼              ▼
                       Web dashboard        REST endpoint   Serial bridge
                       (Streamlit)        (/recommendation) ─> Arduino LCD
```

In Phases 1 and 2 a local Python collector does the ingestion. The Fabric pipelines take over in Phase 3. The serving database and everything below the gold tables on the right-hand side belong to version 2.

## Ground rules

- **No personal addresses in the repo.** Work and home locations go in a local `.env` file (already ignored by `.gitignore` once added) or GitHub Secrets, never in code.
- **API keys stay out of code.** Same rule: `.env` locally, secrets in the cloud.
- **Respect data sources.** Check the TollGuru plan's request limits and cache responses. Before scraping TEXpress, read the site's terms of use; if scraping isn't allowed, use only API data for dynamic lanes.
- **Label the data honestly.** WSDOT prices are from Washington State. Tables, reports and the README must say so, and never present them as Dallas prices.
- **Every phase ends with something that runs**, plus a short README update.
- **Keep Azure costs near zero.** Single-node Databricks cluster with auto-terminate (10-15 minutes), jobs only during or after commute windows, the Fabric trial capacity first (60 days) and then a small pay-as-you-go capacity that stays paused when idle, and a budget alert on the subscription.

---

## Phase 1: Real data collection

**Goal:** replace the hardcoded rates in `Toll-Test.py` with real prices from two free sources.

| Source | Type | What it gives |
|---|---|---|
| [NTTA rate tables](https://www.ntta.org/sites/default/files/2025-06/NTTAS_2025-2027_Toll%20Rate%20Tables.pdf) (PDF) | Fixed tolls, Dallas | TollTag and ZipCash rate per gantry and axle count, July 1, 2025 through June 30, 2027 |
| [WSDOT toll API](https://wsdot.wa.gov/traffic/api/) (JSON) | Dynamic tolls, Washington State | Current price per toll trip, with road, direction and start and end locations |

- [ ] Add `.env` and `data/` to `.gitignore`, then add `requirements.txt` and a `.env.example` (`WSDOT_ACCESS_CODE`).
- [ ] Request the free WSDOT access code by email.
- [ ] Put the NTTA two-axle rates in `data_static/ntta_rates_2025_2027.csv` (road, gantry name, gantry code, TollTag rate, ZipCash rate, effective from, effective to), and load that file in `setup_db.py` instead of the sample rates.
- [ ] Write `collector/wsdot_client.py`: call `GetTollRatesAsJson` and return clean rows. Three details from the WSDOT documentation:
  - `CurrentToll` is in **cents**. Check this against a live response.
  - A **negative** toll means "not available". Store it as null, not as a price.
  - Timestamps look like `/Date(928174800000-0700)/`. Convert them to UTC.
- [ ] Test `GetTripRatesByDateAsJson` with a few date ranges to learn how far back the history goes. If it goes back far enough, use it to backfill Phase 2.
- [ ] Add basic error handling and logging (bad responses, timeouts, rate limits).
- [ ] Write pytest tests for the three parsing rules above, using a saved sample response.
- [ ] In the background: ask TxDOT (public records request) and the LBJ/NTE operator for past TEXpress prices.

**Done when:** one command prints current WSDOT prices, and another looks up the real rate for any NTTA gantry.

## Phase 2: Price history

**Goal:** collect a history worth processing.

- [ ] Extend the schema: `ntta_rates` and `toll_prices` (source, state, road, trip name, direction, price in dollars, price time in UTC, collected time in UTC).
- [ ] Save every raw API response as JSON to `data/raw/source=wsdot/date=YYYY-MM-DD/`; Phase 3 moves this to Azure Data Lake Storage.
- [ ] Run the collector every 15 minutes during weekday commute windows in **Pacific time**, using cron locally.
- [ ] Stay on SQLite; a cloud database is only needed in Phase 6.
- [ ] Add data checks: no duplicate rows for the same trip and price time, no negative prices after cleaning, and an alert when a collection run is missed.

**Done when:** one full week of collection has run without a gap you can't explain. Keep it running while you build Phase 3; the model in Phase 5 needs several weeks.

## Phase 3: Lakehouse pipeline (Microsoft Fabric and Azure Databricks)

**Goal:** ingest with Data Factory in Fabric, process the history in a medallion lakehouse on Databricks, and serve analytics from Fabric, the way a production data platform would.

**Before starting:** Phase 2 should be collecting data, and the Databricks notebooks should run by hand on sample JSON. Use what's left of the 60-day Fabric trial started in [GETTING_STARTED.md](GETTING_STARTED.md). If it has run out, use a small pay-as-you-go capacity and pause it when idle.

**Storage and workspaces**

- [ ] Create an Azure Data Lake Storage Gen2 account with `bronze`, `silver` and `gold` containers. Use a service principal or managed identity; keys stay in `.env` or Key Vault.
- [ ] Upload the NTTA rates CSV to `bronze`. It changes every two years, so it doesn't need a schedule.
- [ ] **Azure Databricks workspace:** connect it to the storage account with a Unity Catalog external location.
- [ ] **Fabric workspace:** assign the trial capacity and connect the workspace to Git so pipeline definitions are versioned in `fabric/`.
- [ ] Load the Phase 2 `data/raw/` history into `bronze` once, as a backfill.

**Ingestion (Data Factory in Fabric)**

- [ ] `pl_ingest_tolls`: call the WSDOT API every 15 minutes during commute windows and land the raw JSON in `bronze`, partitioned by date. Once it runs reliably, turn off the Phase 2 schedule so the API isn't called twice.
- [ ] Start with one hardcoded source. Once that works, drive it from a small control table of sources (`Lookup` then `ForEach`), so a Dallas source can be added later by adding a row.
- [ ] Set retries and timeouts on the API call, and send an email or Teams alert on the failure path.

**Transformation (Azure Databricks)**

- [ ] `lakehouse/01_bronze_to_silver` (PySpark): read the raw JSON with a defined schema, convert cents to decimal dollars and timestamps to UTC (plus a local-time column), turn negative tolls into null with an `is_available` flag, drop duplicates, and send malformed rows to a quarantine table. Write the **Delta** tables `silver.toll_prices` and `silver.ntta_rates`.
- [ ] `lakehouse/02_silver_to_gold` (PySpark): build `gold.price_features` (time of day, day of week, segment, direction, lag prices, rolling averages, holiday flag) and `gold.daily_toll_summary` (average, lowest and highest toll per road, direction and 15-minute slot).
- [ ] Make both notebooks **incremental** (process only new dates with Delta `MERGE`), and combine them in one Databricks Job.
- [ ] Data quality checks in the job: row counts per run, and null and range checks that fail the job.

**Orchestration (Data Factory in Fabric)**

- [ ] `pl_process_tolls`: after each commute window, run the Databricks Job with the **Azure Databricks activity**, passing the run date as a parameter, and alert if it fails.

**Serving (Fabric)**

- [ ] Add a **mirrored Azure Databricks catalog** item so the gold tables are readable in Fabric without copying them. Keep gold as regular Delta tables, because streaming tables and tables with row or column security aren't mirrored.
- [ ] Create SQL views over the gold tables, for example `vw_avg_toll_by_slot` and `vw_peak_vs_offpeak`. Save the scripts in `fabric/sql/`.
- [ ] Build a one-page Power BI report on the gold tables: average toll by time of day, peak against off-peak, and pipeline freshness.
- [ ] Write `docs/lakehouse.md`: diagram, table definitions, how incremental loads work, monthly Azure and Fabric cost observed.

**Done when:** the two Fabric pipelines take new toll data from the API to the gold tables without manual steps, and a Fabric SQL view answers "average toll by time of day" in one query.

## Ship version 1

**Goal:** turn a working pipeline into something a hiring manager can understand in a few minutes. If you're still on the Fabric trial, do this before it ends.

- [ ] **Tests and CI:** pytest for the parsing and PySpark logic, plus linting, run by GitHub Actions on every push.
- [ ] **Prove it's reliable:** run the same day twice and show that row counts don't change. Break the API call on purpose and capture the alert.
- [ ] **Capture the evidence:** screenshots of both Fabric pipelines, the Databricks Job, the tables and the report, plus a short screen recording. The trial capacity goes away, so these keep the project presentable.
- [ ] **README:** what it does, the architecture diagram, how to run it, the screenshots, and real numbers (rows processed, run time, success rate, monthly cost).
- [ ] **Design decisions** in `docs/decisions.md`: why bronze, silver and gold, why both Fabric and Databricks, how incremental loads work, what broke, and what would change at 100 times the data.
- [ ] Add the project to the resume and portfolio, using only numbers measured above.

**Done when:** someone who has never seen the project can follow the README, and you can explain every design decision without notes.

---

# Version 2: extras

## Phase 4: Route optimizer (rules first, no AI yet)

**Goal:** a working recommendation for a Dallas commute before any prediction.

- [ ] Pick a source for Dallas routes and drive times. Options: the TollGuru API (schema and Postman collection are already in the repo), or a few hand-defined routes priced by adding up NTTA gantry rates.
- [ ] Add `WORK_LOCATION` and `HOME_LOCATION` to `.env`.
- [ ] Add TEXpress prices only if the operator shares data or the site's terms allow reading them.
- [ ] Define total cost per route: `toll + (duration_minutes / 60) * value_of_time`, where `value_of_time` is a setting in dollars per hour.
- [ ] Rank the current route options and return the best one with a one-line reason ("Saves $3.10 for 6 extra minutes").
- [ ] Add a "leave later?" check: compare leaving now against leaving in 15 or 30 minutes, using current prices for now. This needs dynamic Dallas prices, so skip it until a source exists.
- [ ] Write unit tests for the cost function and ranking (pytest).

**Done when:** `python recommend.py` prints the best route and the reason.

## Phase 5: AI price prediction

**Goal:** predict dynamic toll prices for the next hour, and prove the model beats simple guesses. Train on the WSDOT history first; Dallas needs its own data and its own model.

- [ ] Features: read from the `gold.price_features` Delta table built in Phase 3 (time of day, day of week, segment, direction, recent prices (lags), holidays).
- [ ] **Baselines first:** (1) same time last week, (2) average price for that time slot. Record their error.
- [ ] Model: start with a small PyTorch model (MLP on the features above); try a sequence model (LSTM/GRU) only if it beats the MLP.
- [ ] Evaluate on the most recent weeks held out (time-based split, never shuffled). Report MAE in dollars against both baselines.
- [ ] Optional: train and log runs in Databricks with MLflow (parameters, MAE, model artifact) instead of locally.
- [ ] Once there is Dallas price history, plug predictions into the Phase 4 "leave later?" check, so it uses predicted prices for 15, 30 and 60 minutes out.
- [ ] Write the results to `docs/model_results.md`: data size, baselines, model error, what to try next.

**Done when:** the model's MAE beats both baselines on held-out weeks, or `docs/model_results.md` explains why it doesn't.

## Phase 6: Dashboard, API and deployment

**Goal:** make it run on its own in the cloud.

- [ ] Streamlit dashboard: current recommendation, route comparison table, price history chart, predicted prices for the next hour.
- [ ] Small FastAPI endpoint `GET /recommendation` that returns JSON (used by the Arduino bridge).
- [ ] `Dockerfile` for the app; `docker compose` for app plus database locally.
- [ ] Extend the version 1 GitHub Actions workflow to build the Docker image.
- [ ] Deploy to Azure (Container Apps or App Service), with the database on Azure SQL or PostgreSQL and secrets in app settings.
- [ ] Extend `pl_ingest_tolls` to also write the latest snapshot to the serving database, once that database is in Azure.
- [ ] Dashboard history and charts read from the Fabric SQL views, or directly from Databricks SQL if there is no Fabric capacity after the trial. The live recommendation keeps reading the serving database for low latency.

**Done when:** the dashboard is live at a URL and updates without a laptop running.

## Phase 7: Arduino LCD display

**Goal:** a desk display that shows the recommendation at a glance.

**Hardware note:** the ELEGOO *Basic* Starter Kit for UNO doesn't appear to include an LCD. A 16x2 LCD1602 with an I2C backpack (4 wires: VCC, GND, SDA, SCL) is the simplest add-on. The Uno also has no Wi-Fi, so it gets data over USB serial from a computer.

- [ ] `hardware/lcd-display/` PlatformIO project (UNO, `LiquidCrystal_I2C` library).
- [ ] Line 1: best route and toll, for example `PGBT  $4.85`. Line 2: advice, for example `Leave 15m: -$2`.
- [ ] Optional: RGB LED for price tier (green, yellow, red) and buzzer when a predicted spike is coming (kit lessons 4 and 6).
- [ ] `bridge/serial_bridge.py`: polls `GET /recommendation` every minute and writes a short message over serial; the sketch parses it and updates the screen.
- [ ] Later upgrade: an ESP32 board with Wi-Fi could call the API directly and drop the computer.

**Done when:** the LCD shows the live recommendation during the evening commute window.

---

## Target project structure

```
toll-tracker/
├── collector/          # WSDOT client, scheduler entry point (TollGuru client in version 2)
├── data_static/        # NTTA rate table as CSV
├── db/                 # schema, setup, data checks
├── lakehouse/          # Databricks notebooks/jobs: bronze -> silver -> gold (Delta)
├── fabric/             # Fabric pipeline definitions (Git-synced) and SQL views over the gold tables
├── optimizer/          # cost function, route ranking
├── model/              # features, baselines, training, evaluation
├── app/                # Streamlit dashboard + FastAPI endpoint
├── bridge/             # serial bridge to the Arduino
├── hardware/lcd-display/   # PlatformIO project
├── tests/
├── docs/               # lakehouse.md, decisions.md, model_results.md
├── Dockerfile
├── requirements.txt
├── .env.example
└── BUILD_PLAN.md
```

## Suggested order

Learn the tools first with [GETTING_STARTED.md](GETTING_STARTED.md). Then move on when each "Done when" line is true, not by the calendar.

| Step | Work |
|---|---|
| 1 | Phase 1, then start the Phase 2 collector and leave it running |
| 2 | While it collects: write and test the two notebooks by hand on Databricks Free Edition with the saved JSON |
| 3 | Set up Fabric capacity and Azure: storage, Databricks, then `pl_ingest_tolls` |
| 4 | Databricks Job, `pl_process_tolls`, mirrored catalog, SQL views and Power BI report |
| 5 | **Ship version 1** |
| 6 | Version 2, in any order that's interesting. Phase 5 only needs the WSDOT history. |

## What this project demonstrates

Write resume bullets only for phases that are actually done and running.

| Phase | Skills shown |
|---|---|
| 1-2 | Python, REST APIs, SQL, scheduling, data quality checks, pytest |
| 3 | Azure Data Lake Storage Gen2, Azure Databricks, PySpark, Delta Lake (medallion, incremental `MERGE`), Databricks Jobs, Unity Catalog, Microsoft Fabric (Data Factory pipelines, mirrored catalog), Power BI |
| Ship version 1 | GitHub Actions CI, idempotent loads, monitoring and alerting, technical documentation |
| 4 | Cost modeling |
| 5 | PyTorch, feature engineering, baselines, time-based evaluation (MAE), optional MLflow |
| 6 | FastAPI, Streamlit, Docker, Azure deployment |
| 7 | Arduino / embedded C++, serial communication |
