# MATH331Project
Stock price stuff data

import kagglehub
import pandas as pd
import glob
import os

# Download latest version, netflix is nflx
nflx = kagglehub.dataset_download("adilshamim8/netflix-stock-price-history")

print("Path to dataset files:", nflx)

# Download latest version, pfizer is pfe
pfe = kagglehub.dataset_download("varpit94/pfizer-stock-data")

print("Path to dataset files:", pfe)

# Download datasets
nflx = kagglehub.dataset_download("adilshamim8/netflix-stock-price-history")
pfe = kagglehub.dataset_download("varpit94/pfizer-stock-data")

# Find CSV files
nflx_file = glob.glob(os.path.join(nflx, "*.csv"))[0]
pfe_file = glob.glob(os.path.join(pfe, "*.csv"))[0]

# Load datasets
netflix = pd.read_csv(nflx_file)
pfizer = pd.read_csv(pfe_file)

# Inspect column names
print("Netflix columns:", netflix.columns.tolist())
print("Pfizer columns:", pfizer.columns.tolist())

# Add company identifiers
netflix["Company"] = "Netflix"
pfizer["Company"] = "Pfizer"

# Combine datasets
stocks = pd.concat([netflix, pfizer], ignore_index=True)

# Convert dates
stocks["Date"] = pd.to_datetime(stocks["Date"])

# Create monthly identifier
stocks["Month"] = stocks["Date"].dt.to_period("M")

# Find highest daily High price for each company each month
monthly_stocks = (
    stocks.groupby(["Company", "Month"])["High"]
    .max()
    .reset_index()
)

# Convert month to datetime
monthly_stocks["Month"] = monthly_stocks["Month"].dt.to_timestamp()

# Sort results
monthly_stocks = monthly_stocks.sort_values(["Company", "Month"])

# Save merged monthly dataset
monthly_stocks.to_csv("monthly_stock_prices.csv", index=False)

print(monthly_stocks.head(20))
print("Saved monthly_stock_prices.csv")

# Check dataset information
print("\nDataset information:")
print(monthly_stocks.info())

# Check date ranges for each company
print("\nDate ranges:")
print(monthly_stocks.groupby("Company")["Month"].agg(["min", "max", "count"]))

# Check for missing values
print("\nMissing values:")
print(monthly_stocks.isnull().sum())

# Check the last 5 observations for each company
print("\nMost recent observations:")
print(monthly_stocks.groupby("Company").tail(5))
