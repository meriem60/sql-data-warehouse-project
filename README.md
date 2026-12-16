# sql-data-warehouse-project
Build a data warehouse in SQL Server from two source systems, a CRM and an ERP, through bronze, silver and gold. The files and scripts of the free full project.

**Data Warehouse and Analytics Project**

The materials of the data warehouse project: the source files, every script from the videos, and the docs.

You take raw files from two systems, a CRM and an ERP, and build one data warehouse in SQL Server. At the end, the data is clean and ready for analysis.

New here? Open the setup guide in the setup folder. It walks you through installing SQL Server and creating the database, on Windows and Mac, with the fixes for the common errors.

sql-data-warehouse-project/
├── setup/               the setup guide, and the one-click Docker start for Mac
├── datasets/            the six source files the project loads
│   ├── source_crm/         three files from the CRM system
│   └── source_erp/         three files from the ERP system
├── docs/                the requirements, the diagrams and the notes
├── scripts/             the project scripts, in the order of the videos
│   ├── init_database.sql   creates the database: run it first
│   ├── bronze/             loads the raw files
│   ├── silver/             cleans and prepares the data
│   └── gold/               builds the tables for analysis
└── tests/               checks the quality of the silver and gold data

**🏗️ Data Architecture**
The data architecture for this project follows Medallion Architecture Bronze, Silver, and Gold layers: Data Architecture

_Bronze Layer_: Stores raw data as-is from the source systems. Data is ingested from CSV Files into SQL Server Database.
_Silver Layer_: This layer includes data cleansing, standardization, and normalization processes to prepare data for analysis.
_Gold Layer_: Houses business-ready data modeled into a star schema required for reporting and analytics.
**📖 Project Overview**
In this project, we:
_Design the architecture_: a modern data warehouse with three layers, bronze, silver and gold.
_Build the ETL pipelines_: load the source files and move the data through the layers.
_Model the data_: facts and dimensions, ready for reports.
_Analyze it_: answer business questions with SQL.
**🛠️ Important Links & Tools**
SQL Server and SSMS: the setup guide in 00_setup has the links and every step.
Git: a GitHub account, to save and share your project.
draw.io: to draw the architecture and the data model.
Notion template: the project plan, ready to copy.
Notion project steps: every phase and task of the project.
**🚀 Project Requirements**
Building the Data Warehouse (Data Engineering)
Objective
Develop a modern data warehouse using SQL Server to consolidate sales data, enabling analytical reporting and informed decision-making.

Specifications
Data Sources: Import data from two source systems (ERP and CRM) provided as CSV files.
Data Quality: Cleanse and resolve data quality issues prior to analysis.
Integration: Combine both sources into a single, user-friendly data model designed for analytical queries.
Scope: Focus on the latest dataset only; historization of data is not required.
Documentation: Provide clear documentation of the data model to support both business stakeholders and analytics teams.
BI: Analytics & Reporting (Data Analysis)
Objective
Develop SQL-based analytics to deliver detailed insights into:

Customer Behavior
Product Performance
Sales Trends
These insights empower stakeholders with key business metrics, enabling strategic decision-making.

**For more details, refer to docs/requirements.md.**
