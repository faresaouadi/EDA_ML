# Titanic Exploratory Data Analysis

This project explores the Titanic dataset with Pandas, NumPy, Matplotlib, and Seaborn. The notebook focuses on understanding passenger demographics, survival patterns, missing values, and relationships between variables.

## Dataset

The data is loaded directly from Seaborn with:

```python
titanic = sns.load_dataset("titanic")
```

Key variables include passenger class, sex, age, fare, survival status, embarkation point, and deck availability.

## Analysis covered

- Dataset structure and descriptive statistics
- Age distribution and passenger class analysis
- Survival rates by class and sex
- Missing-value detection and treatment
- Creation of a passenger category feature
- Fare outlier analysis
- Correlation, scatter, pairwise, and KDE plots
- Survival rates and cross-tabulation

## Notebook

Open [`EDA_ML.ipynb`](EDA_ML.ipynb) for the complete analysis.

## Setup

Create a virtual environment and install the required packages:

```bash
python -m venv .venv
source .venv/bin/activate
pip install pandas numpy matplotlib seaborn notebook
```

Start Jupyter Notebook:

```bash
jupyter notebook
```

Then open `EDA_ML.ipynb`.