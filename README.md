# MSCS-634 Final Project — Adult Census Income

**Student:** Kevin Chemutai  
**Course:** MSCS-634 Advanced Big Data and Data Mining  
**Semester:** Spring 2026

---

## Dataset

- **Source:** UCI Machine Learning Repository
- **Records:** 32,537 | **Features:** 14 + 1 target
- **Target:** income — binary (>50K or ≤50K per year)
- **Class split:** 76% earn ≤50K | 24% earn >50K

---

## Project Steps

| Deliverable | Focus                                      | Key Tool                      |
| ----------- | ------------------------------------------ | ----------------------------- |
| 1           | Data cleaning & EDA                        | pandas, seaborn               |
| 2           | Regression modeling                        | LinearRegression, Ridge       |
| 3           | Classification, clustering, pattern mining | DecisionTree, KMeans, Apriori |
| 4           | Final insights & recommendations           | All of the above              |

---

## Major Findings

- **Best model:** Tuned Decision Tree — 86% accuracy, AUC 0.91
- **Regression R²:** 0.18 — hours worked is hard to predict from census data alone
- **Clustering:** 3 workforce groups discovered — young low earners, mid-career earners, capital-loss group
- **Top association rule:** Married + Exec-managerial → >50K income (confidence 0.85, lift 1.9)
- **Key insight:** Education level and capital gain are the strongest predictors of earning above $50K

---

## How to Run

```bash
python3 -m venv venv
source venv/bin/activate
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
jupyter notebook MSCS634_Final_Project.ipynb
```

## Repository Structure
