# Analyzing-Smart-City-Bike-Sharing-Data-using-Power-BI
In this repository, we can see the DAX functions and measures to create an insightful dashboards and reports.
# Analyzing Smart City Bike Sharing Data using Power BI | Power BI

## Project Overview

This project analyses bike-sharing station data using **Microsoft Power BI** to understand station availability, operational status, bike capacity and usage patterns across different city contracts.

The objective is to transform raw data into meaningful insights through data cleaning, data modelling, DAX calculations and interactive visualisation.

## Project Objectives

- Import and explore the bike-sharing dataset.
- Clean and transform data using Power Query.
- Develop a logical data model using fact and dimension tables.
- Create DAX measures and calculated columns.
- Analyse bike availability and station performance across cities.
- Build an interactive Power BI dashboard.
- Present key findings and operational recommendations.

## Dataset Overview

| Description | Details |
|---|---:|
| Total Records | 2,856 |
| Total Columns | 12 |
| City / Contract Names | 25 |
| Distinct Bike IDs | 1,028 |
| Open Records | 2,650 |
| Closed Records | 206 |
| Missing Values | 0 |
| Exact Duplicate Rows | 0 |

**Key fields:** Bike ID, Station Name, Address, Position, Status, Contract Name, Bike Stands, Available Bike Stands, Available Bikes and Last Update.

## Tools & Technologies

- **Power BI Desktop** – Data modelling and dashboard development
- **Power Query** – Data cleaning and transformation
- **DAX** – Measures and calculated columns
- **Microsoft Excel** – Dataset exploration and validation

## Data Preparation

The following data preparation activities are included:

- Reviewed column names and data quality.
- Checked missing values and exact duplicate records.
- Standardised data types.
- Cleaned text and date/time fields.
- Reviewed repeated bike identifiers.
- Prepared data for analytical modelling.

## Data Modelling

The proposed model follows a star-schema approach:

- **Fact Table:** Bike Station Observations
- **Dimension Tables:** Date, Station and City/Contract

Relationships are designed to support filtering and analysis across stations, dates and city contracts.

## Dashboard Analysis and Data Model View:

Data Model View:
<img width="940" height="512" alt="image" src="https://github.com/user-attachments/assets/991df637-4e55-46bd-b82b-c18ebac61911" />


Dashboard: page 1- Overview and Key Performance Indicators.

<img width="940" height="528" alt="image" src="https://github.com/user-attachments/assets/df36afa4-a88c-442c-9322-9d9d04551a1b" />


page 2 - Station Performance & Operational Insights.

<img width="940" height="524" alt="image" src="https://github.com/user-attachments/assets/6e15b443-19d9-4e9d-bf68-3407336553be" />


The Power BI dashboard focuses on:

1. **Station Status Analysis** – Open and closed station observations.
2. **City-wise Analysis** – Comparison of operational records across contracts.
3. **Bike Availability** – Available bikes and available docking stands.
4. **Capacity Analysis** – Comparison of bike availability with station capacity.
5. **Time-based Analysis** – Changes in station observations over time.
6. **Station-level Details** – Operational information for individual stations.

## Key Findings

- The dataset contains 2,856 observations across 25 city/contract categories.
- 2,650 records are marked OPEN and 206 are marked CLOSED.
- The dataset contains 1,028 distinct bike identifiers.
- Repeated bike identifiers require careful handling when analysing observations.
- Station availability and capacity can be used to identify locations requiring operational review.


## Conclusion

This project demonstrates an end-to-end Power BI analytics workflow involving data cleaning, data modelling, DAX and interactive dashboard development. It provides insights into bike-sharing station operations and supports data-driven decisions for improving urban mobility services.

---

**Project:** Smart City Bike Sharing Data Analysis  
**Domain:** Urban Mobility & Transportation Analytics  
**Tools:** Power BI | Power Query | DAX | Excel
