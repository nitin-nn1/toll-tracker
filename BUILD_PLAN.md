# Build Plan: DFW Toll Tracker & Commute Optimizer

## Goal

Every weekday, answer one question: **what's the cheapest sensible way to drive from work to home right now, and would leaving a little later save money?**

The system will:

1. Collect real toll prices for DFW routes (static NTTA tolls and dynamic TEXpress prices).
2. Store that history in a database.
3. Use a model to **predict** dynamic toll prices for the next hour.
4. Compare candidate routes on **total cost** (tolls plus the value of your time) and recommend one.
5. Show the recommendation on a web dashboard and on an **Arduino LCD** on the desk.

## Architecture

```
TollGuru API ─┐
TEXpress site ├─> Collector (Python, scheduled) ─> Database (price history)
NTTA rates ───┘                                        │
                                                       ▼
                                   Predictor (PyTorch) + Route Optimizer
                                                       │
                              ┌────────────────────────┼────────────────────────┐
                              ▼                        ▼                        ▼
                     Web dashboard              REST endpoint           Serial bridge
                     (Streamlit)              (/recommendation)         ─> Arduino LCD
```

## Ground rules

- **No personal addresses in the repo.** Work and home locations go in a local `.env` file (already ignored by `.gitignore` once added) or GitHub Secrets, never in code.
- **API keys stay out of code.** Same rule: `.env` locally, secrets in the cloud.
- **Respect data sources.** Check the TollGuru plan's request limits and cache responses. Before scraping TEXpress, read the site's terms of use; if scraping isn't allowed, use only API data for dynamic lanes.
- **Every phase ends with something that runs**, plus a short README update.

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
- [ ] Start on SQLite; plan the move to PostgreSQL or Azure SQL in Phase 5.
- [ ] Add data checks: no duplicate snapshots, no negative prices, alert on missing collection runs.

**Done when:** at least 2 to 3 weeks of commute-window snapshots are stored. The model in Phase 4 needs this history, so start collecting early and keep building the other phases while it runs.

## Phase 3: Route optimizer (rules first, no AI yet)

**Goal:** a working recommendation before any prediction.

- [ ] Define total cost per route: `toll + (duration_minutes / 60) * value_of_time`, where `value_of_time` is a setting in dollars per hour.
- [ ] Rank the current route options and return the best one with a one-line reason ("Saves $3.10 for 6 extra minutes").
- [ ] Add a "leave later?" check: compare leaving now against leaving in 15 or 30 minutes, using current prices for now.
- [ ] Write unit tests for the cost function and ranking (pytest).

**Done when:** `python recommend.py` prints the best route and the reason.

## Phase 4: AI price prediction

**Goal:** predict dynamic toll prices for the next hour, and prove the model beats simple guesses.

- [ ] Features: time of day, day of week, segment, direction, recent prices (lags), holidays.
- [ ] **Baselines first:** (1) same time last week, (2) average price for that time slot. Record their error.
- [ ] Model: start with a small PyTorch model (MLP on the features above); try a sequence model (LSTM/GRU) only if it beats the MLP.
- [ ] Evaluate on the most recent weeks held out (time-based split, never shuffled). Report MAE in dollars against both baselines.
- [ ] Plug predictions into the Phase 3 "leave later?" check, so it uses predicted prices for 15, 30 and 60 minutes out.
- [ ] Write the results to `docs/model_results.md`: data size, baselines, model error, what to try next.

**Done when:** the model's MAE beats both baselines on held-out weeks, and the recommendation uses its predictions.

## Phase 5: Dashboard, API and deployment

**Goal:** make it run on its own in the cloud.

- [ ] Streamlit dashboard: current recommendation, route comparison table, price history chart, predicted prices for the next hour.
- [ ] Small FastAPI endpoint `GET /recommendation` that returns JSON (used by the Arduino bridge).
- [ ] `Dockerfile` for the app; `docker compose` for app plus database locally.
- [ ] GitHub Actions: run tests and lint on every push; build the Docker image.
- [ ] Deploy to Azure (Container Apps or App Service), with the database on Azure SQL or PostgreSQL and secrets in app settings.

**Done when:** the dashboard is live at a URL and updates without a laptop running.

## Phase 6: Arduino LCD display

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
├── optimizer/          # cost function, route ranking
├── model/              # features, baselines, training, evaluation
├── app/                # Streamlit dashboard + FastAPI endpoint
├── bridge/             # serial bridge to the Arduino
├── hardware/lcd-display/   # PlatformIO project
├── tests/
├── docs/model_results.md
├── Dockerfile
├── requirements.txt
├── .env.example
└── BUILD_PLAN.md
```

## Suggested order and timing

| Week | Work |
|---|---|
| 1 | Phase 1, and start the Phase 2 collector running |
| 2 | Phase 3 optimizer and tests (history keeps collecting) |
| 3 | Phase 5 Docker, CI and deployment of the collector and dashboard |
| 4 | Phase 4 model, once a few weeks of history exist |
| 5 | Phase 6 Arduino LCD |

Deploying (Phase 5) before the model is deliberate: the collector should run in the cloud as early as possible so history builds up without depending on a laptop.
