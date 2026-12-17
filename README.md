# DFW Live Toll Tracker & Predictor 🚗💰

A data pipeline and future web application designed to track and predict real-time toll prices in the Dallas-Fort Worth metroplex. 

This project aims to monitor both static NTTA routes (Dallas North Tollway, PGBT) and dynamic, traffic-based TEXpress lanes (LBJ, I-35W) to help drivers anticipate price spikes and make cost-effective routing decisions.

## 🚀 Project Roadmap

- [x] **Prototype** - Python toll lookup for NTTA and TEXpress roads using sample rates, a SQLite table of static NTTA rates (TollTag and ZipCash), and the TollGuru API OpenAPI schema and Postman collection saved for later use.

**Version 1: the data pipeline**
- [ ] **Phase 1: Real Data Collection** - Load the published NTTA gantry rates for Dallas and pull live dynamic toll prices from the Washington State (WSDOT) toll API.
- [ ] **Phase 2: Price History** - Store a price snapshot every 15 minutes during commute windows, with data quality checks.
- [ ] **Phase 3: Lakehouse Pipeline** - Ingest with Data Factory pipelines in Microsoft Fabric, process bronze to silver to gold with PySpark and Delta Lake on Azure Databricks, and report from Fabric with Power BI.
- [ ] **Ship Version 1** - Tests, CI, failure alerts, documentation and measured results.

**Version 2: extras**
- [ ] **Phase 4: Route Optimizer** - Rank Dallas routes by total cost (tolls plus the value of time).
- [ ] **Phase 5: AI Price Prediction** - A PyTorch model that forecasts next-hour dynamic tolls and is measured against simple baselines on held-out weeks (MAE).
- [ ] **Phase 6: Dashboard, API and Deployment** - Streamlit dashboard, FastAPI `/recommendation` endpoint, Docker, and Azure hosting.
- [ ] **Phase 7: Arduino LCD Display** - A desk LCD that shows the live recommendation over a serial bridge.

See [GETTING_STARTED.md](GETTING_STARTED.md) for the Databricks and Fabric learning path, and [BUILD_PLAN.md](BUILD_PLAN.md) for the detailed phase-by-phase plan.

## 📊 Data Sources
* **NTTA rate tables:** official fixed toll rates for Dallas-area tollways, valid July 1, 2025 through June 30, 2027. *[Planned]*
* **WSDOT toll API:** live dynamic express lane prices from **Washington State**. These are not Dallas prices. They stand in for TEXpress lanes while a source for Dallas dynamic prices is being looked for. *[Planned]*

## 🛠️ Tech Stack (Current & Planned)
* **Language:** Python
* **Data Collection:** WSDOT REST API *[Planned]*; TollGuru REST API for Dallas routes (schema and Postman collection saved; calls *[Planned]*)
* **Database:** SQLite (static NTTA rates); Azure SQL or PostgreSQL *[Planned]*
* **Orchestration:** Data Factory in Microsoft Fabric *[Planned]*
* **Lakehouse:** Azure Data Lake Storage Gen2, Azure Databricks (PySpark, Delta Lake), Microsoft Fabric mirrored catalog *[Planned]*
* **Reporting:** Power BI *[Planned]*
* **Machine Learning:** PyTorch, Pandas *[Planned]*
* **App & Deployment:** Streamlit, FastAPI, Docker, GitHub Actions, Azure *[Planned]*
* **Hardware:** Arduino UNO with an I2C LCD1602 *[Planned]*
