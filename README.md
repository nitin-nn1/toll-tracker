# DFW Live Toll Tracker & Predictor 🚗💰

A data pipeline and future web application designed to track and predict real-time toll prices in the Dallas-Fort Worth metroplex. 

This project aims to monitor both static NTTA routes (Dallas North Tollway, PGBT) and dynamic, traffic-based TEXpress lanes (LBJ, I-35W) to help drivers anticipate price spikes and make cost-effective routing decisions.

## 🚀 Project Roadmap

- [x] **Prototype** - Python toll lookup for NTTA and TEXpress roads using sample rates, a SQLite table of static NTTA rates (TollTag and ZipCash), and the TollGuru API OpenAPI schema and Postman collection saved for Phase 1.
- [ ] **Phase 1: Real Data Collection** - Pull real route options and toll prices from the TollGuru API (and TEXpress prices where allowed).
- [ ] **Phase 2: Price History Database** - Store commute-window snapshots every 15 minutes in SQL, with data quality checks.
- [ ] **Phase 3: Lakehouse Pipeline** - Land raw data in Azure Data Lake Storage, process it bronze to silver to gold with PySpark and Delta Lake on Azure Databricks, and query it through Azure Synapse serverless SQL views.
- [ ] **Phase 4: Route Optimizer** - Rank routes by total cost (tolls plus the value of time) and recommend whether to leave now or later.
- [ ] **Phase 5: AI Price Prediction** - A PyTorch model that forecasts next-hour dynamic tolls and must beat simple baselines on held-out weeks (MAE).
- [ ] **Phase 6: Dashboard, API and Deployment** - Streamlit dashboard, FastAPI `/recommendation` endpoint, Docker, GitHub Actions CI, and Azure hosting.
- [ ] **Phase 7: Arduino LCD Display** - A desk LCD that shows the live recommendation over a serial bridge.

See [BUILD_PLAN.md](BUILD_PLAN.md) for the detailed phase-by-phase plan, including a lakehouse pipeline on Azure Databricks and Azure Synapse, AI toll prediction, a cost-based route optimizer for the work-to-home commute, and an Arduino LCD display.

## 🛠️ Tech Stack (Current & Planned)
* **Language:** Python
* **Data Collection:** TollGuru REST API (schema and Postman collection saved; calls *[Planned]*)
* **Database:** SQLite (static NTTA rates); Azure SQL or PostgreSQL *[Planned]*
* **Lakehouse:** Azure Data Lake Storage Gen2, Azure Databricks (PySpark, Delta Lake), Azure Synapse serverless SQL *[Planned]*
* **Machine Learning:** PyTorch, Pandas *[Planned]*
* **App & Deployment:** Streamlit, FastAPI, Docker, GitHub Actions, Azure *[Planned]*
* **Hardware:** Arduino UNO with an I2C LCD1602 *[Planned]*
