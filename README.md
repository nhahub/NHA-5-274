# Global Health Insights: An End-to-End Analysis of Global Health Statistics

## Live Interactive Links
* 🚀 **[Open Interactive Defense Presentation](https://htmlpreview.github.io/?https://github.com/nhahub/NHA-5-274/blob/main/presentation/global_health_interactive_presentation-v3.html)** *(Wait a few seconds for embedded visuals to load)*
* 📊 **[Open Interactive Project Infographic](https://htmlpreview.github.io/?https://github.com/nhahub/NHA-5-274/blob/main/presentation/project_infographic.html)**

## Overview
This project analyzes the Global Health Statistics dataset (Kaggle) to understand how disease burden varies by country, age group, and gender, and how healthcare resources and economic factors relate to health outcomes. It follows an end-to-end analytics pipeline: data quality assessment, cleaning, and EDA (Python), star schema database design and analytical queries (SQL Server), cross-tool validation, and an interactive executive dashboard (Power BI).

## Important Note About the Data
Quality tests indicate that the dataset is synthetic (randomly generated). The project therefore focuses on **analytics methodology demonstration** and does not draw real-world health conclusions from the results. See the [Data Quality Assessment](docs/03_design/01_data_quality_assessment.docx.docx).

## Dataset
* **Source:** https://www.kaggle.com/datasets/malaiarasugraj/global-health-statistics
* **Size:** 1,000,000 rows and 22 raw columns (134.4 MB); 24 columns after cleaning.
* The raw and cleaned CSV files are not stored in this repository because they exceed GitHub's 100 MB file limit. Download the raw file from Kaggle and run the Python scripts to reproduce `cleaned_data.csv`.

## Tools
* **Python (Spyder, pandas, NumPy, Matplotlib):** data quality inspection, cleaning, feature engineering, and 8 EDA charts.
* **SQL Server (SSMS):** staging load (`BULK INSERT`), Star Schema (1 Fact + 8 Dimensions), analytical queries (Q2–Q7), and QA views.
* **Power BI Desktop:** Import-mode Star Schema model, 16 standardized DAX measures, and 7-page executive dashboard.

*(Note: The optional Tableau Public workbook was formally descoped with instructor approval following team attrition to focus 100% on the core Python → SQL Server → Power BI pipeline.)*

## Repository Structure
* `docs/01_planning`: project plan, roles and responsibilities.
* `docs/02_requirements`: requirements specification.
* `docs/03_design`: problem statement, data quality assessment, data model design, data flow, wireframes, and data dictionary.
* `python`: inspection, cleaning, and EDA scripts (`01_inspect.py`, `02_clean.py`, `03_eda.py`) plus `eda_outputs/` charts and summary.
* `sql`: database creation, Star Schema tables, staging & star loads, analytical queries, and validation views (`01`–`06`).
* `powerbi`: high-resolution screenshots of all 7 Power BI dashboard pages *(note: the `.pbix` file is 42.5 MB and exceeds GitHub's 25 MB web upload limit)*.
* `presentation`: interactive HTML defense presentation and project infographic (`HTML` & `PNG`).

## Project Status (Completed & Defended)
| Stage | Official Deadline | Status |
| :--- | :--- | :--- |
| Planning and requirements | 16 Oct 2026 | Completed & uploaded |
| System analysis and design | 6 Nov 2026 | Completed & uploaded |
| Implementation (Python, SQL, Power BI) | 30 Nov 2026 | Completed & cross-tool validated (12/12 KPIs match) |
| Testing, reports, and final presentation | 4 Dec 2026 | Completed & defended (8 Dec 2026) |

## Team
The project started with six members. Four members withdrew during execution, and the lecturer was informed. The remaining two active members delivered the full end-to-end pipeline:

| Member | Contribution |
| :--- | :--- |
| **Ahmed Ragab Ali Mohammed Aboelanen** *(Project Leader)* | Planning, requirements, and design documents; data quality assessment; Python cleaning and exploratory analysis; SQL Server database (star schema, loading, queries, views); validation metrics; GitHub repository; interactive presentation & infographic. |
| **Shahad Tarek Mohammed Sharaf** | Power BI dashboard: local DB restore, Star Schema data model, 16 DAX measures, validation page, and interactive report pages. |
