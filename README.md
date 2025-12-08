# 🎬 Movie Success Analysis 

## 📌 Project Overview
This project was completed as the **final project (pair project) for the Data Analytics certificate program at BrainStation**.

The objective of the project was to use a **publicly available dataset** to:
- Formulate a hypothesis
- Refine raw data into an analyzable format
- Perform statistical analysis
- Develop clear visualizations
- Present insights in a **data-driven storytelling format**

The final outcome of this project is a **presentation (PPT)** summarizing the analytical process, findings, and key insights.

---

## 🎯 Project Goal
To uncover key factors that influence movie success by:
- Examining the relationship between **budget and revenue**
- Evaluating **return on investment (ROI)** across budget categories
- Exploring how **release timing** impacts financial performance
- Translating statistical findings into clear, business-oriented insights

---

## 📊 Dataset
- **Full TMDB Movies Dataset 2024 (1M Movies)**
- Source: Kaggle  
- License: ODC Attribution License  

The original dataset contained ~1M movies and 24 columns.  
After data refinement, the analysis focused on **10,403 U.S.-produced, non-adult films released between 1995–2023**.

---

## 🔎 Methodology (High Level)

### Data Refinement
- Selected relevant variables related to financial and commercial performance
- Removed duplicates and cleaned inconsistent values
- Handled missing, zero, or invalid values to ensure data reliability

### Outlier Handling
- Budget, revenue, and runtime values ≤ 0 were treated as anomalies
- Right-skewed distributions were addressed using **log transformation**
- Analytical assumptions were explicitly documented to support interpretability

---

## 📈 Statistical Analysis
- Descriptive statistics to understand overall trends
- Correlation analysis between **budget and revenue**
- ROI comparison across **low-, mid-, and high-budget films**
- Trend analysis by year and by release month

The focus of the analysis was **insight generation**, not prediction.

---

## 💡 Key Insights
- Higher budgets are associated with higher revenue, but the relationship is **non-linear**
- **Low-budget films** deliver the strongest ROI despite lower absolute revenue
- **High-budget films** generate large revenues but carry higher financial risk
- **Mid-budget films** underperformed in terms of profitability
- Release timing influences outcomes; high-release months may increase competition rather than guarantee success
- Runtime shows **no meaningful relationship** with movie ratings

---

## 📎 Deliverable
✅ **Final Presentation**
- Problem statement and hypotheses
- Data cleaning and analytical assumptions
- Outlier treatment and transformations
- Statistical findings supported by visuals
- Business-focused conclusions and recommendations

> This repository currently serves as a portfolio showcase of analytical reasoning,
> statistical thinking, and clear communication.  
>  
> The project is planned to be **converted into a Python-based, fully reproducible analysis**
> in a future iteration (including notebooks for data cleaning, EDA, and statistical analysis).

---

## 🛠️ Tools Used
- Excel (data processing and calculations)
- Tableau (visualization and statistical analysis)
- Statistical reasoning and presentation design

---

## 🎓 Learning Outcomes
This project demonstrates the ability to:
- Work with large, real-world datasets
- Apply statistical reasoning to ambiguous problems
- Make and document defensible assumptions
- Communicate insights clearly to non-technical stakeholders

Completed as part of formal training at **BrainStation**.
