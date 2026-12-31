# Microsoft Fabric End-to-End Data Engineering Project
## Healthcare Analytics | Medallion Architecture

Welcome to the **Microsoft Fabric End-to-End Data Engineering Project**, presented by **NDAC – NextGen Data Aspirants Community**.

This project demonstrates how to build an end-to-end data engineering and analytics solution using Microsoft Fabric, based on a synthetic Healthcare Analytics dataset.

The project covers data ingestion, data transformation, data cleaning, Medallion Architecture, dimensional modelling, data orchestration, semantic model creation, DAX measures, and Power BI dashboard development.

## Project Architecture

![Microsoft Fabric Healthcare Analytics Architecture](https://raw.githubusercontent.com/SuparnaBabu7/Datasets/main/HealthcareProjectDatasets/archetecture%20diagram.png)

## Project Overview

The objective of this project is to build a complete healthcare analytics solution using Microsoft Fabric.

The solution processes healthcare data and transforms it into meaningful insights to help analyze:

- Hospital encounters and appointment volumes.
- Patient admissions and admission rates.
- Department-wise activities and revenue.
- Appointment outcomes, including cancellations and no-shows.
- Doctor availability.
- Billing and payment information.
- Data quality and rejected records.

## Technologies and Services Used

- Microsoft Fabric
- Azure Data Lake Storage Gen2 (ADLS Gen2)
- Fabric Lakehouse
- Dataflow Gen2
- Fabric Data Factory Pipelines
- Fabric Warehouse
- Medallion Architecture (Bronze, Silver, Gold)
- Dimensional Data Modelling
- Semantic Model
- DAX
- Power BI

## End-to-End Project Flow

1. **Source Data:** Healthcare CSV files stored in Azure Data Lake Storage Gen2.
2. **Bronze Layer:** Ingest raw healthcare data into Microsoft Fabric Lakehouse.
3. **Data Transformation:** Use Dataflow Gen2 for data cleaning, validation, and transformation.
4. **Silver Layer:** Store cleaned and validated data in Silver Lakehouse tables.
5. **Gold Layer:** Build reporting-ready dimensional tables and fact tables in Fabric Warehouse.
6. **Pipeline Orchestration:** Create a master pipeline to orchestrate the end-to-end process.
7. **Semantic Model:** Create a semantic model using the Gold layer.
8. **Power BI Dashboard:** Develop DAX measures and interactive healthcare analytics reports.

## Project Dataset

The project uses four synthetic healthcare CSV datasets:

- `patients_raw.csv`
- `doctors_raw.csv`
- `departments_raw.csv`
- `encounters_raw.csv`

## Project Modules – Video Tutorials

Follow the complete project through the eight modules below.

### Module 01 – Project Overview, BRD & Architecture

Understand the business requirements, project scope, architecture, and overall implementation approach.

[Watch Module 01 – Project Overview](https://youtu.be/wwvogiHRCwI?si=ihGsupiPdVRvPzxz)

### Module 02 – Microsoft Fabric Workspace Setup

Create the Microsoft Fabric workspace and configure the required Lakehouse, Warehouse, Dataflow Gen2, and Pipeline components.

[Watch Module 02 – Workspace Setup](https://youtu.be/XpBdKWQVdu4?si=7pJgM8RVoAMGx32K)

### Module 03 – ADLS Gen2 to Fabric Lakehouse | Bronze Layer

Connect Azure Data Lake Storage Gen2 with Microsoft Fabric and ingest the healthcare CSV files into the Bronze Lakehouse.

[Watch Module 03 – Bronze Layer Ingestion](https://youtu.be/xzG721jrzAQ?si=uRS-y1hSVMBBxMKf)

### Module 04 – Dataflow Gen2 | Data Cleaning & Transformation

Use Microsoft Fabric Dataflow Gen2 to clean, validate, and transform the raw healthcare data.

[Watch Module 04 – Dataflow Gen2](https://youtu.be/GE9j_1Ml2no?si=s_Bg9I_PWLGp_63y)

### Module 05 – Silver Layer | Medallion Architecture

Load the cleaned and validated data into the Silver Lakehouse tables.

[Watch Module 05 – Silver Layer](https://youtu.be/29A5OcSm-Do?si=HyQCrZqolr1szE0E)

### Module 06 – Fabric Warehouse | Gold Layer

Build the Gold layer reporting tables in Fabric Warehouse using the cleaned Silver layer data.

[Watch Module 06 – Gold Layer](https://youtu.be/A5DIdJYGqmU?si=Lq6gScJhq_B62EL_)

### Module 07 – Master Pipeline & Semantic Model

Create the master pipeline for end-to-end orchestration and build the semantic model for reporting.

[Watch Module 07 – Pipeline & Semantic Model](https://youtu.be/-o0MZuLEY4o?si=Lq-OraePoJRX5HOV)

### Module 08 – DAX Measures & Power BI Healthcare Dashboard

Create DAX measures and develop the final interactive Healthcare Analytics Dashboard using Power BI.

[Watch Module 08 – Power BI Dashboard](https://youtu.be/WfPzpiHfLCw?si=mruApkAc6Q6I7aBm)

## Gold Layer – Dimensional Model

The Gold layer follows a star schema approach with the following tables:

**Dimension Tables**
- `DimPatient`
- `DimDoctor`
- `DimDepartment`
- `DimDate`

**Fact Table**
- `FactEncounter`

The `FactEncounter` table maintains one row per encounter and connects with the relevant dimension tables for reporting and analysis.

## Power BI Dashboard

The final Power BI report includes key healthcare analytics metrics such as:

- Total Encounters
- Total Admissions
- Admission Rate
- Billed Revenue
- Paid Revenue
- Monthly Encounters and Admissions
- Department-wise Activity and Revenue
- Appointment Status Analysis
- Doctor Availability

## Repository Structure

```text
Microsoft-Fabric-Healthcare-Analytics/
│
├── README.md
│
└── Datasets/
    └── HealthcareProjectDatasets/
        ├── patients_raw.csv
        ├── doctors_raw.csv
        ├── departments_raw.csv
        ├── encounters_raw.csv
        └── archetecture diagram.png
```

## Important Note

This project uses **synthetic healthcare data created for educational and demonstration purposes**. It does not contain real patient information or represent actual hospital performance.

The project focuses on data engineering, analytics, and reporting implementation using Microsoft Fabric.

## Who Can Benefit from This Project?

- Aspiring Data Engineers
- Microsoft Fabric Developers
- Power BI Developers
- Data Analysts
- Analytics Engineers
- Students preparing for Microsoft Fabric certifications

## Learn. Build. Transform. Analyze!

If you find this project useful, please support **NDAC – NextGen Data Aspirants Community** by subscribing to our YouTube channel.

Happy Learning!
