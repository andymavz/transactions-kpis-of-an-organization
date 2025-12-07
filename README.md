# Transactions of an Organization - Business Intelligence Analysis

## Introduction

This project analyzes employee travel transaction data from a business using Power BI and DAX (Data Analysis Expressions). The dataset spans from 2022 to 2023 and contains comprehensive information about employee expenses across different locations and expense types. The project demonstrates best practices in data modeling, dimensional design, and business intelligence analytics.

The analysis includes:
- A structured fact table containing transaction details (Transaction ID, Date, Amount, Employee ID, Location ID, Expense Type ID)
- Three dimensional tables for hierarchical analysis (Employee, Location, Expense Type)
- A custom-built Date Table for time-based analytics
- Advanced DAX measures for business insights and trend analysis

## Installation

### Requirements
- **Power BI Desktop** (latest version recommended)
- The project file: `Final Group 1 Project- Transaction Data.pbix`

### Setup Steps

1. **Download Power BI Desktop**
   - Visit [Microsoft Power BI](https://powerbi.microsoft.com/en-us/desktop/) and download the latest version
   - Install the application on your machine

2. **Open the Project**
   - Locate the file `Final Group 1 Project- Transaction Data.pbix` in this repository
   - Double-click to open in Power BI Desktop, or open Power BI Desktop and use File > Open

3. **Data Refresh**
   - Once the file is open, refresh the data connections if prompted
   - Ensure all data sources are properly connected

## Usage

### Navigating the Dashboard

1. **Open the Power BI File**
   - Open `Final Group 1 Project- Transaction Data.pbix` in Power BI Desktop

2. **Explore Visualizations**
   - Navigate through the dashboard tabs to view various analyses
   - Interact with filters and slicers to drill down into specific data

3. **View Reports**
   - Check the modeling and dashboard visualizations for comprehensive insights
   - Use the available measures to analyze trends and patterns

### Available Measures

The following DAX measures are available for analysis:

- **Total Amount 2022**: Sum aggregation of all transaction amounts for the year 2022
- **Total Amount 2023**: Sum aggregation of all transaction amounts for the year 2023
- **Highest Spending State**: Identifies the state with the highest cumulative spend across the entire period
- **Top Expense Type 2023**: Returns the expense type with the highest cumulative spend in 2023
- **Indiana Transaction Count**: Counts total transactions made in Indiana across the full time period
- **Lowest Transaction State 2022**: Returns the state with the lowest number of transactions in 2022

## Code Overview

### Project Structure

The Power BI project is organized into the following components:

#### Data Model
- **Fact Table**: Contains transaction-level data with fields: Transaction ID (PK), Transaction Date, Line-Item ID, Employee ID, Location ID, Expense Type ID, and Amount
- **Employee Dimension**: Contains employee details and attributes
- **Location Dimension**: Contains location information with state hierarchies
- **Expense Type Dimension**: Contains expense categories and classifications
- **Date Table**: Custom DAX-generated table for time-based analysis

#### Data Validation & Transformation
- **Employee ID**: Validated as 4-digit numbers with no leading/lagging spaces or extraneous symbols
- **Location ID**: Numerical IDs (1-5 characters) cleaned of whitespace and special characters
- **Expense Type ID**: 4-digit alphanumeric keys (3 numbers + 1 letter) with strict formatting
- **Transaction Date**: Dates ranging from January 2022 to December 2023

#### Date Table Components
The custom Date Table includes the following columns:
- **Date**: The actual date value
- **Month (Number)**: Numeric representation (1-12)
- **Month (Name)**: Full month names (January-December)
- **Week**: Week number within the year
- **Year**: Calendar year (2022, 2023)
- **Reporting Month**: Concatenated format (Month Name + Year)

#### DAX Measures
All measures are written to support executive reporting and business intelligence:
- Aggregation measures for revenue analysis by year
- State-level spending analysis
- Expense type categorization and tracking
- Transaction frequency analysis by location

#### DAX Measure Implementations

**Aggregate Sum of Amount 2022**
```dax
Aggregate Sum of Amount 2022 = CALCULATE(SUM('Transaction Data (F)'[Amount]),YEAR('Transaction Data (F)'[Transaction Date])=2022)
```
Calculates the total transaction amount for all records in the year 2022.

**Aggregate Sum of Amount 2023**
```dax
Aggreggate Sum of Amount 2023 = CALCULATE(SUM('Transaction Data (F)'[Amount]),YEAR('Transaction Data (F)'[Transaction Date])=2023)
```
Calculates the total transaction amount for all records in the year 2023.

**Expense Type Max 2023**
```dax
Expense Type Max 2023 = 
VAR ExpenseTypeTable =
    SUMMARIZE (
        FILTER(NATURALINNERJOIN('Transaction Data (F)','Expense Type (D)'),YEAR([Transaction Date])=2023),
        [Expense Type],
        "TotalSpend", SUM ( [Amount] )
    )
VAR MaxSpend =
    MAXX ( ExpenseTypeTable, [TotalSpend] )
VAR expType =
    MAXX (
        FILTER ( ExpenseTypeTable, [TotalSpend] = MaxSpend ),
        [Expense Type]
    )
RETURN
    expType
```
Returns the expense type with the highest cumulative spend specifically for the year 2023.

**Max Amount by Abbreviation**
```dax
Max Amount by Abbr = 
VAR StateSpendTable =
    SUMMARIZE (
        NATURALINNERJOIN('Transaction Data (F)','Location (D)'),
        [State Abr],
        "TotalSpend", SUM ( [Amount] )
    )
VAR MaxSpend =
    MAXX ( StateSpendTable, [TotalSpend] )
VAR abbr =
    MAXX (
        FILTER ( StateSpendTable, [TotalSpend] = MaxSpend ),
        [State Abr]
    )
RETURN
    abbr
```
Identifies the state abbreviation associated with the highest cumulative spend across the entire dataset time period.

**State with Lowest Number of Transactions 2022**
```dax
State with Lowest Number of Transactions 2022 = 
VAR TxCountTable =
    SUMMARIZE (
        FILTER(NATURALINNERJOIN('Transaction Data (F)','Location (D)'), YEAR([Transaction Date])=2022),
        [State Name],
        "Count", COUNT ( [Transaction ID] )
    )
VAR MinTx =
    MINX ( TxCountTable, [Count] )
VAR stName =
    MINX (
        FILTER ( TxCountTable, [Count] = MinTx ),
        [State Name]
    )
RETURN
    stName
```
Returns the state name that had the lowest number of transactions during the year 2022.

**Transaction Count Indiana**
```dax
Transaction Count Indiana = 
CALCULATE(COUNT([Transaction ID]),FILTER(NATURALINNERJOIN('Transaction Data (F)','Location (D)'), [State Name]="Indiana"))
```
Counts the total number of transactions made in Indiana across the entire time period of the dataset.

### Data Relationships
All dimension tables are properly related to the fact table, enabling drill-down analysis across multiple dimensions:
- Fact Table → Employee Dimension (via Employee ID)
- Fact Table → Location Dimension (via Location ID)
- Fact Table → Expense Type Dimension (via Expense Type ID)
- Fact Table → Date Table (via Transaction Date)

## Project Visualizations

### Dashboard Overview

![Dashboard](images/dashboard.png)

The main dashboard provides a comprehensive view of the transaction data with interactive elements. It includes key performance indicators, trend analysis, and comparative metrics that allow users to explore employee spending patterns across different dimensions.

### Data Modeling Diagram

![Data Modeling](images/modelling.png)

This diagram illustrates the relational structure of the data model, showing how the fact table (Transaction Data) connects to the dimensional tables (Employee, Location, Expense Type, and Date Table). The model follows star schema principles for optimal query performance and analytical flexibility.

## Images Folder

All visual assets used in this project are stored in the `images/` folder:
- `dashboard.png` - Main Power BI dashboard visualization
- `modelling.png` - Data model relationship diagram

When updating or replacing these visualizations, ensure new images are:
1. Saved in the `images/` folder with descriptive filenames
2. Referenced in this README using the markdown format: `![Description](images/filename.png)`
3. Kept in PNG format for optimal quality and compatibility
4. Named clearly to indicate their purpose within the project

## Summary

This project demonstrates a complete business intelligence solution for analyzing organizational spending data. Through proper data modeling, dimensional design, and DAX calculations, stakeholders can gain meaningful insights into employee travel expenses and spending patterns across different time periods, locations, and expense categories.

For questions or further analysis, refer to the Power BI file or the transaction data information document.
