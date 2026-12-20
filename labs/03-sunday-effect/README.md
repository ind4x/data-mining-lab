# Lab 03: The "Sunday Effect" Retail Transaction Analysis

Exploratory data analysis and statistical comparison of Sunday versus weekday purchasing behavior on a multi-city Moroccan retail dataset.

## Contents

| Path | Description |
| :--- | :--- |
| [src/sunday-effect-analysis.ipynb](src/sunday-effect-analysis.ipynb) | End-to-end analysis notebook covering data cleaning, Sunday/weekday partitioning, hypothesis testing, and city-level breakdowns |
| [data/retail-synthetic-dataset.csv](data/retail-synthetic-dataset.csv) | Full transaction log across stores and cities (3,515 rows) |
| [data/retail-sundays.csv](data/retail-sundays.csv) | Filtered Sunday transactions (550 rows) |
| [data/retail-weekdays.csv](data/retail-weekdays.csv) | Filtered weekday transactions (2,965 rows) |
| [data/data-dictionary.csv](data/data-dictionary.csv) | Variable definitions, types, constraints, and preprocessing notes (10 fields) |
| [docs/distribution-amounts-plot.png](docs/distribution-amounts-plot.png) | Basket amount distribution comparison plot |
| [docs/revenue-contribution-plot.png](docs/revenue-contribution-plot.png) | Revenue contribution breakdown plot |

## Running the Notebook

```bash
cd src
jupyter notebook sunday-effect-analysis.ipynb
```
