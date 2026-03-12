
# Farmers Insurance Data Analysis using SQL

## Project Overview

This project involves analysing a dataset related to **Farmers Insurance Coverage in India** using SQL. The goal of the assignment is to extract meaningful insights from the dataset by writing SQL queries that perform data retrieval, filtering, and aggregation.

The project demonstrates the use of fundamental SQL concepts such as **SELECT statements, filtering conditions, grouping, ordering, and aggregate functions** to analyse insurance data across different states and districts.

---

## Objective

The objective of this project is to practice and apply SQL concepts to analyse farmers insurance data and answer analytical questions related to:

* State-wise insurance coverage
* Premium amounts paid by farmers and government
* Number of farmers covered under the insurance scheme
* District-level analysis of insurance data
* Trends in insured land area across years

---

## Dataset

The dataset used in this project is **Farmers Insurance Data** stored in the database:

```
ndap
```

Main table used:

```
farmersinsurancedata
```

### Important Columns in the Dataset

* srcStateName – Name of the state
* srcDistrictName – Name of the district
* srcYear – Year of record
* TotalFarmersCovered – Number of farmers covered under insurance
* InsuredLandArea – Area of land insured
* SumInsured – Total insured value
* FarmersPremiumAmount – Premium amount paid by farmers
* StatePremiumAmount – Premium contribution by state government
* GOVPremiumAmount – Premium contribution by central government
* GrossPremiumAmountToBePaid – Total premium amount payable
* TotalPopulationRural – Rural population in the district
* InsuranceUnits – Number of insurance units

---

## SQL Concepts Used

The project demonstrates the following SQL concepts:

* SELECT statements
* Filtering data using **WHERE**
* Aggregation using **SUM and AVG**
* **GROUP BY** for grouping data
* **ORDER BY** for sorting results
* Conditional filtering with multiple conditions

---

## Tasks Performed

### 1. Data Retrieval

Basic queries were written to retrieve information from the dataset such as:

* Listing all states in the dataset
* Extracting state-level information from the insurance data

---

### 2. Data Filtering

Filtering conditions were applied to analyse specific subsets of the dataset, such as:

* Records for a specific year (e.g., 2020)
* Districts with rural population greater than one million
* Data related to a specific state (e.g., Himachal Pradesh)

---

### 3. Aggregation and Grouping

Aggregation functions were used to summarise insurance data.

Examples include:

* Calculating total farmers covered by state
* Summing premium amounts
* Calculating average insured land area per year
* District-level aggregation of farmers covered

---

### 4. Premium Analysis

Queries were written to analyse the premium contributions from different sources:

* Farmers
* State government
* Central government

These were combined to calculate **total premium amounts for each state**.

---

## Key Insights from the Analysis

* Insurance coverage varies significantly across states and districts.
* Premium contributions come from multiple sources including farmers and government bodies.
* Aggregation of insurance data helps identify regions with higher insurance coverage.
* District-level analysis provides insights into local insurance participation.

---

## Project Structure

```
farmers-insurance-sql-analysis
│
├── SQL_Assg_Farmers_Insurance_Questions_Starter.sql
├── Executive Summary - SQL Assignment.pdf
└── README.md
```

---

## Tools Used

* MySQL
* SQL
* MySQL Workbench / Command Line
* NDAP Dataset

---

## Author

Vandana Negi
