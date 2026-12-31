# Microsoft Fabric End-to-End Data Engineering Project
## Healthcare Operations & Patient Care Analytics

Welcome to the **Microsoft Fabric End-to-End Data Engineering Project** by **NDAC – NextGen Data Aspirants Community**.

This project demonstrates how to build an end-to-end healthcare analytics solution using Microsoft Fabric. Across eight video modules, we walk through the project requirements and architecture, ingest source data, implement the Medallion Architecture, orchestrate the data flow, and build a Power BI reporting solution.

> **Dataset note:** This project uses synthetic healthcare data for learning and demonstration purposes. It does not contain real patient information and must not be interpreted as actual hospital performance.

---

## Project Architecture

The following diagram illustrates the high-level architecture of the project.

![Microsoft Fabric Healthcare Analytics Project Architecture](./Datasets/HealthcareProjectDatasets/archetecture%20diagram.png)

### End-to-End Data Flow

1. **Source data:** Healthcare CSV files are stored in Azure Data Lake Storage Gen2 (ADLS Gen2).
2. **Bronze Layer:** Source data is ingested into the Microsoft Fabric Lakehouse and retained as raw data.
3. **Silver Layer:** Dataflow Gen2 is used to clean, transform, and validate the data before loading it into the Silver Lakehouse.
4. **Gold Layer:** Refined data is loaded into Microsoft Fabric Warehouse and organized into reporting-ready fact and dimension tables.
5. **Orchestration:** A master pipeline coordinates the end-to-end data processing workflow.
6. **Semantic Model and Reporting:** A semantic model is created for Power BI, where DAX measures and interactive reports support healthcare analytics.

---

## Project Objectives

The solution is designed to demonstrate analytics scenarios such as:

- Monitoring appointment and encounter volumes over time.
- Understanding hospital admissions and average length of stay.
- Comparing activity and revenue across departments.
- Reviewing appointment outcomes, including cancellations and no-shows.
- Analysing doctor availability using the availability field in the dataset.
- Identifying and reviewing data-quality issues and rejected records.

---

## Microsoft Fabric Components

The project uses the following components:

- Microsoft Fabric Workspace
- Lakehouse
- Dataflow Gen2
- Warehouse
- Data Pipelines
- Semantic Model
- Power BI

**Architecture approach:** Medallion Architecture — Bronze, Silver, and Gold layers.

---

## Project Video Series – 8 Modules

Follow the modules in sequence to understand and implement the complete project.

### Module 01 – Project Overview
**Microsoft Fabric End-to-End Project | Healthcare Analytics BRD, Business Requirements & Architecture**

Understand the project objectives, business requirements document (BRD), expected outcomes, required services, and the overall solution architecture.

[Watch Module 01 – Project Overview](PASTE_MODULE_01_YOUTUBE_LINK_HERE)

### Module 02 – Environment Setup
**Microsoft Fabric Workspace Setup | Creating Lakehouse, Warehouse, Dataflow Gen2 & Pipeline**

Create the Microsoft Fabric workspace and set up the key Fabric components required for the project.

[Watch Module 02 – Environment Setup](PASTE_MODULE_02_YOUTUBE_LINK_HERE)

### Module 03 – Data Ingestion
**Azure Data Lake Storage Gen2 to Microsoft Fabric Lakehouse | Bronze Layer Data Ingestion**

Connect to ADLS Gen2, ingest the healthcare CSV source files, and create the Bronze Layer Delta tables in the Fabric Lakehouse.

[Watch Module 03 – Data Ingestion](PASTE_MODULE_03_YOUTUBE_LINK_HERE)

### Module 04 – Data Transformation
**Microsoft Fabric Dataflow Gen2 Tutorial | Cleaning & Transforming Healthcare Data**

Connect the Bronze Layer data to Dataflow Gen2 and perform data cleaning and transformation to prepare the data for the Silver Layer.

[Watch Module 04 – Data Transformation](PASTE_MODULE_04_YOUTUBE_LINK_HERE)

### Module 05 – Silver Layer
**Microsoft Fabric Medallion Architecture | Loading Cleaned Data into Silver Lakehouse**

Load the cleaned and transformed data from Dataflow Gen2 into the Silver Lakehouse as refined Delta tables.

[Watch Module 05 – Silver Layer](PASTE_MODULE_05_YOUTUBE_LINK_HERE)

### Module 06 – Gold Layer
**Microsoft Fabric Warehouse Tutorial | Building Gold Layer Tables from Silver Lakehouse**

Move refined data from the Silver Lakehouse into the Gold Layer in Fabric Warehouse and prepare reporting-ready fact and dimension tables.

[Watch Module 06 – Gold Layer](PASTE_MODULE_06_YOUTUBE_LINK_HERE)

### Module 07 – Orchestration
**Microsoft Fabric Pipeline End-to-End Project | Master Pipeline & Semantic Model Creation**

Create the master pipeline to orchestrate the project workflow and build the semantic model for reporting.

[Watch Module 07 – Orchestration](PASTE_MODULE_07_YOUTUBE_LINK_HERE)

### Module 08 – Reporting
**Microsoft Fabric End-to-End Project | DAX Measures & Power BI Healthcare Analytics Dashboard**

Create DAX measures, develop the Power BI healthcare analytics report, and review the completed end-to-end solution.

[Watch Module 08 – Reporting](PASTE_MODULE_08_YOUTUBE_LINK_HERE)

---

## Project Resources

- **Healthcare project datasets:** [Open the dataset folder](./Datasets/HealthcareProjectDatasets/)
- **Business Requirements Document (BRD):** [Add the BRD PDF link here](PASTE_BRD_PDF_LINK_HERE)
- **Architecture diagram:** [View the architecture diagram](./Datasets/HealthcareProjectDatasets/archetecture%20diagram.png)

---

## Prerequisites

Before following the project, you should have:

- Access to an active Microsoft Fabric trial or suitable Fabric capacity.
- Access to Azure Data Lake Storage Gen2.
- Basic familiarity with Microsoft Fabric concepts and its core components.
- Power BI knowledge is helpful for the reporting module.

Availability of Fabric features and workloads may depend on your tenant settings, licensing, and capacity configuration.

---

## Important Disclaimer

This project is created for educational and demonstration purposes using synthetic healthcare data. It is not intended for clinical decision-making or real hospital operational reporting. Do not upload real patient or other sensitive health information as part of this learning project.

---

## Connect with NDAC

If you find this project useful:

- Like and share the project videos.
- Subscribe to the **NDAC – NextGen Data Aspirants Community** YouTube channel.
- Share your questions and learning experiences in the comments.

**Learn. Build. Share. Grow with the Data Community!**

