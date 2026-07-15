# Titanic Survival Analysis

Exploratory data analysis, statistical analysis and a machine learning model built on the
Titanic dataset, for the BCS 404 project at Accra Technical University.

**Name:** Richard Chinedu Okoro
**ID:** 01259658B
**Course:** BCS 404 - Introduction to Data Science with Python
**Lecturer:** Dr. Joseph Dadzie
**Academic Year:** 2025/2026, Second Semester

## Overview

This project works through the full data science pipeline in Python: acquiring the Titanic
dataset, cleaning it, visualising it, running statistical analysis, and building a Logistic
Regression model to predict passenger survival.

## Repository Structure

```
├── data/
│   └── titanic.csv          # Titanic dataset (891 passengers), from Kaggle
├── notebooks/
│   └── titanic_analysis.ipynb   # Full analysis notebook, run top to bottom
├── report/
│   ├── Project_Report.docx  # Written report (cover page, methodology, results, references)
│   └── Project_Report.pdf   # PDF version of the report
└── README.md
```

## Dataset

Titanic dataset from Kaggle: https://www.kaggle.com/competitions/titanic/data

## Requirements

- Python 3
- pandas
- numpy
- matplotlib
- seaborn
- scikit-learn

Install with:
```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

## How to Run

1. Clone this repository.
2. Install the requirements listed above.
3. Open `notebooks/titanic_analysis.ipynb` in Jupyter Notebook or Jupyter Lab.
4. Run all cells from top to bottom (Cell > Run All).

## Summary of Findings

- Missing values handled: `Age` filled with the median, `Embarked` filled with the mode, `Cabin`
  dropped (about 77% missing).
- Six visualisations produced: age histogram, passenger class bar chart, age-by-class boxplot,
  age vs fare scatter plot, correlation heatmap, and a pairplot of numerical variables.
- Strongest correlations: Pclass and Fare showed the strongest negative correlation (-0.55) among
  all numeric variables; SibSp and Parch showed the strongest positive correlation (0.42).
- A Logistic Regression model was trained to predict survival, achieving roughly 80% accuracy on
  the test set.

Full methodology, results and discussion are available in `report/Project_Report.docx` (or the
PDF version).
