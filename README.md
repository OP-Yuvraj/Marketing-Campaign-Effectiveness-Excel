# Marketing Campaign Effectiveness Analysis (Excel)

An end-to-end **Microsoft Excel data analytics project** focused on
understanding customer behaviour, evaluating marketing campaign
performance, and identifying opportunities to improve campaign
effectiveness.

> **Project scope:** This is an Excel-only project. The analysis and
> dashboard are built in Microsoft Excel using formulas, PivotTables,
> PivotCharts, and Excel visualisation features. Power BI is not part of
> this project.

------------------------------------------------------------------------

## Project Overview

Marketing teams need to understand which campaigns attract customer
responses, which customer groups are more engaged, and how customers
purchase products across different channels.

This project analyses an iFood customer marketing dataset to explore
customer demographics, purchasing behaviour, product spending, and
campaign acceptance. The goal is to turn raw customer data into useful
business insights that can support better marketing decisions.

## Business Objectives

-   Measure customer response and acceptance rates across marketing
    campaigns.
-   Compare campaign performance and identify campaigns with stronger
    customer engagement.
-   Understand customer demographics and purchasing behaviour.
-   Analyse spending across product categories.
-   Compare web, catalogue, and store purchasing activity.
-   Identify customer segments that may be useful for future targeted
    campaigns.
-   Present key findings and recommendations in an interactive Excel
    dashboard.

## Dataset

-   **Dataset:** iFood customer marketing dataset
-   **Records:** Approximately 2,205 customer records in the cleaned
    dataset
-   **Data type:** Customer demographics, household information, product
    spending, purchase channels, and campaign response indicators.

The dataset includes fields such as:

  -----------------------------------------------------------------------
  Area                                Example columns
  ----------------------------------- -----------------------------------
  Customer profile                    `ID`, `Year_Birth`, `Education`,
                                      `Marital_Status`, `Income`

  Household                           `Kidhome`, `Teenhome`

  Purchase behaviour                  `NumDealsPurchases`,
                                      `NumWebPurchases`,
                                      `NumCatalogPurchases`,
                                      `NumStorePurchases`

  Product spending                    `MntWines`, `MntFruits`,
                                      `MntMeatProducts`,
                                      `MntFishProducts`,
                                      `MntSweetProducts`, `MntGoldProds`

  Campaign response                   `AcceptedCmp1`--`AcceptedCmp5`,
                                      `Response`

  Customer activity                   `Recency`, `NumWebVisitsMonth`,
                                      `Complain`, `Dt_Customer`
  -----------------------------------------------------------------------

*Column names should be checked against the final workbook, as names may
differ if they were standardised during cleaning.*

## Tools and Excel Features

-   Microsoft Excel
-   Excel Tables
-   Excel formulas and functions
-   Sorting, filtering, and conditional formatting
-   PivotTables and PivotCharts
-   Charts and dashboard layout
-   Descriptive statistics and correlation analysis

## Project Workflow

1.  **Business understanding** --- defined the marketing problem,
    objectives, and analysis questions.
2.  **Dataset understanding** --- reviewed the dataset structure and
    prepared a data dictionary.
3.  **Data cleaning** --- inspected missing values, duplicates,
    inconsistent entries, and data formats; prepared a cleaned dataset.
4.  **Exploratory Data Analysis (EDA)** --- performed descriptive,
    univariate, bivariate, and multivariate analysis.
5.  **PivotTable analysis** --- summarised customer, campaign, product,
    and channel performance.
6.  **PivotChart visualisation** --- converted important summaries into
    charts for easier interpretation.
7.  **KPI development** --- defined relevant measures for customer
    activity, spending, campaign response, and purchase channels.
8.  **Business insights and recommendations** --- interpreted the
    results and identified possible actions for marketing teams.
9.  **Excel dashboard** --- bring the most useful KPIs and
    visualisations together in a clear, filterable dashboard.

## Key KPIs

The project can include the following measures, subject to the final
workbook's available fields and calculations:

  -----------------------------------------------------------------------
  KPI                                 What it measures
  ----------------------------------- -----------------------------------
  Total Customers                     Number of customers included in the
                                      analysis

  Average Customer Spending           Average recorded product spending
                                      per customer

  Total Customer Spending             Sum of recorded spending across the
                                      selected product categories

  Campaign Acceptance Rate            Share of customers who accepted a
                                      particular campaign

  Latest Campaign Response Rate       Share of customers who responded to
                                      the latest campaign

  Average Income                      Average customer income recorded in
                                      the dataset

  Web Purchase Activity               Recorded purchases made through the
                                      web channel

  Catalogue Purchase Activity         Recorded purchases made through the
                                      catalogue channel

  Store Purchase Activity             Recorded purchases made in stores
  -----------------------------------------------------------------------

For binary campaign fields, acceptance rate is generally calculated as
the average of the 0/1 field and formatted as a percentage. Use each
campaign's own response column rather than a combined campaign category
when measuring individual campaign performance.

## Workbook Structure

The Excel workbook is organised into analysis-focused worksheets. The
exact sheet names may vary slightly depending on the final workbook
version.

  Worksheet             Purpose
  --------------------- ----------------------------------------------------
  `raw_dataset`         Original source data retained for reference
  `cleaning_dataset`    Cleaned dataset used for analysis
  `data_dictionary`     Field descriptions and data definitions
  `EDA`                 Exploratory analysis and statistical summaries
  `pivot_analysis`      PivotTable-based analysis
  `pivot_charts`        Charts created from PivotTable summaries
  `KPI_Analysis`        KPI definitions and calculated values, if included
  `Business_Insights`   Findings and business recommendations
  `Dashboard`           Final Excel dashboard, if included

## Business Questions Explored

-   Which marketing campaigns have higher customer acceptance rates?
-   How does customer spending vary across product categories?
-   Which purchase channel is used most frequently?
-   How do customer characteristics relate to purchasing behaviour?
-   Are customers with different household profiles showing different
    purchase patterns?
-   Which customer groups could be considered for more targeted
    marketing?

## Business Value

The analysis can help a marketing team:

-   Compare campaign engagement using consistent measures.
-   Understand customer purchasing patterns.
-   Identify product categories that contribute strongly to customer
    spending.
-   Review channel usage when planning campaign distribution.
-   Form evidence-based ideas for customer segmentation and future
    campaigns.

The findings are descriptive and based on the dataset. They should not
be treated as proof that a campaign caused a particular purchasing
outcome.

## How to Use the Project

1.  Download or open the Excel workbook in Microsoft Excel.
2.  Start with the `data_dictionary` worksheet to understand the fields.
3.  Review `cleaning_dataset` to see the data used for analysis.
4.  Explore the `EDA`, `pivot_analysis`, and `pivot_charts` worksheets.
5.  Review the KPI definitions and calculations, where available.
6.  Open the Excel dashboard and use its filters or slicers, if
    configured, to explore the results.
7.  Read `Business_Insights` for the interpretation and recommendations.

## Project Status

This repository/project documents an Excel-based marketing analytics
workflow. Update this section as the workbook and final dashboard are
completed.

## Skills Demonstrated

-   Data cleaning and preparation in Excel
-   Exploratory data analysis
-   Descriptive statistics
-   PivotTable and PivotChart analysis
-   KPI definition and calculation
-   Marketing and customer analytics
-   Business insight generation
-   Dashboard design and data storytelling

## Author 
Yuvraj Singh
