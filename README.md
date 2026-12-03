# PhonePe Digital Payments Analysis

Exploratory analysis of PhonePe transaction, user, device and demographic data across Indian states and districts, using Python.

## Objective

Study transaction trends, device usage and demographic correlations, check consistency between state-level and district-level data, and turn the results into recommendations.

## Dataset

A single Excel workbook, `PhonePe_Data.xlsx`, covering **2018 Q1 to 2021 Q2**, 36 states and union territories, and 723 unique district names. The workbook is not included in this repository.

| Sheet | Contents |
|---|---|
| `State_Txn and Users` | Transactions, amount, average transaction value (ATV), registered users, app opens |
| `State_TxnSplit` | Transactions and amount by transaction type |
| `State_DeviceData` | Registered users by device brand |
| `District_Txn and Users` | District-level transactions, users and app opens |
| `District Demographics` | Population, area, density, headquarters |

## What the notebook covers

1. **Data loading and understanding:** structure, summary statistics, data types, missing values
2. **Exploratory analysis:** state-wise trends, transaction types, device brands, most populous districts, ATV, app opens
3. **Data quality checks:** state totals compared with summed district data
4. **Merging and advanced analysis:** users-to-population ratio, density correlation, amount per user, device brand share
5. **Visualisation:** line, bar, pie and scatter charts
6. **Insights and recommendations**

## Key findings

**Transaction volume**

| Year | Transactions (billions) |
|---|---|
| 2018 | 1.08 |
| 2019 | 4.08 |
| 2020 | 7.97 |
| 2021 (Q1 and Q2 only) | 7.40 |

The first half of 2021 alone reached about 93% of the 2020 total.

**States**

| Measure | Top 5 | Bottom 5 |
|---|---|---|
| Total transactions | Karnataka, Maharashtra, Telangana, Andhra Pradesh, Rajasthan | Lakshadweep, Andaman & Nicobar Islands, Ladakh, Mizoram, Meghalaya |
| Average transaction value | Ladakh, Andaman & Nicobar Islands, Mizoram, Manipur, Nagaland | Karnataka, Dadra & Nagar Haveli and Daman & Diu, Maharashtra, West Bengal, Delhi |

**Devices:** Xiaomi is the leading brand by registered users in 35 of 36 states and union territories. Sikkim is the exception, where Samsung leads.

**Demographics:** Population density and district transaction volume have a weak positive correlation (r ≈ 0.31).

**Data quality**
- `Amount (INR)` has 1 missing value in the state data.
- The district data has 28 missing `Code` values and 4 missing `ATV (INR)` values.
- Andhra Pradesh's total amount is about ₹3.86 trillion from district data but ₹3.19 trillion from state data. The missing state value is the likely cause.

## Recommendations

- Focus marketing campaigns on states with low transaction activity.
- Improve digital payment awareness and internet access in underserved districts.
- Promote PhonePe across different device brands.
- Study high-performing states to understand what drives their growth.
- Monitor quarterly trends to spot growth opportunities.

## Limitations

- Registered users appear to be cumulative, but the users-to-population, amount-per-user and device brand analyses sum them across quarters. Absolute values are inflated (some states show more users than residents) and should not be read as real per-person figures.
- Merging district transactions with demographics on state and district name keeps 8,792 of 10,248 rows, so the correlation excludes about 14% of records.
- The demographics sheet contains zero values for population, area and density, which were not cleaned.
- Andhra Pradesh figures based on state-level amount are affected by the data gap above.

## Tech stack

Python 3, pandas, Matplotlib, Jupyter Notebook

## How to run

1. Clone this repository.
2. Install the dependencies:
   ```bash
   pip install pandas matplotlib openpyxl notebook
   ```
3. Place `PhonePe_Data.xlsx` in the project folder.
4. In the first cell of the notebook, set the file path:
   ```python
   df = "PhonePe_Data.xlsx"
   ```
5. Open and run the notebook:
   ```bash
   jupyter notebook PhonePe_DigitalPayment.ipynb
   ```

The notebook also exports `district_codes.csv`, a mapping of district names to district codes.
