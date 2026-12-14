# Global Health Insights: An End-to-End Analysis of Global Health Statistics

## Overview
This project analyzes the Global Health Statistics dataset (Kaggle) to understand how disease burden varies by country, age group, and gender, and how healthcare resources and economic factors relate to health outcomes. It follows an end-to-end analytics pipeline: data quality assessment and cleaning (Python), database design and analysis (SQL Server), and dashboards (Power BI and Tableau Public).

## Important Note About the Data
Quality tests indicate that the dataset is synthetic (randomly generated). The project therefore focuses on analytics methodology and does not draw real-world health conclusions from the results. See the [Data Quality Assessment](docs/03_design/01_data_quality_assessment.docx.docx).

## Dataset
Source: https://www.kaggle.com/datasets/malaiarasugraj/global-health-statistics

Size: 1,000,000 rows and 22 columns (134.4 MB). The raw file is not stored in this repository because it exceeds GitHub's 100 MB file limit. Download it from Kaggle.

## Tools
- Python (Spyder, pandas): cleaning and exploratory analysis
- SQL Server (SSMS): data storage and analytical queries
- Power BI: interactive dashboard
- Tableau Public: complementary visual analysis

## Repository Structure
- `docs/01_planning`: project plan, roles and responsibilities
- `docs/02_requirements`: requirements specification
- `docs/03_design`: problem statement, data quality assessment, data model design, data flow and wireframes (with images, sources, and evidence)
- `python`: Python scripts
- `sql`, `powerbi`, `tableau`, `presentation`: added during implementation

## Progress
| Stage | Official deadline | Status |
|---|---|---|
| Planning and requirements | 16 Oct 2026 | Documents uploaded (roles being finalized) |
| System analysis and design | 6 Nov 2026 | Documents uploaded |
| Implementation | 30 Nov 2026 | Python cleaning and SQL database completed; dashboards next | Documents uploaded |
| Testing, reports, and final presentation | 4 Dec 2026 | Documents uploaded |

## Team
The project started with six members. Four members withdrew during the project, and the lecturer was informed.

| Member | Contribution |
|---|---|
| Ahmed Ragab Ali Mohammed Aboelanen (Project Leader) | Planning, requirements, and design documents; data quality assessment; Python cleaning and exploratory analysis; SQL Server database (star schema, loading, queries, views); validation metrics; GitHub repository; presentation |
| Shahad Tarek Mohammed Sharaf | Power BI dashboard: data model, DAX measures, and report pages |
