# Customer Churn Prediction — Telecom Dataset

This project analyzes customer churn in a telecom company using **Logistic Regression** and **Random Forest**, comparing their interpretability and performance.  
It demonstrates the complete machine learning workflow — from EDA and feature selection to interpretability and communication of insights.

- 🔍 **Tech stack**: Python, Pandas, scikit-learn, Matplotlib, Seaborn  
- 🧠 **Focus areas**: Explainable AI, model interpretation, and churn strategy  
- 📊 **Results**: Logistic Regression (AUC = 0.9888), Random Forest (AUC = 0.9852)

---

## Two-Paragraph Summary

**Building on:** [Kaggle notebook](https://www.kaggle.com/code/redpen12/churn-prediction-in-depth-eda-and-interpretations/notebook#Hypothesis-Testing)  
**Dataset:** [Telecommunications Industry Customer Churn Dataset](https://www.kaggle.com/datasets/aadityabansalcodes/telecommunications-industry-customer-churn-dataset/data)

Both models agree on a handful of key drivers but differ slightly in how they rank secondary predictors.  
In **logistic regression**, the top five positive drivers of churn (highest positive coefficients) are **SatisfactionScore**, **Offer E**, **PaperlessBilling**, **TenureMonths**, and **NumDependents**.  
In other words, higher satisfaction scores and longer tenures correlate with a higher likelihood of churn, while add-ons like paperless billing or subscribing to “Offer E” each multiply churn odds by roughly 1.5–1.8×.  
On the protective (negative) side, features such as having any **Dependents (≥ 1)**, **Streaming TV**, and **OnlineBackup** dramatically reduce churn probability (odds-ratios < 0.2).  
Logistic regression also confirms that multi-year contracts (one- and two-year) cut churn by 40–60 %, and that older age strongly protects against attrition.

In the **random forest**, **SatisfactionScore** again tops the list — alone accounting for over 50 % of total Gini gain in tree splits.  
**TenureMonths** and **Age** follow, underscoring how long a customer has been subscribed and their age bracket are pivotal retention drivers.  
Multi-year contracts appear among the top five RF splits, and payment method (especially “Electronic check”) ranks within the top six.  
Secondary RF signals include **Dependents**, **OnlineSecurity**, and **StreamingMovies**, reflecting many of the same loyal segments identified by logistic regression.  
Together, these outputs suggest loyalty campaigns should target mid-tenure and mid-satisfaction segments, push multi-year deals, and bundle streaming/security services to minimize churn.

---

![Model Comparison](fig/fig1.png)  
*Figure 1: Left — Top 10 Logistic Regression coefficients (normalized, red = drivers of churn; green = protectors).  
Right — Top 10 Random Forest feature importances (normalized, orange).*

---

## Model Performance

| Model | Accuracy | ROC-AUC | Key Insights |
|:------|:----------|:--------|:-------------|
| **Random Forest** | 94.75 % | 0.9852 | Excellent precision on non-churners (recall ≈ 0.987) |
| **Logistic Regression** | 93.99 % | 0.9888 | Stronger recall on churners (recall ≈ 0.93) |

### Random Forest
![Random Forest](fig/fig2rf.png)  

- Accuracy ≈ 94.75 %  
- ROC-AUC ≈ 0.9852  
- Class 0 (non-churn): precision 0.94, recall 0.99  
- Class 1 (churn): precision 0.96, recall 0.84  

### Logistic Regression
![Logistic Regression](fig/fig3lr.png)  

- Accuracy ≈ 93.99 %  
- ROC-AUC ≈ 0.9888  
- Class 0 (non-churn): precision 0.97, recall 0.94  
- Class 1 (churn): precision 0.85, recall 0.93  

---

## Conclusion

- The **logistic-regression plot** shows which variables **decrease** churn risk (green, left) and which **increase** risk (red, right), with raw β-values displayed.  
- The **random-forest plot** shows what fraction of total split gain each feature contributes (e.g., **SatisfactionScore** ≈ 50 %), followed by secondary predictors such as **TenureMonths**, **Age**, and contract type.  

Viewed together, these visualizations provide an at-a-glance overview of:  
1. **Which features to prioritize** in a churn-reduction strategy.  
2. **Whether effects are linear (LR)** or **non-linear/interactive (RF)**.

From both models:  
- **SatisfactionScore** is the single most important indicator.  
- **TenureMonths**, **Age**, contract length, and payment method matter consistently.  
- **Dependents ≥ 1** drastically lower churn odds in LR; RF still ranks it #6.  

---

## Hypothesis Testing Results

| Hypothesis | Result | Evidence |
|:------------|:--------|:-----------|
| Phone Service affects churn | ❌ Rejected | Not significant in either model |
| Contract type affects churn | ✅ Strongly supported | LR β < 0 (p < 0.001), RF top 10 importance |
| Seniority reduces churn | ✅ Supported | LR OR ≈ 0.49, RF importance ≈ 0.02 |

---

## Project Summary

This repository contains a compact end-to-end project focused on predicting customer churn in a telecommunications dataset.  
It has been written to serve both as a **technical showcase** and a **professional example** of applied data science.

### Key Highlights

- **Problem:** Predict whether a customer will churn based on demographics, subscription type, and service usage.  
- **Methods:** Exploratory Data Analysis (EDA), feature engineering, Logistic Regression (interpretable) and Random Forest (non-linear).  
- **Results:** Both models achieve strong performance (AUC ≈ 0.98).

### Relevance

- Demonstrates full ML pipeline experience: cleaning, feature selection, modeling, interpretation, and communication.  
- Balances model explainability (LR) with predictive strength (RF).  

---

## Repository Structure

data/ # CSV files with raw and cleaned datasets
scripts/ # Python scripts for training, evaluation, and plotting
fig/ # Generated figures from analysis
README.md # Documentation
requirements.txt


---

## Technologies and Skills Demonstrated

- **Python**: pandas, numpy  
- **Machine Learning**: scikit-learn (logistic regression, random forest)  
- **Visualization**: matplotlib, seaborn  
- **Experiment design**: ROC-AUC, precision/recall, feature interpretation  
- **Communication**: clear visuals and actionable business insights  

---

## Contact

**Author:** Erlend Sun Dragland  
**Program:** MSc in Computer Science, NTNU — specializing in databases, analytics, and smart systems  
[LinkedIn](https://www.linkedin.com/in/erlendsundragland) • [GitHub](https://github.com/Itssunland)


