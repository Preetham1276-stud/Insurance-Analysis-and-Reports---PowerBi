
# Insurance Portfolio & Claims Analysis - SQL Server & Power BI

## Problem Statement

This project focuses on analyzing an insurance company's policy portfolio, customer demographics, premium amounts, coverage amounts and claim performance using Microsoft SQL Server and Power BI.

The dashboard helps the insurance company understand:

- Total premium, coverage and claim amounts.
- Distribution of rejected, settled and pending claims.
- Premium contributions across different insurance policy types.
- Claim amounts across different customer age groups.
- Distribution of active and inactive records.
- Individual policy, customer and claim details through drill-through analysis.

## Tools & Technologies Used

- **Microsoft SQL Server:** Database creation and querying.
- **SQL Server Management Studio (SSMS):** Database management and data exploration.
- **Power BI Desktop:** Data modeling and dashboard development.
- **Power Query Editor:** Data preparation and transformation.
- **DAX:** Analytical measures and calculated columns.
- **CSV:** Source dataset.

## Project Workflow

```text
InsuranceData.csv
        |
        v
Microsoft SQL Server
        |
        v
Power BI Data Preparation
        |
        v
Data Modeling & DAX Calculations
        |
        v
Interactive Insurance Dashboard
        |
        v
Drill-through Analysis
```

## Dataset Description

The dataset contains 10,004 records and 13 columns.

| Column | Description |
|---|---|
| PolicyNumber | Insurance policy identifier |
| CustomerID | Customer identifier |
| Gender | Customer gender |
| Age | Customer age |
| PolicyType | Type of insurance policy |
| PolicyStartDate | Policy commencement date |
| PolicyEndDate | Policy expiry date |
| PremiumAmount | Recorded premium amount |
| CoverageAmount | Insurance coverage amount |
| ClaimNumber | Claim record identifier |
| ClaimDate | Recorded claim date |
| ClaimAmount | Recorded claim amount |
| ClaimStatus | Claim outcome or processing status |

### Dataset Overview

| Attribute | Value |
|---|---:|
| Total Raw Records | 10,004 |
| Exact Duplicate Records | 4 |
| Records After Deduplication | 10,000 |
| Unique Policy Numbers | 10,000 |
| Unique Customer IDs | 10,000 |
| Unique Claim Numbers | 10,000 |
| Total Columns | 13 |
| Policy Types | 5 |
| Claim Statuses | 3 |
| Customer Age Range | 18–87 |

### Insurance Policy Types

- Auto
- Health
- Home
- Life
- Travel

### Claim Status Categories

- Pending
- Rejected
- Settled

## Steps Followed

### Step 1: Database Creation

A database named `Insurancedb` was created using Microsoft SQL Server.

```sql
CREATE DATABASE Insurancedb;
```

### Step 2: Data Exploration

The insurance dataset was accessed using the following query:

```sql
USE Insurancedb;

SELECT *
FROM [dbo].[InsuranceData];
```

This query retrieves insurance policy details, customer information, premium amounts, coverage amounts and claim details.

### Step 3: Data Quality Assessment

The original dataset was inspected for missing values and duplicate records.

The following observations were identified:

- Four exact duplicate records.
- 4,355 missing values in the ClaimDate column.
- All records with missing claim dates have Rejected claim status and zero claim amount.
- No missing values in the remaining source columns.

### Step 4: Data Cleaning & Transformation

The following data preparation steps can be used to reproduce the analysis:

- Check column quality, column distribution and column profile.
- Review duplicate records.
- Convert PolicyStartDate, PolicyEndDate and ClaimDate into Date data types.
- Convert premium, coverage and claim amounts into decimal numeric types.
- Convert Age into a whole number.
- Handle NULL values in ClaimDate.
- Create or verify analytical fields for Age Group and Active/Inactive status.

The exact original Power Query transformation sequence could not be verified from the report metadata.

### Step 5: Power BI Data Modeling

The Power BI report references a table named `InsuranceData`.

The following additional analytical fields are used:

- Age Group
- Active/Inactive

These fields support customer segmentation and policy status analysis.

## DAX Measures & Calculations

The following DAX expressions are explicit equivalents of the aggregations identified in the Power BI report. They are not claimed to be recovered original custom measure definitions.

### 1. Total Premium Amount

```dax
Total Premium Amount =
SUM(InsuranceData[PremiumAmount])
```

**Purpose:**

Calculates the total recorded insurance premium amount.

**Visuals Used:**

- Total Premium Amount Card
- Premium Amount Vs Policy Type Bar Chart

### 2. Total Coverage Amount

```dax
Total Coverage Amount =
SUM(InsuranceData[CoverageAmount])
```

**Purpose:**

Calculates the total insurance coverage amount associated with the selected policy records.

**Visuals Used:**

- Total Coverage Amount Card
- Coverage Amount Matrix

### 3. Total Claim Amount

```dax
Total Claim Amount =
SUM(InsuranceData[ClaimAmount])
```

**Purpose:**

Calculates the total recorded claim amount across the selected insurance records.

**Visuals Used:**

- Total Claim Amount Card
- Claim Amount by Age Group Line Chart

The total includes recorded pending claim amounts and should not be interpreted as the amount already paid.

### 4. Count of Gender

```dax
Count of Gender =
COUNTA(InsuranceData[Gender])
```

**Purpose:**

Calculates the number of records associated with each gender category.

**Visual Used:**

- Gender Distribution Card

### 5. Count of Claim Status

```dax
Count of Claim Status =
COUNTA(InsuranceData[ClaimStatus])
```

**Purpose:**

Calculates the number of insurance records associated with each claim status.

**Visual Used:**

- Count Vs Claim Status Ribbon Chart

### 6. Count of Active/Inactive

```dax
Count of Active/Inactive =
COUNTA(InsuranceData[Active/Inactive])
```

**Purpose:**

Calculates the number of records classified as Active or Inactive.

**Visual Used:**

- Active/Inactive Donut Chart

## Calculated Columns

The following calculated-column expressions are illustrative reconstructions. The exact age boundaries and active/inactive classification rule used in the original report could not be verified.

### 1. Age Group

```dax
Age Group =
SWITCH(
    TRUE(),
    ISBLANK(InsuranceData[Age]), BLANK(),
    InsuranceData[Age] <= 30, "Young Adult",
    InsuranceData[Age] <= 60, "Adult",
    "Senior Adult"
)
```

**DAX Functions Used:**

- SWITCH()
- TRUE()
- ISBLANK()
- BLANK()

**Purpose:**

Groups customers into different age categories to perform age-based claim amount analysis.

### 2. Active/Inactive Status

```dax
Active/Inactive =
VAR AsOfDate = DATE(2024, 12, 31)

RETURN
    IF(
        InsuranceData[PolicyStartDate] <= AsOfDate
            && InsuranceData[PolicyEndDate] >= AsOfDate,
        "Active",
        "Inactive"
    )
```

**DAX Functions Used:**

- VAR
- DATE()
- IF()

**Purpose:**

Classifies insurance policies based on whether a reference date falls within the policy validity period.

The reference date above is illustrative and should be replaced with the actual reference date used for the analysis.

## Dashboard Development

The Power BI report consists of three pages:

1. Overview 1
2. Overview 2
3. Drill through Operation

# Page 1: Overview 1

This page focuses on overall insurance portfolio performance, customer demographics and claim analysis.

## 1. Total Premium Amount

- **Visual Type:** Card
- **Field:** PremiumAmount
- **Aggregation:** Sum
- **Calculation:** Total Premium Amount

This KPI represents the total recorded premium amount across selected insurance policies.

## 2. Total Coverage Amount

- **Visual Type:** Card
- **Field:** CoverageAmount
- **Aggregation:** Sum
- **Calculation:** Total Coverage Amount

This KPI represents the overall insurance coverage amount.

## 3. Total Claim Amount

- **Visual Type:** Card
- **Field:** ClaimAmount
- **Aggregation:** Sum
- **Calculation:** Total Claim Amount

This visual summarizes recorded insurance claim amounts.

## 4. Gender Distribution

- **Visual Type:** Grouped Card
- **Category:** Gender
- **Values:** Count of Gender
- **Aggregation:** Count

This visual compares the number of male and female records.

## 5. Count Vs Claim Status

- **Visual Type:** Ribbon Chart
- **X-Axis:** ClaimStatus
- **Y-Axis:** Count of ClaimStatus

**Purpose:**

- Compare settled, rejected and pending claim records.
- Identify the most common claim status.
- Understand the overall distribution of claims.

## 6. Premium Amount Vs Policy Type

- **Visual Type:** Horizontal Bar Chart
- **X-Axis:** Sum of PremiumAmount
- **Y-Axis:** PolicyType

**Purpose:**

- Compare premium amounts across insurance categories.
- Identify the policy type contributing the highest premium amount.
- Understand the distribution of the insurance portfolio.

## 7. Claim Amount by Age Group

- **Visual Type:** Line Chart with Area Fill
- **X-Axis:** Age Group
- **Y-Axis:** Sum of ClaimAmount

**Purpose:**

- Analyze recorded claim amounts across different customer age groups.
- Compare the contribution of each age category to total claim amounts.

The chart represents categorical age-group comparisons rather than a time-based trend.

## 8. Interactive Slicers

Three dropdown slicers were added:

| Slicer | Purpose |
|---|---|
| Customer ID | Filter customer-specific records |
| Policy Number | Filter individual insurance policies |
| Claim Number | Filter individual claim records |

These slicers allow users to perform interactive and detailed analysis.

### Dashboard Snapshot

<img width="884" height="497" alt="image" src="https://github.com/user-attachments/assets/698dc485-8e03-43dc-a8f2-5fdd82dadcda" />

# Page 2: Overview 2

This page focuses on coverage distribution and active/inactive record analysis.

## 1. Coverage Amount by Policy Type & Claim Status

- **Visual Type:** Matrix
- **Rows:** PolicyType
- **Columns:** ClaimStatus
- **Values:** Sum of CoverageAmount

**Purpose:**

- Compare insurance coverage across different policy types.
- Analyze coverage associated with settled, rejected and pending records.
- Provide a detailed cross-category analysis.

## 2. Count of Active/Inactive Claims

- **Visual Type:** Donut Chart
- **Legend:** Active/Inactive
- **Values:** Count of Active/Inactive

**Purpose:**

- Identify the distribution of active and inactive records.
- Compare the relative contribution of both categories.

The original classification rule and reference date should be verified before interpreting the results.

### Dashboard Snapshot

<img width="884" height="494" alt="image" src="https://github.com/user-attachments/assets/6960d5b2-e1aa-4ac1-a177-3f0ec0b3de34" />

# Page 3: Drill through Operation

A dedicated drill-through page was created to enable detailed analysis of individual insurance records.

## Drill-through Configuration

- **Drill-through Field:** PolicyType
- **Visual Type:** Table
- **Navigation:** Back Button

### Fields Displayed

- Policy Number
- Customer ID
- Claim Number
- Age
- Gender
- Coverage Amount
- Premium Amount
- Policy Start Date
- Policy End Date
- Policy Type
- Claim Status
- Claim Date
- Claim Amount
- Age Group
- Active/Inactive

### Purpose

The drill-through functionality allows users to navigate from aggregated policy-type visualizations to detailed insurance records.

A back button enables users to return to the overview page.

### Dashboard Snapshot

<img width="892" height="496" alt="image" src="https://github.com/user-attachments/assets/103ff41e-3199-446c-930f-494c4aa073ab" />

# Insights

The following insights were independently calculated from the supplied CSV dataset. Both raw and deduplicated totals are provided because the exact duplicate-handling behavior of the Power BI model could not be verified.

## 1. Overall Portfolio KPIs

| KPI | Raw Dataset | Deduplicated Dataset |
|---|---:|---:|
| Total Records | 10,004 | 10,000 |
| Total Premium Amount | 5,976,969.88 | 5,974,060.08 |
| Total Coverage Amount | 600,551,497.67 | 600,331,176.46 |
| Total Claim Amount | 16,912,302.73 | 16,904,295.27 |

The source dataset does not specify the currency.

## 2. Claim Status Analysis

Based on the 10,000 deduplicated records:

| Claim Status | Count | Percentage |
|---|---:|---:|
| Rejected | 4,354 | 43.54% |
| Settled | 3,386 | 33.86% |
| Pending | 2,260 | 22.60% |

Rejected claims represent the largest claim-status category in the dataset.

## 3. Claim Amount by Status

| Claim Status | Total Claim Amount |
|---|---:|
| Settled | 10,105,060.19 |
| Pending | 6,799,235.08 |
| Rejected | 0.00 |

Pending claim amounts should not be interpreted as payments already completed.

## 4. Premium Amount by Policy Type

| Policy Type | Total Premium Amount |
|---|---:|
| Travel | 2,475,660.83 |
| Health | 1,199,727.04 |
| Auto | 959,623.10 |
| Life | 734,816.05 |
| Home | 604,233.06 |

Travel insurance contributes the highest total premium amount in the deduplicated dataset.

## 5. Policy Type Distribution

| Policy Type | Records | Percentage |
|---|---:|---:|
| Travel | 4,145 | 41.45% |
| Health | 2,000 | 20.00% |
| Auto | 1,594 | 15.94% |
| Life | 1,248 | 12.48% |
| Home | 1,013 | 10.13% |

Travel insurance represents the largest portion of the analyzed insurance records.

## 6. Gender Distribution

| Gender | Records | Percentage |
|---|---:|---:|
| Male | 5,000 | 50% |
| Female | 5,000 | 50% |

After exact duplicate removal, the dataset contains an equal distribution of male and female records.

## Skills Demonstrated

- SQL Server
- SQL Server Management Studio
- Data Quality Assessment
- Data Cleaning & Transformation
- Power BI Data Modeling
- DAX Measures
- Calculated Columns
- KPI Development
- Matrix Visualization
- Interactive Slicers
- Drill-through Functionality
- Report Navigation
- Insurance Portfolio & Claims Analytics

## Project Structure

```text
Insurance-Portfolio-Claims-Analysis/
│
├── README.md
├── InsuranceData.csv
├── Insurance Analysis and Reports.pbix
│
└── Screenshots/
    ├── Overview_1.png
    ├── Overview_2.png
    └── Drill_Through.png
```

## Conclusion

This project demonstrates the integration of Microsoft SQL Server and Power BI for insurance portfolio and claims analysis.

The report combines premium, coverage and claim amount analysis with customer segmentation, claim status monitoring, interactive filtering and drill-through functionality.

The project demonstrates practical skills in SQL querying, DAX calculations, data visualization and interactive business intelligence report development.

---

**Author:** Preetham Chinthakindi

**Tools Used:** SQL Server | SSMS | Power BI | Power Query | DAX
