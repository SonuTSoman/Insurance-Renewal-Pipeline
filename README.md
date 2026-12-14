# Insurance Renewal Pipeline & Power BI Dashboard

## Project Overview

This project focuses on building an end-to-end Insurance Renewal Analytics Pipeline to analyse insurance policy renewals, premium growth, Relationship Manager (RM) performance, and data quality.

The project uses data from an insurance company's policy renewal management system. The raw data contains multiple data quality issues, which are identified, cleaned, transformed, and consolidated into a single analytics-ready dataset called `RENEWAL_MASTER`.

Power BI is used to build an interactive dashboard that helps business stakeholders monitor renewal performance, identify policies at risk of lapsing, analyse premium trends, and evaluate RM performance across different regions and branches.

## Business Objectives

- Analyse insurance policy renewal performance.
- Identify renewed, overdue, and at-risk policies.
- Evaluate Relationship Manager performance.
- Analyse premium growth across products and regions.
- Monitor client contact coverage.
- Identify and report data quality issues.
- Build an interactive Power BI dashboard for business decision-making.

## Dataset Description

The project uses four source tables:

| Table Name | Description |
|---|---|
| T1_Request_Log | Renewal request details, timestamps, comments, and status updates. |
| T2_Hierarchy_Master | RM, BM, BOM, RD, region, and branch hierarchy information. |
| T3_Policy_Master | Policy details, renewal dates, status flags, premium amounts, and days to renewal. |
| T4_Renewal_Tracker | Renewal outcomes, client details, premium information, approvals, and contact history. |

The four source tables are integrated using common keys such as:

- POLICY_NUMBER
- RM_ENTRA_ID
- REGION
- BRANCH

The final consolidated dataset is `RENEWAL_MASTER.csv`, containing policy-level information.

## Project Workflow

### 1. Data Ingestion
- Load the source datasets.
- Validate schemas and data types.
- Check record counts.
- Perform initial data profiling.

### 2. Data Cleaning and Transformation
- Identify and handle duplicate records.
- Handle missing values.
- Standardise date and text formats.
- Validate business rules.
- Identify invalid premium values.
- Detect RM mismatches and status conflicts.
- Generate data quality flags.
- Combine all source tables into `RENEWAL_MASTER`.

### 3. Data Modelling – Power BI

A Star Schema data model is implemented in Power BI.

**Fact Table:**
- FACT_RENEWAL

**Dimension Tables:**
- DIM_RM
- DIM_PRODUCT
- DIM_DATE
- DIM_STATUS

**Measures Table:**
- _Measures

The fact table contains policy-level information, premium values, renewal indicators, and data quality flags.

Dimension tables provide descriptive information for filtering and analysing the fact data.

One-to-many relationships are used between dimension tables and the fact table.

### 4. Power BI Dashboard

The dashboard consists of five interactive pages.

#### Page 1: Executive Summary
- Total Policies
- Renewed Policies
- Renewal Rate
- Overdue Policies
- At-Risk Policies
- Total Premium
- Renewal Status Distribution
- Monthly Renewal Trends
- Policies by Region and Product

#### Page 2: Regional Analysis
- Region-wise Policy Count
- Region-wise Renewal Rate
- Renewed vs Overdue Policies
- Branch-wise Performance
- Premium by Region
- Regional Performance Comparison

#### Page 3: RM Performance
- Total Relationship Managers
- Policies Handled by RM
- Renewed Policies by RM
- RM-wise Renewal Rate
- Overdue Policies by RM
- Client Contact Coverage
- Average Request Turnaround Time
- Top 10 Performing RMs

#### Page 4: Premium Analysis
- Total Premium at Renewal
- Total New Premium
- Premium Difference
- Premium Growth Percentage
- Average PR_RATIO
- Product-wise Premium Analysis
- Region-wise Premium Analysis
- Monthly Premium Trends

#### Page 5: Data Quality Audit
- Total Records
- Records with Data Errors
- RM Mismatches
- Status Conflicts
- Invalid Premium Records
- Invalid Email and Phone Records
- PR_RATIO Validation
- Data Quality Error Analysis

## Key Business KPIs

| KPI | Description |
|---|---|
| Total Policies | Total distinct insurance policies |
| Renewed Policies | Number of successfully renewed policies |
| Renewal Rate | Percentage of policies renewed |
| Overdue Policies | Policies identified as overdue |
| At-Risk Policies | Policies flagged as at risk |
| Total New Premium | Total new premium amount |
| Premium Growth % | Percentage change in premium |
| Average PR_RATIO | Average ratio of new premium to renewal premium |
| Contact Coverage % | Percentage of policies with client contact |
| Average Turnaround Hours | Average renewal request processing time |
| Records with Data Errors | Policies flagged with data errors |

## Technologies Used

- Python
- Pandas
- SQL (if applicable)
- Power BI Desktop
- Power Query
- DAX
- Microsoft Excel
- Git and GitHub

## Repository Structure

```text
Insurance-Renewal-Analytics/
│
├── README.md
│
├── notebooks/
│   ├── Data_Ingestion.ipynb
│   └── Data_Cleaning_Transformation.ipynb
│
├── src/
│   ├── ingestion.py
│   └── transformation.py
│
├── outputs/
│   └── RENEWAL_MASTER.csv
│
├── reports/
│   └── Insurance_Renewal_Dashboard.pbix
│
├── docs/
│   └── Data_Quality_Report.md
│
└── requirements.txt
```

## Key Insights and Analysis

The dashboard is designed to help management:

- Identify regions with low renewal performance.
- Monitor policies approaching or passing renewal dates.
- Identify high-performing and low-performing RMs.
- Understand premium increases and decreases.
- Monitor client contact coverage.
- Identify data quality problems affecting business reporting.

Actual business findings should be added after validating the dashboard results.

## How to Run the Project

1. Clone the GitHub repository.
2. Set up the required Python environment.
3. Install the required dependencies.
4. Run the data ingestion process.
5. Run the data cleaning and transformation process.
6. Generate the cleaned `RENEWAL_MASTER.csv`.
7. Open the Power BI `.pbix` file.
8. Update the data source path if required.
9. Refresh the Power BI dataset.
10. Explore the interactive dashboard.

## Future Enhancements

- Automate the data ingestion and transformation pipeline.
- Integrate Azure Data Factory for scheduled data processing.
- Store processed datasets in Azure Data Lake.
- Implement automated data quality monitoring.
- Add renewal prediction and risk analysis.
- Develop automated reporting for management.

## Project Deliverables

- Data ingestion script/notebook.
- Data cleaning and transformation script/notebook.
- Cleaned RENEWAL_MASTER dataset.
- Data quality report.
- Power BI dashboard (.pbix).
- GitHub project documentation.

## Author

**Name:** Sonu T S

**Project:** Insurance Renewal Pipeline & Power BI Dashboard

**Tools:** Python | Pandas | Power BI | DAX | SQL

---

*This project demonstrates data engineering, data cleaning, data modelling, business intelligence, and analytical reporting skills.*

**Note:** The source assessment document and restricted insurance data should not be uploaded to a public GitHub repository. Share data files only through an authorised submission channel.
