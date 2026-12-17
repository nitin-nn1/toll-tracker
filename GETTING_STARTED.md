# Getting Started: Databricks, Fabric Data Factory and DP-700

Learn the tools first, pass DP-700, then build the pipeline in [BUILD_PLAN.md](BUILD_PLAN.md).

## What DP-700 covers

DP-700 tests **Microsoft Fabric only**. Azure Databricks isn't in the [official skills list](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/dp-700).

| Topic | On DP-700? | Why learn it |
|---|---|---|
| Data Factory in Fabric (pipelines, Dataflow Gen2) | Yes | Core exam topic, and it runs this project's pipelines |
| PySpark and Delta Lake | Yes, in Fabric notebooks | Works almost the same way in Databricks |
| T-SQL, KQL, streaming, security, monitoring | Yes | Needed to pass, even though this project uses little of it |
| Databricks (Unity Catalog, Jobs, Lakeflow) | No | Needed for this project |

So before the exam, use Databricks for PySpark and Delta practice only. Save its own features for afterward.

## The order

| Step | Focus | Needs |
|---|---|---|
| 1 | PySpark and Delta on Databricks | Free Edition account |
| 2 | Data Factory in Fabric | Fabric trial (60 days) |
| 3 | The rest of DP-700, then the exam | The same trial |
| 4 | Databricks features | Free Edition account |
| 5 | Build version 1 of this project | Azure subscription and Fabric capacity |

## Before you start

- [ ] Sign up for [Databricks Free Edition](https://www.databricks.com/learn/free-edition).
- [ ] Check that you have a work or school account that can start a Fabric trial. The study guide says personal accounts aren't eligible, and a school or employer can turn trials off. Its [lab setup page](https://github.com/nitin-nn1/dp-700-study-guide/blob/main/certification/resources/labs/labs.md) covers the alternatives.
- [ ] **Don't start the trial yet.** Start it on the day you begin Step 2.
- [ ] Request the free [WSDOT access code](https://wsdot.wa.gov/traffic/api/) so it's ready for Step 5.

---

## Step 1: PySpark and Delta on Databricks

- [ ] Read [PySpark transformations](https://github.com/nitin-nn1/dp-700-study-guide/blob/main/certification/07-batch-transformation/02-pyspark-transformations.md) in the study guide.
- [ ] Do the PySpark fundamentals drills (local copy of the study guide, `certification/resources/drills/01-pyspark-fundamentals.md`).
- [ ] Follow the [Spark ETL tutorial](https://docs.databricks.com/aws/en/getting-started/etl-quick-start) in Free Edition.
- [ ] **Toll practice:** make up a small JSON file of toll prices. Load it, convert cents to dollars, remove duplicates, and save it as a Delta table. Then add new rows with `MERGE`.

**Move on when:** you can read JSON, clean it and `MERGE` it into a Delta table without copying code.

## Step 2: Data Factory in Fabric

Start the [Fabric trial](https://learn.microsoft.com/en-us/fabric/fundamentals/fabric-trial) now.

**Beginner**

- [ ] Microsoft's [end-to-end tutorial](https://learn.microsoft.com/en-us/fabric/data-factory/tutorial-end-to-end-introduction): Copy job, Dataflow Gen2, then a pipeline
- [ ] Microsoft Learn module: [Orchestrate processes and data movement](https://learn.microsoft.com/en-us/training/modules/use-data-factory-pipelines-fabric/)
- [ ] [Lab 01: workspace and capacity setup](https://github.com/nitin-nn1/dp-700-study-guide/blob/main/certification/resources/labs/01-workspace-capacity-setup.md) (every later lab needs it)

**Intermediate**

- [ ] Read [Pipeline ingestion](https://github.com/nitin-nn1/dp-700-study-guide/blob/main/certification/06-batch-ingestion/04-pipeline-ingestion.md) and [Choosing an orchestration tool](https://github.com/nitin-nn1/dp-700-study-guide/blob/main/certification/04-orchestration/01-choosing-orchestration-tool.md)
- [ ] [Lab 04: pipelines and notebooks](https://github.com/nitin-nn1/dp-700-study-guide/blob/main/certification/resources/labs/04-orchestration-pipelines-notebooks.md) (`Lookup`, `ForEach`, parameters, failure path)
- [ ] [Lab 05: batch ingestion](https://github.com/nitin-nn1/dp-700-study-guide/blob/main/certification/resources/labs/05-batch-ingestion-shortcuts-mirroring.md) (Copy activity, shortcuts, mirroring)

**Advanced**

- [ ] Read [Orchestration patterns](https://github.com/nitin-nn1/dp-700-study-guide/blob/main/certification/04-orchestration/03-orchestration-patterns.md) and [Schedules and triggers](https://github.com/nitin-nn1/dp-700-study-guide/blob/main/certification/04-orchestration/02-schedules-triggers.md)
- [ ] [Lab 06: incremental loads and slowly changing dimensions](https://github.com/nitin-nn1/dp-700-study-guide/blob/main/certification/resources/labs/06-loading-patterns-incremental-scd.md)
- [ ] **Toll practice:** build a pipeline that calls the WSDOT toll API and saves the JSON to a lakehouse on a schedule. The study guide barely covers REST APIs, so this fills a gap and gives Step 5 a head start.

**Move on when:** you can build a scheduled pipeline with parameters, a loop and a failure alert from a blank canvas.

## Step 3: The rest of DP-700

The three exam areas carry equal weight (30 to 35% each), so Data Factory alone won't pass it.

- [ ] Work through the remaining sections from the [study guide overview](https://github.com/nitin-nn1/dp-700-study-guide/blob/main/certification/dp-700-overview.md).
- [ ] Finish the other [labs](https://github.com/nitin-nn1/dp-700-study-guide/blob/main/certification/resources/labs/labs.md) in order: 02, 03, 07, 08, 09 and 10. The guide estimates under 8 hours for all ten.
- [ ] Give extra time to KQL and streaming, because nothing else in this project uses them.
- [ ] Take the [practice quiz](https://kengio.github.io/dp-700-study-guide/). Aim for at least 70% in each area, then take the mock exams under timed conditions.
- [ ] Before booking, check the [official skills list](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/dp-700) for changes.
- [ ] Take the exam.

## Step 4: Databricks features

- [ ] **Beginner:** explore Unity Catalog and schedule your Step 1 notebook as a Job.
- [ ] **Intermediate:** [Lakeflow pipeline tutorial](https://docs.databricks.com/aws/en/getting-started/data-pipeline-get-started) with Auto Loader, plus the Lakeflow Connect and Lakeflow Jobs courses in [Databricks Academy](https://customer-academy.databricks.com/learn)
- [ ] **Advanced:** [change data capture tutorial](https://docs.databricks.com/aws/en/ldp/tutorial-pipelines) and the Academy's DevOps Essentials course
- [ ] Use the [Data Engineer Associate exam guide](https://www.databricks.com/sites/default/files/2026-05/databricks-certified-data-engineer-associate-exam-guide-may-2026.pdf) as a checklist, even if you don't take that exam.
- [ ] Read how the two tools connect: the [Azure Databricks activity](https://learn.microsoft.com/en-us/fabric/data-factory/azure-databricks-activity) in Fabric pipelines, and the [mirrored Databricks catalog](https://learn.microsoft.com/en-us/fabric/mirroring/azure-databricks-tutorial).

**Move on when:** you can run a two-step Databricks Job that loads only new data.

## Step 5: Build version 1

Follow [BUILD_PLAN.md](BUILD_PLAN.md) from Phase 1 to "Ship version 1":

1. Load the published NTTA rates and write the WSDOT client.
2. Collect prices on a schedule.
3. Move ingestion to Fabric and processing to Databricks, then build the Power BI report.
4. Add tests, alerts, documentation and measured results.

---

## Limits to know about

- **Fabric trial:** it lasts [60 days](https://learn.microsoft.com/en-us/fabric/fundamentals/fabric-trial). Content is kept for 14 days after it ends, and pipelines and notebooks stop running until the workspace has a paid capacity. If the trial runs out before Step 5, use a small pay-as-you-go capacity and pause it when idle.
- **Save your work:** connect the Fabric workspace to Git early, and take screenshots before the trial ends.
- **Databricks Free Edition:** it's for learning, not for the final pipeline. It has [restricted internet access, no custom storage locations and a daily usage limit](https://docs.databricks.com/aws/en/getting-started/free-edition-limitations). The final pipeline needs an Azure Databricks workspace, which costs money while it runs.
- **Data:** WSDOT prices are from Washington State, not Dallas. Label them that way everywhere.
