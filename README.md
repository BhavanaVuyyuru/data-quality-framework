# Data Quality Framework

## Overview
Automated data validation and quality monitoring framework that runs
configurable checks across datasets and generates severity-rated reports.
Built to mirror production data quality systems used at companies like
HCA Healthcare, Airbnb, and Netflix.

## Tech Stack
- Python 3.10
- pandas
- Google Colab

## Validation Checks Supported

| Check | Description |
|-------|-------------|
| `not_null` | Ensures no missing values |
| `unique` | Ensures no duplicate values |
| `min_value` | Validates minimum numeric threshold |
| `allowed_values` | Validates against a list of valid values |

## Severity Levels

| Level | Meaning |
|-------|---------|
| `CRITICAL` | Column missing entirely |
| `HIGH` | Nulls or duplicates found |
| `MEDIUM` | Value range or type violation |
| `OK` | Check passed |

## How to Run
Open the notebook in Colab and run all cells.

## Sample Output
```
✅ good_orders: 5/5 checks passed
❌ bad_orders:  0/5 checks passed | 5 failed
```
