# Logistics Operations (Trucking Operations) Analysis

An Exploratory Data Analysis of a US trucking company's operations, January 2022 to December 2024.

## Problem Statement

A trucking company needs to know what drives its revenue, cost, service reliability and safety. This project joins 14 related tables (loads, trips, fuel, maintenance, deliveries, incidents and more) to find these drivers and recommend actions.

## Approach

1. Data loading and quality checks across tables
2. Feature engineering: revenue, fuel cost, maintenance allocation, driver pay and lane margin
3. Univariate, bivariate, multivariate and time-based analysis
4. Hypothesis testing at a 0.05 significance level
5. Business recommendations

## Summary of Findings

- **Punctuality is the biggest problem:** only about 45% of deliveries and 67% of pickups are on time (within 2 hours of schedule).
- **Detention is high:** it averages about 1.5 hours per stop, with about 50,000 hours beyond a 2-hour free window.
- **Lane margins vary widely:** from about 26% to 65%, closely following the base rate per mile.
- **Revenue depends mainly on distance** (correlation about 0.94). Booking type makes little difference.
- **Driver experience shows no clear link** with fuel efficiency, on-time delivery or incident rate.
- **The fleet is old:** about 74% of trucks are 8 or more years old, and 28 of 120 ran no trips.
- **Truck age shows no clear link** with maintenance cost per mile or downtime.
- **Fuel prices fell** from about $4.20 per gallon in 2022 to $3.65 in 2024, while state-wise differences are very small.
- **Demand is steady:** daily load volume shows no significant seasonality.

## Recommendations

1. Improve delivery scheduling and give live arrival-time alerts.
2. Add detention charges to contracts and track detention by facility.
3. Reprice or drop the weakest lanes (about $2.3M extra per year, if volumes hold).
4. Replace old trucks in phases, based on each truck's cost and use.
5. Reduce fuel use through idle limits and speed control (about $0.7M per year for a 3% saving).
6. Run safety training for all drivers, not only new ones.
7. Improve data capture for fuel, odometer and location records.

## Assumptions and Limitations

- Driver pay ($0.60 per mile), truck price ($150,000), salvage value ($30,000), truck life (8 years) and detention value ($50 per hour) are assumed, not from the dataset.
- Margins exclude overheads, insurance, depreciation and tolls.
- The data is simulated. Fuel purchases do not match trip fuel use, and odometer readings are inconsistent.
- Driver turnover could not be modelled, because terminated drivers have no trips in this period.

## Repository Structure

```
├── Logistics_Operations_EDA.ipynb   # Analysis notebook
├── Presentation.pptx                # Summary presentation
├── README.md
└── data/                            # Original CSV files and schema
```

## How to Run

1. Keep all CSV files in the `data/` folder.
2. Install the libraries:
   ```
   pip install pandas numpy matplotlib seaborn scipy scikit-learn jupyter
   ```
3. Open `Logistics_Operations_EDA.ipynb` and select **Run All**.

## Tools Used

Python, pandas, NumPy, Matplotlib, Seaborn, SciPy, scikit-learn
