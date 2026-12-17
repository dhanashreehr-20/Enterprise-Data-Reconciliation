# Enterprise Data Reconciliation

### Data Analytics Internship Project – Internship Studio

## Project Overview

This project focuses on integrating customer account records, server logs, and EUR-to-USD exchange rate data to generate accurate USD revenue reports.

The objective was to identify genuine revenue from currently active customers, process valid transactions, reconcile missing exchange rates, analyse monthly revenue trends, and identify the top five customers.

## Business Problem

The company sells digital products to customers across Europe who pay in Euros (EUR), while financial reporting is required in US Dollars (USD).

The required information was stored across three separate sources:
- Customer accounts database
- Server transaction logs
- Daily EUR-to-USD exchange rates

These datasets needed to be cleaned, processed, and integrated to produce reliable revenue reports.

## Tools and Technologies

- Python
- Pandas
- SQLite / SQL
- Regular Expressions (Regex)
- Matplotlib
- Seaborn

## Project Workflow

1. **SQL Extraction:** Retrieved the latest active customer records using `ROW_NUMBER()`.
2. **Transaction Parsing:** Processed server logs using regular expressions and excluded ERROR records.
3. **Exchange Rate Reconciliation:** Handled missing exchange rates using forward fill (`ffill`).
4. **Data Integration:** Merged transactions, exchange rates, and active customer records.
5. **Revenue Calculation:** Converted EUR transaction values into USD.
6. **Data Visualisation:** Analysed monthly USD revenue and identified the top five customers.

## Key Results

| Metric | Result |
|---|---:|
| Latest Active Customers | 14,183 |
| Valid Transactions Parsed | 94,902 |
| Reconciled Transactions | 53,899 |
| Missing Exchange Rates | 0 |
| Missing USD Revenue Values | 0 |

## Dashboard and Analysis

Two CFO dashboard views were created:

- Monthly USD Revenue Analysis
- Top 5 Most Valuable Customers

The highest monthly revenue was recorded in January, at approximately $12.84 million.

## Key Learnings

- SQL-based data extraction and filtering
- Data cleaning and preprocessing using Pandas
- Text processing using regular expressions
- Handling missing values in datasets
- Data integration and revenue calculation
- Data analysis and visualisation

## Project Presentation

The complete project presentation is available in this repository.

**Project developed as part of the Data Analytics Internship at Internship Studio.**
