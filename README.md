# my-Fourth-Repository-
# ============================================
# Data Cleaning & Reporting Automation Project
# File: src/automation.py
# ============================================

import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import os

# ============================================
# CREATE PROJECT FOLDERS
# ============================================

os.makedirs("data", exist_ok=True)
os.makedirs("reports", exist_ok=True)

# ============================================
# LOAD DATASET
# ============================================

file_path = "data/raw_sales_data.csv"

try:
    df = pd.read_csv(file_path)
    print("Dataset Loaded Successfully!\n")
except FileNotFoundError:
    print("Error: Dataset file not found.")
    exit()

# ============================================
# DISPLAY ORIGINAL DATA
# ============================================

print("Original Dataset:")
print(df.head())

# ============================================
# DATA CLEANING
# ============================================

print("\nStarting Data Cleaning Process...")

# Remove duplicate rows
duplicate_count = df.duplicated().sum()
df.drop_duplicates(inplace=True)

print(f"Removed {duplicate_count} duplicate rows.")

# ============================================
# HANDLE MISSING VALUES
# ============================================

# Fill missing text values
df["Customer Name"] = df["Customer Name"].fillna("Unknown")
df["Region"] = df["Region"].fillna("Not Specified")
df["Product"] = df["Product"].fillna("Unknown Product")
df["Category"] = df["Category"].fillna("Unknown Category")

# Fill missing numeric values
df["Quantity"] = df["Quantity"].fillna(df["Quantity"].mean())
df["Price"] = df["Price"].fillna(df["Price"].mean())
df["Sales"] = df["Sales"].fillna(df["Sales"].mean())

# ============================================
# STANDARDIZE DATA
# ============================================

df["Customer Name"] = df["Customer Name"].str.title()
df["Region"] = df["Region"].str.upper()
df["Category"] = df["Category"].str.title()

# ============================================
# CONVERT DATA TYPES
# ============================================

df["Quantity"] = pd.to_numeric(df["Quantity"], errors="coerce")
df["Price"] = pd.to_numeric(df["Price"], errors="coerce")
df["Sales"] = pd.to_numeric(df["Sales"], errors="coerce")

# ============================================
# REMOVE INVALID VALUES
# ============================================

# Remove rows with negative sales
negative_sales = len(df[df["Sales"] < 0])
df = df[df["Sales"] >= 0]

print(f"Removed {negative_sales} rows with negative sales.")

# Remove rows with missing numeric data
df.dropna(subset=["Quantity", "Price", "Sales"], inplace=True)

# ============================================
# SAVE CLEANED DATA
# ============================================

cleaned_file = "data/cleaned_sales_data.csv"
df.to_csv(cleaned_file, index=False)

print("\nCleaned Dataset Saved Successfully!")

# ============================================
# GENERATE SUMMARY STATISTICS
# ============================================

total_sales = df["Sales"].sum()
average_sales = df["Sales"].mean()
max_sales = df["Sales"].max()
min_sales = df["Sales"].min()

top_region = df.groupby("Region")["Sales"].sum().idxmax()

top_product = (
    df.groupby("Product")["Sales"]
    .sum()
    .idxmax()
)

total_records = len(df)

# ============================================
# GENERATE TEXT REPORT
# ============================================

report = f"""
========================================
        SALES ANALYSIS REPORT
========================================

Total Records Processed : {total_records}

Total Sales             : {total_sales:.2f}
Average Sales           : {average_sales:.2f}
Highest Sale            : {max_sales:.2f}
Lowest Sale             : {min_sales:.2f}

Top Performing Region   : {top_region}
Top Selling Product     : {top_product}

========================================
Data Cleaning Completed Successfully
========================================
"""

report_path = "reports/sales_report.txt"

with open(report_path, "w") as file:
    file.write(report)

print("\nReport Generated Successfully!")

# ============================================
# VISUALIZATION 1
# SALES BY REGION
# ============================================

region_sales = df.groupby("Region")["Sales"].sum()

plt.figure(figsize=(8, 5))

region_sales.plot(kind="bar")

plt.title("Sales by Region")
plt.xlabel("Region")
plt.ylabel("Total Sales")

plt.tight_layout()

chart1_path = "reports/sales_by_region.png"

plt.savefig(chart1_path)

print("Sales by Region Chart Saved!")

# ============================================
# VISUALIZATION 2
# TOP PRODUCTS
# ============================================

product_sales = (
    df.groupby("Product")["Sales"]
    .sum()
    .sort_values(ascending=False)
    .head(5)
)

plt.figure(figsize=(8, 5))

product_sales.plot(kind="bar")

plt.title("Top 5 Products by Sales")
plt.xlabel("Product")
plt.ylabel("Sales")

plt.tight_layout()

chart2_path = "reports/top_products.png"

plt.savefig(chart2_path)

print("Top Products Chart Saved!")

# ============================================
# EXPORT TO EXCEL
# ============================================

excel_path = "reports/cleaned_sales_report.xlsx"

with pd.ExcelWriter(excel_path, engine="openpyxl") as writer:
    df.to_excel(writer, sheet_name="Cleaned Data", index=False)

print("Excel Report Exported!")

# ============================================
# FINAL MESSAGE
# ============================================

print("\n===================================")
print(" AUTOMATION COMPLETED SUCCESSFULLY ")
print("===================================")

print(f"\nCleaned Data File : {cleaned_file}")
print(f"Text Report       : {report_path}")
print(f"Excel Report      : {excel_path}")
print(f"Charts Saved In   : reports/")