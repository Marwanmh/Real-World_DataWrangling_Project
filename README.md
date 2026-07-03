# Real-World Data Wrangling Project

A hands-on **data cleaning and wrangling** project that takes a messy, real-world-style orders dataset and turns it into an analysis-ready dataset using Python, Pandas, and NumPy.

## Overview

The raw dataset (`Orders_with_issues.csv`) intentionally contains the kinds of problems found in real production data:

- Dates stored as raw numbers / inconsistent formats
- Missing values across key columns (`OrderID`, `CustomerID`, `ShipCity`, ...)
- Numeric entries that don't make sense (invalid quantities and costs)
- Inconsistent text fields in need of standardization

The notebook walks through the full cleaning pipeline, step by step:

1. **Load & Explore** — preview the data, inspect column types, and profile the issues
2. **Fix Dates & Invalid Numerics** — convert raw values to proper datetimes with `pd.to_datetime` and coerce/repair nonsense numeric entries
3. **Handle Nulls & Standardize Fields** — forward-fill order IDs, impute missing categorical values, and normalize inconsistent text
4. **Feature Engineering** — derive new columns such as `DeliveryDays` (days between order and shipment) and a shipping-status flag
5. **Group & Analyze** — aggregate insights such as average shipping cost per shipping company
6. **Export & Report** — write the final cleaned dataset and print a summary snapshot

## Project Structure

```
├── Real-World_DataWrangling_Project.ipynb   # Full cleaning & wrangling walkthrough
├── Orders_with_issues.csv                   # Raw dataset (before)
├── cleaned_orders_final.csv                 # Cleaned dataset (after)
└── requirements.txt
```

## Tech Stack

- **Python 3.10+**
- **Pandas** — cleaning, transformation, aggregation
- **NumPy** — numeric operations
- **Jupyter Notebook** — interactive walkthrough

## Getting Started

1. Install the dependencies:

   ```bash
   pip install -r requirements.txt
   ```

2. Launch Jupyter and open the notebook:

   ```bash
   jupyter notebook Real-World_DataWrangling_Project.ipynb
   ```

3. Run the cells top to bottom — the cleaned dataset is exported as `cleaned_orders_final.csv`.

## License

Released under the [MIT License](LICENSE).
