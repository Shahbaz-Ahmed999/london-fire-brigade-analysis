# 🚒 London Fire Brigade Incident Analysis (2024–2026)

![Python](https://img.shields.io/badge/Python-3.10+-blue)
![Pandas](https://img.shields.io/badge/Pandas-2.3.1-green)
![Scikit--learn](https://img.shields.io/badge/Scikit--learn-latest-orange)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen)

## Overview
A end-to-end data mining project analysing **293,646 London Fire Brigade (LFB) incidents** 
(January 2024 – February 2026) following the **CRISP-DM methodology**. Three real-world 
business problems are addressed using predictive and descriptive modelling techniques.

> **Dataset:** [London Fire Brigade Open Data](https://data.london.gov.uk/dataset/london-fire-brigade-incident-records)  
> **Tools:** Python · Pandas · Scikit-learn · Matplotlib · Seaborn  
> **Notebook:** `LFB_Analysis.ipynb`

---

## 📌 Business Problems & Results

| # | Business Problem | Task Type | Best Model | Key Result |
|---|-----------------|-----------|------------|------------|
| BP1 | Predict first pump response time | Regression | Random Forest | MAE = 80.7 sec (1.34 min) |
| BP2 | Cluster incidents by operational profile | Clustering | K-Means (K=4) | 4 distinct operational profiles |
| BP3 | Classify False Alarm vs genuine incident | Classification | Random Forest | AUC = 0.881 · Accuracy = 83.5% |

---

## 🔑 Key Findings

- **46.9%** of all incidents are False Alarms — the Random Forest classifier identifies them with **82% precision and recall**
- **32.4%** of incidents exceed LFB's 6-minute response target — geography (borough/ward) is the dominant driver
- **Cluster 3** (AFA-triggered multi-pump false alarms) costs **£11.6M** in notional cost — the single largest efficiency gap
- Summer peak (July 2025 ≈ 12,700 incidents/month) is **~20% above** the February baseline
- Westminster borough leads with **19,296 incidents** — driven by dense commercial AFA activations

---

## 📊 Visualisations

| Figure | Description |
|--------|-------------|
| ![Fig1](fig01_incident_group_distribution.png) | Incident group distribution & class balance |
| ![Fig2](fig02_response_time_distribution.png) | Response time distribution vs 6-min target |
| ![Fig3](fig03_temporal_patterns.png) | Temporal patterns (hourly, daily, monthly, seasonal) |
| ![Fig4](fig04_borough_analysis.png) | Borough-level incident volume & type mix |
| ![Fig5](fig05_bp3_classification_evaluation.png) | BP3 classification model evaluation |
| ![Fig6](fig06_bp1_regression_evaluation.png) | BP1 regression model evaluation |
| ![Fig7](fig07_kmeans_optimal_k.png) | K-Means optimal K selection (Elbow + Silhouette) |
| ![Fig8](fig08_bp2_clustering.png) | BP2 cluster profiles & visualisation |

---

## 🗂️ Project Structure
london-fire-brigade-analysis/
│
├── LFB_Analysis.ipynb                    # Main analysis notebook (CRISP-DM)
├── README.md                             # Project documentation
├── Metadata.xlsx                         # Dataset column descriptions
│
├── fig01_incident_group_distribution.png
├── fig02_response_time_distribution.png
├── fig03_temporal_patterns.png
├── fig04_borough_analysis.png
├── fig05_bp3_classification_evaluation.png
├── fig06_bp1_regression_evaluation.png
├── fig07_kmeans_optimal_k.png
└── fig08_bp2_clustering.png

> ⚠️ **Dataset not included** in this repository due to file size (66MB).  
> Download directly from [data.london.gov.uk](https://data.london.gov.uk/dataset/london-fire-brigade-incident-records)  
> and place it in the project root as: `LFB Incident data from 2024 onwards.xlsx`

---

## ⚙️ Methodology (CRISP-DM)

Problem Identification  →  3 business problems defined from metadata analysis
Data Understanding      →  EDA on 293,646 records × 39 variables
Data Preparation        →  Outlier capping, feature engineering, 80/20 split
Model Construction      →  2 algorithms × 3 problems = 6 models total
Evaluation              →  AUC, MAE, R², Silhouette across all models

---

## 🤖 Models Used

| Business Problem | Algorithm 1 | Algorithm 2 | Winner |
|-----------------|-------------|-------------|--------|
| BP1 — Response Time | Random Forest Regressor | Gradient Boosting Regressor | Random Forest |
| BP2 — Clustering | K-Means (K=4) | DBSCAN | K-Means |
| BP3 — Classification | Logistic Regression | Random Forest Classifier | Random Forest |

---

## 🛠️ Tech Stack

| Library | Version | Purpose |
|---------|---------|---------|
| Python | 3.10+ | Core language |
| Pandas | 2.3.1 | Data manipulation |
| NumPy | 2.2.0 | Numerical computing |
| Matplotlib | latest | Visualisation |
| Seaborn | latest | Statistical plots |
| Scikit-learn | latest | ML models |
| SciPy | latest | Statistical analysis |

---

## 🚀 How to Run

```bash
# 1. Clone the repository
git clone https://github.com/Shahbaz-Ahmed999/london-fire-brigade-analysis.git

# 2. Install dependencies
pip install pandas numpy matplotlib seaborn scikit-learn scipy openpyxl

# 3. Download dataset from data.london.gov.uk and place in project folder

# 4. Open the notebook
jupyter notebook LFB_Analysis.ipynb
```

---

## 👤 Author

**[Shahbaz Ahmed Khan]**  
Data Science Portfolio Project  

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-blue)](www.linkedin.com/in/shahbaz-ahmed-0s)
[![GitHub](https://img.shields.io/badge/GitHub-Follow-black)](https://github.com/Shahbaz-Ahmed999)
