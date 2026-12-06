# Data Mining Lab

This repository hosts practical implementations, statistical analyses, and
data mining architectures developed for the Data Mining and Business Intelligence
curriculum at Mundiapolis University.

---

## Laboratory Overview

The laboratory modules progress from foundational methodology to exploratory data analysis, statistical hypothesis validation, and supervised classification:

| Laboratory | Domain & Topic | Core Methodology | Primary Deliverables | Reference |
| :--- | :--- | :--- | :--- | :--- |
| **[01-intro](labs/01-intro)** | CRISP-DM Foundations & Methodology | Theoretical lifecycle, data distributions, preprocessing taxonomy, descriptive vs predictive modeling | Technical Methodology Report | [Report](labs/01-intro/docs/intro-methodology-report.pdf) |
| **[02-pandas-matplotlib](labs/02-pandas-matplotlib)** | Exploratory Data Analysis & Visualization | NumPy vectorization, Pandas grouping and filtering, multi-axis statistical plotting (Matplotlib, Seaborn) | Sales & demographic EDA | [Notebook](labs/02-pandas-matplotlib/src/pandas-matplotlib-analysis.ipynb) |
| **[03-sunday-effect](labs/03-sunday-effect)** | Statistical Validation & Retail Analytics | Multi-city transactional analysis, temporal feature engineering, basket size hypothesis testing ("Sunday Effect") | Retail discovery study | [Notebook](labs/03-sunday-effect/src/sunday-effect-analysis.ipynb) |
| **[04-bank-marketing](labs/04-bank-marketing)** | Predictive Modeling & Imbalanced Classification | Categorical encoding, standard scaling, class imbalance handling, Logistic Regression, Decision Tree, Random Forest | Term deposit classifier | [Notebook](labs/04-bank-marketing/src/bank-marketing-analysis.ipynb) |

---

## Repository Structure

The repository is organized into the following layout:

```text
data-mining-lab/
├── labs/
│   ├── 01-intro/                      # CRISP-DM methodology and theoretical report
│   ├── 02-pandas-matplotlib/          # Exploratory data analysis and visualization
│   ├── 03-sunday-effect/              # Retail transaction hypothesis testing
│   └── 04-bank-marketing/             # Imbalanced classification modeling
├── .gitignore                         # Python, Jupyter, and editor ignore rules
├── LICENSE                            # MIT License
└── README.md                          # Repository overview and usage guide
```

---

## General Running Instructions

Follow the setup steps below to configure a local Python environment and execute the laboratory notebooks.

### Prerequisites

- **Python:** 3.10 or higher
- **Git**
- **Virtual Environment Tooling:** `venv`

### Setup and Environment

1. **Clone the repository:**
   ```bash
   git clone git@github.com:ind4x/data-mining-lab.git
   cd data-mining-lab
   ```

2. **Create and activate a virtual environment:**
   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   ```

3. **Install dependencies:**
   ```bash
   pip install numpy pandas scikit-learn matplotlib seaborn jupyter
   ```

### Executing Laboratories

Launch Jupyter Notebook from the repository root:

```bash
jupyter notebook
```

Navigate to the `src/` directory in any laboratory folder (`labs/02-pandas-matplotlib`, `labs/03-sunday-effect`, or `labs/04-bank-marketing`) and execute the `.ipynb` notebook.

---

## Technology Stack

The laboratories rely on the following core tools and libraries:

- **Language:** Python 3
- **Data Engineering:** NumPy, Pandas
- **Machine Learning & Modeling:** Scikit-learn
- **Data Visualization:** Matplotlib, Seaborn
- **Interactive Development:** Jupyter Notebook

---

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## Author

- **Author:** Youssef Fellah ([ind4x_](https://github.com/ind4x))
- **Institution:** Mundiapolis University, Engineering Cycle
