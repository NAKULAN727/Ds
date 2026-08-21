# Machine Failure Analysis

## Overview

This project analyzes machine sensor data from a manufacturing plant to identify operating conditions associated with machine failures.

The analysis is divided into:

- Round 2 – Exploratory Data Analysis (EDA) using Python and Pandas
- Round 3 – Data Visualization using Power BI

---

# Round 2 – Exploratory Data Analysis

## Objective

To clean and analyze machine sensor records containing temperature, vibration, operating hours, load percentage, and failure status, and identify conditions associated with machine failures.

## Tools Used

- Python
- Pandas
- NumPy
- Google Colab

## Dataset

The dataset contains machine sensor records with the following major attributes:

- Temperature
- Vibration
- Operating Hours
- Load Percentage
- Failure Status

## Data Processing

The following steps were performed:

1. Imported the machine sensor dataset using Pandas.
2. Examined the structure and summary statistics of the dataset.
3. Identified and handled missing sensor readings using median values.
4. Detected and removed duplicate records.
5. Identified abnormal measurements using the IQR method and treated extreme values.
6. Categorized temperature, vibration, and load into operating ranges.
7. Analyzed failure frequency across different operating ranges.
8. Created a Machine Stress Score.
9. Classified machines based on operating load conditions.
10. Exported the processed dataset for visualization.

## Key Findings

- Machine failures tend to increase under higher temperature and vibration conditions.
- Higher operating load is associated with increased machine stress and failure tendency.

---

# Round 3 – Data Visualization

## Objective

To visualize machine failure patterns and identify high-risk operating conditions using interactive visualizations.

## Tool Used

- Microsoft Power BI

## Visualizations

### 1. Scatter Plot

The scatter plot visualizes:

- Temperature on the X-axis
- Vibration on the Y-axis
- Failure Status using the legend
- Load Percentage using bubble size

This helps identify relationships between temperature, vibration, and machine failures.

### 2. Heatmap

The heatmap visualizes:

- Temperature Range
- Vibration Range
- Average Failure Flag

The color intensity represents the failure rate for different temperature and vibration combinations.

## Dashboard

Both visualizations are combined into a single Power BI dashboard titled:

**Machine Failure Analysis Dashboard**

## Key Insights

- Higher temperature and vibration conditions show increased failure tendency.
- High-risk temperature and vibration combinations can be identified using the heatmap.

## Predictive Maintenance Recommendation

Machines operating under high temperature, high vibration, and high load conditions should be monitored regularly and scheduled for preventive maintenance before failure occurs.

---

# Result

The machine sensor dataset was successfully cleaned, analyzed, and visualized. The analysis identified high-risk operating conditions associated with machine failures and provided a basis for predictive maintenance planning.

---

# Project Workflow

Dataset
   ↓
Python / Pandas
   ↓
Data Cleaning & EDA
   ↓
Processed Dataset
   ↓
Power BI
   ↓
Scatter Plot + Heatmap
   ↓
Failure Pattern Analysis
   ↓
Predictive Maintenance Recommendation

---

## Files

- `machine_sensor_data.csv` – Original dataset
- `cleaned_machine_sensor_data.csv` – Processed dataset
- `Machine_Failure_Analysis.pbix` – Power BI dashboard
- `Round_2_EDA.ipynb` – Google Colab/Python implementation
- `README.md` – Project documentation

## Conclusion

The project demonstrates how Python-based EDA and Power BI visualization can be used together to understand machine operating conditions and support predictive maintenance decisions in a manufacturing environment.
