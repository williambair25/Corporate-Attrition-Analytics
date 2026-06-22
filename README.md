# Corporate-Attrition-Analytics
# Case Study: Cracking the "Brain Drain" Code 
**Optimizing Employee Retention Through Strategic Data Insights**

## Executive Summary
* **The Challenge:** A growing corporate enterprise experienced an unexpected spike in employee turnover, costing an estimated $1.2M annually in recruiting and onboarding expenses.
* **The Objective:** Identify the primary, hidden drivers behind employee attrition and provide the Executive HR Board with three data-backed, actionable initiatives to improve retention.
* **The Result:** The analysis revealed that **excessive overtime work**, **lack of regular promotions**, and **uncompetitive entry-level salaries in specific technical roles** were the leading indicators of employee flight risk.

---

## 1. The Business Problem
Losing top talent is a multi-million dollar problem. When an experienced employee leaves, the business suffers from a loss of institutional knowledge, a drop in team morale, and substantial hiring fees. 

The HR VP posed a fundamental question: **"We can't stop everyone from leaving, but what specific, controllable workplace factors are driving our highest-performing staff out the door?"**

---

## 2. Technical Methodology & Code
The analysis was performed using **Python (Pandas, Seaborn, Matplotlib)** on an anonymized company dataset consisting of 1,470 employee records and 35 organizational attributes.

### Phase 1: Data Cleaning & Pruning
First, we loaded the data and removed variables with zero variance (columns where every single row contains the exact same value), as they hold no predictive power.

```python
import pandas as pd
import numpy as np

# Load the corporate dataset
df = pd.read_csv("employee_attrition_data.csv")

# Prune redundant columns with zero variance or meaningless IDs
redundant_cols = ['EmployeeCount', 'StandardHours', 'Over18', 'EmployeeNumber']
df_clean = df.drop(columns=redundant_cols)

# Convert Target 'Attrition' to a binary numeric format for deep analysis
df_clean['Attrition_Numeric'] = df_clean['Attrition'].apply(lambda x: 1 if x == 'Yes' else 0)

print(f"Data Cleaned. Retained {df_clean.shape[0]} rows and {df_clean.shape[1]} actionable variables.")
# Grouping data by attrition to isolate the differences in work-life and financial metrics
metrics_summary = df_clean.groupby('Attrition').agg({
    'MonthlyIncome': 'median',
    'DistanceFromHome': 'mean',
    'YearsSinceLastPromotion': 'mean',
    'TotalWorkingYears': 'median'
}).reset_index()

print(metrics_summary)
