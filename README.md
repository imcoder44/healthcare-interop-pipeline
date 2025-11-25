# Healthcare Interoperability & Analytics Pipeline (FDE Portfolio)

## Project Overview
This project demonstrates a cloud-native **Extract, Transform, Load (ETL)** pipeline designed to ingest, validate, and analyze healthcare data using the **HL7 FHIR** standard. 

Designed with the **Forward Deployed Engineer (FDE)** mindset, this solution focuses on overcoming the challenge of "siloed" healthcare data by transforming raw inputs into an interoperable, analytics-ready format on the **Databricks** platform.

## Architecture & Tech Stack
* **Platform:** Databricks (Lakehouse Architecture)
* **Processing Engine:** Apache Spark & PySpark
* **Data Standard:** HL7 FHIR R4 (Fast Healthcare Interoperability Resources)
* **Language:** Python 3, SQL
* **Libraries:** Pathling (FHIR for Spark), Bunsen

## Key Capabilities
This repository implements the core data engineering tasks required for modern payer data integration:

### 1. FHIR Data Ingestion
* **Scalable Loading:** Leverages Spark to read NDJSON and Bundles, simulating high-volume ingestion from payer sources.
* **Schema Enforcement:** Validates incoming data against standard FHIR definitions to ensure data quality before processing.

### 2. PySpark Transformations
* **Hierarchical to Relational:** Uses PySpark to flatten complex, nested FHIR structures (Patients, Encounters, Conditions) into tabular formats suitable for SQL analytics.
* **Optimization:** Implements partitioning strategies to optimize read/write performance in the data lake.

### 3. Analytics & Interoperability
* Demonstrates how to run SQL queries directly on top of FHIR data stores.
* Prepares data for downstream API consumption, enabling interoperability between payers and providers.

## Alignment with Industry Standards
This project adheres to the data handling requirements often seen in Forward Deployed Engineering environments:
* **Data Privacy:** Structure supports de-identification workflows (masking PII) prior to analytics.
* **Modularity:** The codebase is separated into distinct extraction and transformation modules, allowing for rapid debugging and client-specific customization.

---
*Note: This project is based on the open-source work by the Australian e-Health Research Centre (AEHRC) and customized to demonstrate FDE competencies.*
