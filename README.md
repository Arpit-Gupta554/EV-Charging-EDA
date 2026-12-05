# EV Charging Demand & Infrastructure Analysis

## Project Overview

This project explores EV charging behaviour and charging infrastructure from the perspective of a hypothetical EV charging network operator.

The analysis uses two separate datasets:

- **EV Charging Transactions:** IEEE PES Data Sharing — Electric Vehicle Charging Transactions.
- **EV Charging Infrastructure:** A merged dataset compiled from multiple sources, including OpenStreetMap, OpenChargeMap and EV charging network operators.

The objective is to identify charging demand patterns, energy consumption trends, geographical infrastructure distribution, operator representation, and charging capacity to derive business insights for operational planning and infrastructure expansion.

## Business Problem

EV charging network operators need to understand charging demand patterns and infrastructure distribution to make informed decisions about operational planning, resource allocation, and network expansion.

This project investigates these areas using exploratory data analysis.

## Datasets

### 1. EV Charging Transactions

- Contains individual EV charging session records.
- Used to analyse hourly, weekday, and monthly demand patterns, energy consumption, charger types, and charging locations.

### 2. EV Charging Infrastructure

- Contains charging station information across India.
- Used to analyse state-wise distribution, operator footprint, charging power categories, and connector configurations.

**Note:** The datasets come from different sources and are analysed independently. They are not directly combined.

## Tools & Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## Project Workflow

1. Data loading and initial inspection
2. Data cleaning and validation
3. Exploratory Data Analysis
4. Data visualization
5. Business interpretation and recommendations
6. Limitations and further investigation

## Key Areas of Analysis

- Hourly, weekday, and monthly charging demand
- Energy consumption patterns
- Fast vs. Slow charger usage
- Charging demand by location
- State-wise infrastructure distribution
- Operator footprint and concentration
- Charging power capacity distribution
- Geographic distribution and connector configurations

## Repository Contents

- `EV CHARGING.ipynb` — Main Jupyter Notebook containing the analysis, code, visualizations, and findings.
- `ChargingRecords.csv` — EV charging transactions dataset.
- `Indian_charging_stations.csv` — EV charging infrastructure dataset.

## How to Run the Project

1. Download or clone this repository.
2. Install Python and Jupyter Notebook.
3. Install the required libraries:
   `pip install pandas numpy matplotlib seaborn`
4. Open the Jupyter Notebook.
5. Update the CSV file paths in the notebook according to your local file locations.
6. Run the notebook cells sequentially.

## Business Objective

To translate EV charging demand and infrastructure data into actionable insights that can support operational efficiency, infrastructure planning, and potential network expansion for a hypothetical EV charging network operator.

## Limitations

Refer to the **Limitations & Further Investigation** section in the Jupyter Notebook for dataset-specific limitations and areas requiring additional investigation.
# EV-Charging-EDA
Exploratory Data Analysis of EV charging demand and charging infrastructure using Python.
