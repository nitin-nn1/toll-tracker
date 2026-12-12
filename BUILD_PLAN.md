# Build Plan: DFW Toll Tracker & Commute Optimizer

## Goal

Every weekday, answer one question: **what's the cheapest sensible way to drive from work to home right now, and would leaving a little later save money?**

The system will:

1. Collect real toll prices for DFW routes (static NTTA tolls and dynamic TEXpress prices).
2. Store that history in a database, and land the raw data in a lakehouse on **Azure Databricks** with **Azure Synapse** for analytics.
3. Use a model to **predict** dynamic toll prices for the next hour.
4. Compare candidate routes on **total cost** (tolls plus the value of your time) and recommend one.
5. Show the recommendation on a web dashboard and on an **Arduino LCD** on the desk.

## Architecture

```
TollGuru API ─┐                                    ┌─> Database (serving: latest prices)
TEXpress site ├─> Collector (Python, scheduled) ───┤
NTTA rates ───┘                                    └─> ADLS Gen2 (raw JSON, bronze)
                                                              │
                                                              ▼
                                           Azure Databricks (PySpark jobs, Delta Lake)
                                           bronze ─> silver (clean) ─> gold (features)
                                                │                         │
                                                ▼                         ▼
                                  Azure Synapse serverless SQL    Predictor (PyTorch)
                                  (analytics views, reports)     + Route Optimizer
                                                                          │
                              ┌───────────────────────────────────────────┼──────────────┐
                              ▼                                           ▼              ▼
                     Web dashboard                                 REST endpoint   Serial bridge
                     (Streamlit)                                 (/recommendation) ─> Arduino LCD
```

## Ground rules

- **No personal addresses in the repo.** Work and home locations go in a local `.env` file (already ignored by `.gitignore` once added) or GitHub Secrets, never in code.
- **API keys stay out of code.** Same rule: `.env` locally, secrets in the cloud.
- **Respect data sources.** Check the TollGuru plan's request limits and cache responses. Before scraping TEXpress, read the site's terms of use; if scraping isn't allowed, use only API data for dynamic lanes.
- **Every phase ends with something that runs**, plus a short README update.
- **Keep Azure costs near zero.** Single-node Databricks cluster with auto-terminate (10-15 minutes), jobs only during or after commute windows, Synapse *serverless* SQL (pay per query, no dedicated pool), and a budget alert on the subscription.

---

## Phase 1: Real data collection

**Goal:** replace the hardcoded rates in `Toll-Test.py` with real prices.

- [ ] Add `requirements.txt` and a `.env.example` (`TOLLGURU_API_KEY`, `WORK_LOCATION`, `HOME_LOCATION`).
- [ ] Write `collector/tollguru_client.py`: call the TollGuru origin-destination endpoint for the work-to-home trip and save every route it returns (toll cost, distance, duration, road names).
- [ ] Write `collector/texpress_prices.py` (only if allowed by the site's terms): read current posted prices for LBJ and I-35W TEXpress segments.
- [ ] Move NTTA static rates into `setup_db.py` from the published rate schedule, keeping TollTag and ZipCash columns.
- [ ] Add basic error handling and logging (bad responses, timeouts, rate limits).

**Done when:** one command prints today's real route options with real toll costs.

## Phase 2: Price history database

**Goal:** build the history the model will learn from.

- [ ] Extend the schema: `routes`, `route_snapshots` (timestamp, route, toll, duration, distance), `texpress_prices` (timestamp, segment, direction, price).
- [ ] Schedule the collector every 15 minutes during commute windows (for example 6-10 AM and 3-7 PM on weekdays). Start with GitHub Actions `schedule` or cron locally.
- [ ] Start on SQLite; plan the move to PostgreSQL or Azure SQL in Phase 6.
- [ ] Also write every raw API response as JSON to a local `data/raw/` folder (partitioned by date); Phase 3 moves this to Azure Data Lake Storage.
- [ ] Add data checks: no duplicate snapshots, no negative prices, alert on missing collection runs.

**Done when:** at least 2 to 3 weeks of commute-window snapshots are stored. The model in Phase 5 needs this history, so start collecting early and keep building the other phases while it runs.

## Phase 3: Lakehouse pipeline (Azure Databricks and Azure Synapse)

**Goal:** process the raw history in a medallion lakehouse and serve analytics from it, the way a production data platform would.

- [ ] Create an Azure Data Lake Storage Gen2 account with `bronze`, `silver` and `gold` containers. Point the collector at `bronze` (raw JSON by date) using a service principal or managed identity; keys stay in `.env` or Key Vault.
- [ ] **Azure Databricks workspace:** connect it to the storage account (Unity Catalog external location or a mounted container).
- [ ] `lakehouse/01_bronze_to_silver` (PySpark): read the raw JSON with a defined schema, flatten routes, cast types (prices as decimal, timestamps in Central time), drop duplicate snapshots, reject negative prices into a quarantine table. Write a **Delta** table `silver.route_snapshots`.
- [ ] `lakehouse/02_silver_to_gold` (PySpark): build `gold.price_features` (time of day, day of week, segment, direction, lag prices, rolling averages, holiday flag) and `gold.daily_route_summary` (cheapest route per departure slot, average toll by slot).
- [ ] Make both notebooks **incremental** (process only new dates with Delta `MERGE`), and schedule them as a Databricks Job after each commute window.
- [ ] Data quality checks in the job: row counts per run, null and range checks, and a failed-job alert by email.
- [ ] **Azure Synapse serverless SQL:** create views over the gold Delta tables (`OPENROWSET` with `FORMAT = 'DELTA'`), for example `vw_avg_toll_by_slot`, `vw_weekly_savings`. Save the scripts in `synapse/`.
- [ ] Optional: connect Power BI to the Synapse views for a weekly toll report.
- [ ] Write `docs/lakehouse.md`: diagram, table definitions, how incremental loads work, monthly Azure cost observed.

**Done when:** a scheduled Databricks Job turns new raw snapshots into the gold tables without manual steps, and a Synapse view answers "average toll by departure time" in one query.

## Phase 4: Route optimizer (rules first, no AI yet)

**Goal:** a working recommendation before any prediction.

- [ ] Define total cost per route: `toll + (duration_minutes / 60) * value_of_time`, where `value_of_time` is a setting in dollars per hour.
- [ ] Rank the current route options and return the best one with a one-line reason ("Saves $3.10 for 6 extra minutes").
- [ ] Add a "leave later?" check: compare leaving now against leaving in 15 or 30 minutes, using current prices for now.
- [ ] Write unit tests for the cost function and ranking (pytest).

**Done when:** `python recommend.py` prints the best route and the reason.

## Phase 5: AI price prediction

**Goal:** predict dynamic toll prices for the next hour, and prove the model beats simple guesses.

- [ ] Features: read from the `gold.price_features` Delta table built in Phase 3 (time of day, day of week, segment, direction, recent prices (lags), holidays).
- [ ] **Baselines first:** (1) same time last week, (2) average price for that time slot. Record their error.
- [ ] Model: start with a small PyTorch model (MLP on the features above); try a sequence model (LSTM/GRU) only if it beats the MLP.
- [ ] Evaluate on the most recent weeks held out (time-based split, never shuffled). Report MAE in dollars against both baselines.
- [ ] Optional: train and log runs in Databricks with MLflow (parameters, MAE, model artifact) instead of locally.
- [ ] Plug predictions into the Phase 4 "leave later?" check, so it uses predicted prices for 15, 30 and 60 minutes out.
- [ ] Write the results to `docs/model_results.md`: data size, baselines, model error, what to try next.

**Done when:** the model's MAE beats both baselines on held-out weeks, and the recommendation uses its predictions.

## Phase 6: Dashboard, API and deployment

**Goal:** make it run on its own in the cloud.

- [ ] Streamlit dashboard: current recommendation, route comparison table, price history chart, predicted prices for the next hour.
- [ ] Small FastAPI endpoint `GET /recommendation` that returns JSON (used by the Arduino bridge).
- [ ] `Dockerfile` for the app; `docker compose` for app plus database locally.
- [ ] GitHub Actions: run tests and lint on every push; build the Docker image.
- [ ] Deploy to Azure (Container Apps or App Service), with the database on Azure SQL or PostgreSQL and secrets in app settings.
- [ ] Dashboard history and charts read from the Synapse views; the live recommendation keeps reading the serving database for low latency.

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
├── collector/          # API client, TEXpress reader, scheduler entry point
├── db/                 # schema, setup, data checks
├── lakehouse/          # Databricks notebooks/jobs: bronze -> silver -> gold (Delta)
├── synapse/            # Synapse serverless SQL views over the gold tables
├── optimizer/          # cost function, route ranking
├── model/              # features, baselines, training, evaluation
├── app/                # Streamlit dashboard + FastAPI endpoint
├── bridge/             # serial bridge to the Arduino
├── hardware/lcd-display/   # PlatformIO project
├── tests/
├── docs/model_results.md, docs/lakehouse.md
├── Dockerfile
├── requirements.txt
├── .env.example
└── BUILD_PLAN.md
```

## Suggested order and timing

| Week | Work |
|---|---|
| 1 | Phase 1, and start the Phase 2 collector running |
| 2 | Phase 3 lakehouse: ADLS, Databricks bronze/silver/gold jobs, Synapse views |
| 3 | Phase 4 optimizer and tests (history keeps collecting) |
| 4 | Phase 6 Docker, CI and deployment of the collector and dashboard |
| 5 | Phase 5 model, once a few weeks of history exist |
| 6 | Phase 7 Arduino LCD |

Deploying (Phase 6) before the model is deliberate: the collector should run in the cloud as early as possible so history builds up without depending on a laptop.

## What this project demonstrates

Write resume bullets only for phases that are actually done and running.

| Phase | Skills shown |
|---|---|
| 1-2 | Python, REST APIs, SQL, scheduling, data quality checks |
| 3 | Azure Data Lake Storage Gen2, Azure Databricks, PySpark, Delta Lake (medallion, incremental `MERGE`), Databricks Jobs, Azure Synapse serverless SQL |
| 4 | Cost modeling, pytest |
| 5 | PyTorch, feature engineering, baselines, time-based evaluation (MAE), optional MLflow |
| 6 | FastAPI, Streamlit, Docker, GitHub Actions CI, Azure deployment |
| 7 | Arduino / embedded C++, serial communication |
