
# Azure Data Engineering – Customer Orders Pipeline

## Project Overview

An end-to-end cloud-based data engineering project that builds a data pipeline for ingesting, processing and transforming sample customer orders data using Microsoft Azure.

The project uses **Azure Data Factory** to orchestrate data movement from Azure Blob Storage (Landing Zone) into Azure Data Lake Storage Gen2, where the data is cleansed, transformed and organised into a Structured Zone for downstream analytics.

Azure SQL Database is also used for structured data storage and integration. The project explores different file formats, pipeline orchestration, dynamic configurations, authentication and security, along with modern data integration capabilities in Microsoft Fabric.

## Technology Stack

- **Azure Data Factory:** Data ingestion, transformation and pipeline orchestration.
- **Azure Blob Storage:** Source data and landing zone.
- **Azure Data Lake Storage Gen2:** Data lake storage and structured data organisation.
- **Azure SQL Database:** Structured data storage.
- **Microsoft Fabric:** Modern data integration and pipeline capabilities.
- **Azure Key Vault:** Secure credential management.
- **GitHub:** Source control and project versioning.

## Key Implementations

- Ingesting customer orders data from cloud storage.
- Processing CSV, JSON and Parquet file formats.
- Building reusable pipelines using Linked Services, Datasets and Activities.
- Implementing Copy Activity and Data Flows.
- Cleansing and transforming data into structured datasets.
- Orchestrating workflows using pipeline dependencies and triggers.
- Implementing parameters and variables for dynamic pipeline execution.
- Integrating Azure SQL Database with Azure Data Factory.
- Configuring authentication using Managed Identity and Service Principals.
- Managing secrets using Azure Key Vault.
- Exploring Microsoft Fabric Data Factory and CI/CD concepts.

## Course Reference

This project is developed alongside the following Udemy course:

**Data Factory on Azure and Microsoft Fabric, Azure DevOps (CI/CD), Azure Data Lake, Azure SQL and more (DP-203, DP-600)**

**Instructor:** [Malvik Vaghadia](https://www.udemy.com/user/malvik-vaghadia/)

This repository documents my hands-on implementation, progress and additional learnings throughout the project.
