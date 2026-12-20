# data-mining-lab

Notebooks and reports for the Data Mining course at Mundiapolis University. The work goes from CRISP-DM theory to exploratory analysis, a retail hypothesis test, and a bank marketing classifier.

## Labs

| Lab | Topic | Methods | Entry point |
| :--- | :--- | :--- | :--- |
| [01-intro](labs/01-intro) | CRISP-DM methodology | Lifecycle, data distributions, preprocessing taxonomy, descriptive vs predictive modeling | [PDF report](labs/01-intro/docs/intro-methodology-report.pdf) |
| [02-pandas-matplotlib](labs/02-pandas-matplotlib) | Exploratory data analysis | NumPy, Pandas grouping and filtering, Matplotlib and Seaborn plots | [Notebook](labs/02-pandas-matplotlib/src/pandas-matplotlib-analysis.ipynb) |
| [03-sunday-effect](labs/03-sunday-effect) | Retail basket size, Sunday vs weekdays | Temporal feature engineering, hypothesis testing | [Notebook](labs/03-sunday-effect/src/sunday-effect-analysis.ipynb) |
| [04-bank-marketing](labs/04-bank-marketing) | Term deposit prediction on imbalanced data | Categorical encoding, scaling, class imbalance handling, Logistic Regression, Decision Tree, Random Forest | [Notebook](labs/04-bank-marketing/src/bank-marketing-analysis.ipynb) |

## Datasets

Each lab keeps its CSVs in its own `data/` folder:

- `02-pandas-matplotlib`: `movie_scores.csv`, `office-sales.csv`, `sample-data-export.csv`
- `03-sunday-effect`: `retail-sundays.csv`, `retail-weekdays.csv`, `retail-synthetic-dataset.csv`, plus `data-dictionary.csv`
- `04-bank-marketing`: `bank-marketing.csv`

## Run the notebooks

Requires Python 3.10 or newer.

```bash
git clone git@github.com:ind4x/data-mining-lab.git
cd data-mining-lab
python3 -m venv .venv
source .venv/bin/activate
pip install numpy pandas scikit-learn matplotlib seaborn jupyter
jupyter notebook
```

Open the notebook from the table above. Notebooks live in each lab's `src/` folder.

## License

MIT, as stated in [LICENSE](LICENSE).

## Author

Youssef Fellah - [github.com/ind4x](https://github.com/ind4x)

## Collaborators

None. This is a solo repository. Issues and pull requests are welcome.
