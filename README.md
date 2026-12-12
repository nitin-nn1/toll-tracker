# DFW Live Toll Tracker & Predictor 🚗💰

A data pipeline and future web application designed to track and predict real-time toll prices in the Dallas-Fort Worth metroplex. 

This project aims to monitor both static NTTA routes (Dallas North Tollway, PGBT) and dynamic, traffic-based TEXpress lanes (LBJ, I-35W) to help drivers anticipate price spikes and make cost-effective routing decisions.

## 🚀 Project Roadmap

- [x] **Phase 1: Data Pipeline** - Python scripts to verify against the Web Scraping for Dynamic Pricing Tolls and the Database for the Static Rates.
- [ ] **Phase 2: Database Integration** - Store time-series toll data in a SQL database to track historical trends.
- [ ] **Phase 3: Web Dashboard** - A responsive user interface (Streamlit/React) to display current prices.
- [ ] **Phase 4: AI Prediction** - A PyTorch-based machine learning model to forecast short-term toll fluctuations based on time of day and traffic congestion.

See [BUILD_PLAN.md](BUILD_PLAN.md) for the detailed phase-by-phase plan, including a lakehouse pipeline on Azure Databricks and Azure Synapse, AI toll prediction, a cost-based route optimizer for the work-to-home commute, and an Arduino LCD display.

## 🛠️ Tech Stack (Current & Planned)
* **Language:** Python
* **Data Collection:** `requests`, REST APIs
* **Database:** SQL (PostgreSQL/SQLite) *[Planned]*
* **Frontend:** Streamlit or React *[Planned]*
* **Machine Learning:** PyTorch, Pandas *[Planned]*

