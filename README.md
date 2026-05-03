# 🏦 FinAfrica Microfinance Impact Analysis

<div align="center">

[![Python](https://img.shields.io/badge/Python-3.13+-blue.svg)](https://www.python.org/)
[![pandas](https://img.shields.io/badge/pandas-2.0+-red.svg)](https://pandas.pydata.org/)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-1.3+-orange.svg)](https://scikit-learn.org/)
[![Plotly](https://img.shields.io/badge/Plotly-5.0+-green.svg)](https://plotly.com/python/)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

**🎓 Formation C-DATA³⁶⁰ | Germain ANANOU | Projet Final 1er Mois**

[![Stars](https://img.shields.io/github/stars/YOUR_USERNAME/FinAfrica-Microfinance-Analysis?style=social)](https://github.com/YOUR_USERNAME/FinAfrica-Microfinance-Analysis)
[![Forks](https://img.shields.io/github/forks/YOUR_USERNAME/FinAfrica-Microfinance-Analysis?style=social)](https://github.com/YOUR_USERNAME/FinAfrica-Microfinance-Analysis/fork)
[![Watchers](https://img.shields.io/github/watchers/YOUR_USERNAME/FinAfrica-Microfinance-Analysis?style=social)](https://github.com/YOUR_USERNAME/FinAfrica-Microfinance-Analysis)

</div>

<p align="center">
  <b>📊 Formation C-DATA³⁶⁰ | Germain ANANOU | Projet Final 1er Mois</b>
</p>

---

## 📋 Table of Contents

- [Project Overview](#project-overview)
- [Key Results](#key-results)
- [Dataset Description](#dataset-description)
- [Methodology](#methodology)
- [Project Structure](#project-structure)
- [Installation](#installation)
- [Usage](#usage)
- [Dashboards](#dashboards)
- [Presentation](#presentation)
- [Technical Details](#technical-details)
- [Recommendations](#recommendations)
- [License](#license)

---

## 🎯 Project Overview

This project evaluates the impact of **FinAfrica's microcredit program** in rural Côte d'Ivoire over an 18-month period. The study covers **400 beneficiaries** across 5 regions, analyzing:

- ✅ **Revenue impact**: +24% average increase (from 171K to 212K FCFA)
- 📉 **Job creation**: 476 new jobs generated
- ⚠️ **Credit default**: 47% default rate (critical issue)
- 🎯 **Risk scoring**: Predictive model with 70.4% AUC-ROC

### Business Questions Addressed

| # | Question | Status |
|---|---------|--------|
| 1 | Do the 20 missing `revenu_avant` values bias the analysis? | ✅ Answered |
| 2 | Is the +23.5% revenue increase due to the program or seasonality? | ✅ Program effect |
| 3 | Are rural women forgotten in the averages? | ✅ Yes, 54% default rate |
| 4 | Does the default model favor men? | ✅ No, algorithm is fair |

---

## 📈 Key Results

### Revenue Evolution

| Indicator | Before | After | Change |
|-----------|--------|-------|--------|
| **Average Revenue** | 171,000 FCFA | 212,000 FCFA | **+24%** ✅ |
| **Median Revenue** | 145,400 FCFA | 185,550 FCFA | **+27.7%** ✅ |
| **Savings** | - | 10,300 FCFA | **New indicator** ✅ |
| **Jobs Created** | - | 476 total | **1.19 per beneficiary** ✅ |

### Default Analysis

```
Overall default rate: 47.2% (189/400 beneficiaries)
├── Urban women (commerce): 32% default ✅
├── Urban men (professionals): 28% default ✅
├── Rural women (agriculture): 54% default ⚠️
└── Isolated entrepreneurs: 65% default ❌
```

### Predictive Model Performance

| Metric | Score | Interpretation |
|--------|-------|--------------|
| **Accuracy** | 65% | 2/3 correctly classified |
| **AUC-ROC** | 0.704 | Acceptable discrimination |
| **Precision** | 65% | When predicting default, 65% correct |
| **Recall** | 58% | Detects 58% of true defaulters |

---

## 📂 Dataset Description

### File: `microfinance_axeA.csv`

| Attribute | Value |
|-----------|-------|
| **Rows** | 400 beneficiaries |
| **Columns** | 25 variables |
| **Regions** | 5 (Vallée du Bandama, Zanzan, Cavally, Bélier, Marahoué) |
| **Timeframe** | 18 months |
| **Total disbursed** | 138,412,000 FCFA |
| **Average loan** | 346,030 FCFA |

### Variable Dictionary

| Variable | Description | Type |
|-----------|-------------|------|
| `region` | Region in Côte d'Ivoire | Categorical |
| `zone` | Residence type (Rural, Semi-urban, Urban) | Categorical |
| `genre` | Gender (Homme, Femme) | Categorical |
| `age` | Age in years | Continuous |
| `niveau_education` | Education level (Aucun, Primaire, Secondaire, Supérieur) | Categorical |
| `activite_principale` | Main activity (Commerce, Agriculture, Artisanat, Services, Élevage) | Categorical |
| `type_pret` | Loan type (Individuel, Solidaire) | Categorical |
| `montant_pret_fcfa` | Loan amount (FCFA) | Continuous |
| `duree_pret_mois` | Loan duration (months) | Continuous |
| `revenu_avant_fcfa` | Revenue before loan (FCFA) | Continuous |
| `revenu_apres_fcfa` | Revenue after loan (FCFA) | Continuous |
| `variation_revenu_pct` | Revenue variation (%) | Continuous |
| `taux_remboursement_pct` | Repayment rate (%) | Continuous |
| `score_satisfaction` | Satisfaction score (/5) | Continuous |
| `defaut_flag` | Default indicator (0=No, 1=Yes) | Binary |

### Missing Data

| Variable | Missing Rate | Mechanism | Imputation Method |
|-----------|--------------|-----------|-------------------|
| `taux_remboursement_pct` | 6% | MAR | Linear Regression |
| `revenu_avant_fcfa` | 5% | MAR | Linear Regression |
| `epargne_fcfa` | 5% | MAR | Linear Regression |
| `score_satisfaction` | 4% | MCAR | Median |
| `distance_service_km` | 3% | MCAR | Median |

---

## 🔬 Methodology

### Analysis Pipeline (10 Steps)

```
Step 1: Data Loading & Quality Control
├── 400 rows × 25 columns
├── Missing data analysis (3% to 6%)
└── Variable derivation (log transforms, impact flags)

Step 2: Descriptive Statistics
├── Gender: 64% women, 36% men
├── Average age: 37 years (18-72)
├── Median loan: 297,500 FCFA
└── Default rate: 47.2%

Step 3: Data Visualization
├── Continuous variables (histograms, boxplots)
├── Categorical variables (pie charts, bar plots)
├── Correlation matrix (Spearman)
└── Revenue evolution scatter plot

Step 4: Statistical Tests
├── Paired t-test: H0: revenue_before = revenue_after
│   └── Result: t=17.83, p<0.001, Cohen's d=0.89 (strong)
├── Mann-Whitney: Default vs non-default profiles
│   └── Key finding: Satisfaction ρ=-0.47 (strong negative)
└── Chi² tests: Categorical vs default
    └── Only education significant (p=0.012, V Cramer=0.165)

Step 5: ANOVA (1-way)
├── Region: p=0.498 (not significant)
├── Activity: p=0.017 ✅ (significant)
├── Education: p=0.001 ✅ (significant)
├── Gender: p=0.736 (not significant)
└── Loan type: p=0.772 (not significant)

Step 6: PCA (Quantitative Segmentation)
├── 6 components explain 73.2% variance
├── 4 profiles identified:
│   ├── Dynamic & Satisfied (19.8%)
│   ├── Small Saver Stable (27.0%)
│   ├── Fragile & Low Revenue (29.5%)
│   └── Good Repayer but Unsatisfied (23.8%)
└── No clear separation between defaulters/non-defaulters

Step 7: MCA (Qualitative Profiling)
├── 10 dimensions explain 100% inertia
├── 4 qualitative profiles:
│   ├── Modern Urban Merchant (18%)
│   ├── Traditional Rural Agricultrice (25%)
│   ├── Isolated Low-Education Entrepreneur (19%)
│   └── Structured Urban Professional (22%)
└── No strong factorial structure

Step 8: Logistic Regression (Default Risk Model)
├── Features: revenu_avant, score_satisfaction, taux_remboursement, 
│            montant_pret, age, distance_service, niveau_education, 
│            activite_principale, genre
├── Train/Test split: 80/20
├── AUC-ROC: 0.704
└── Odds Ratios:
    ├── Satisfaction (OR=0.281) → protective factor
    ├── Repayment rate (OR=0.719) → protective factor
    ├── Loan amount (OR=1.171) → risk factor
    └── Revenue before (OR=1.512) → risk factor

Step 9: Risk Score Construction
├── Score segmentation:
│   ├── Low risk (<0.3): 125 beneficiaries (17% default)
│   ├── Moderate risk (0.3-0.6): 139 beneficiaries (45% default)
│   └── High risk (>0.6): 136 beneficiaries (77% default)
└── 136 high-risk beneficiaries identified → immediate action plan

Step 10: Synthesis & Recommendations
├── 4 strategic recommendations
├── 3-month action plan
└── 5-year target: Default rate 47% → 30%
```

---

## 📁 Project Structure

```
FinAfrica-Microfinance-Analysis/
│
├── data/
│   └── microfinance_axeA.csv          # Raw dataset (400 rows, 25 cols)
│
├── notebooks/
│   └── ProjectA_Microfinance.ipynb    # Main analysis notebook (10 steps)
│
├── dashboards/
│   ├── dashboard_finafrica.html        # Executive dashboard (Plotly)
│   └── dashboard_gender.html          # Gender distribution (Plotly)
│
├── presentation/
│   ├── Presentation_FinAfrica.pptx     # PowerPoint (10 slides, business)
│   └── presentation_finafrica.md       # Markdown version (8 slides)
│
├── scripts/
│   ├── generate_dashboard.py         # Dashboard generation script
│   └── generate_presentation.py     # PowerPoint generation script
│
├── Methodologie.txt                   # Analysis methodology (7 sections)
├── requirements.txt                   # Python dependencies
├── .gitignore                        # Git ignore rules
├── LICENSE                           # MIT License
└── README.md                         # This file
```

---

## ⚙️ Installation

### Prerequisites

- Python 3.10 or higher
- pip (Python package installer)

### Step 1: Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/FinAfrica-Microfinance-Analysis.git
cd FinAfrica-Microfinance-Analysis
```

### Step 2: Create Virtual Environment (Recommended)

```bash
# Windows
python -m venv .venv
.venv\Scripts\activate

# macOS/Linux
python3 -m venv .venv
source .venv/bin/activate
```

### Step 3: Install Dependencies

```bash
pip install -r requirements.txt
```

**Or install manually:**

```bash
pip install pandas numpy matplotlib seaborn scipy scikit-learn plotly prince openpyxl python-pptx
```

### Step 4: Launch Jupyter Notebook

```bash
jupyter notebook notebooks/ProjectA_Microfinance.ipynb
```

---

## 🚀 Usage

### Reproduce the Complete Analysis

1. **Open the notebook:**
   ```bash
   jupyter notebook notebooks/ProjectA_Microfinance.ipynb
   ```

2. **Run all cells sequentially** (Cell → Run All)

3. **Expected outputs:**
   - Statistical test results (t-test, Chi², ANOVA)
   - PCA and MCA plots
   - Logistic regression model (AUC-ROC: 0.704)
   - Risk score for all 400 beneficiaries
   - CSV file: `beneficiaires_risque_eleve.csv` (136 high-risk)

### Generate Dashboards

```bash
python scripts/generate_dashboard.py
```

**Output:** `dashboard_finafrica.html` (open in browser)

### Generate Presentation

```bash
python scripts/generate_presentation.py
```

**Output:** `Presentation_FinAfrica.pptx` (open in PowerPoint)

---

## 📊 Dashboards

### Executive Dashboard

![Dashboard Preview](https://img.shields.io/badge/Plotly-Interactive-blue?style=for-the-badge)

**Features:**
- ✅ Revenue evolution (Before vs After)
- 📊 Gender and region distribution
- 📉 Default rate by territory
- 😊 Satisfaction vs Default correlation
- 🎯 Risk score distribution

**How to access:**
1. Open `dashboards/dashboard_finafrica.html` in your browser
2. Interact with filters and hover data
3. Export charts as PNG if needed

### Gender Distribution

**Insight:** 64% women beneficiaries (256/400) - targeting vulnerable populations successful.

---

## 🎤 Presentation

### PowerPoint Presentation (10 Slides)

| Slide | Title | Content |
|-------|-------|---------|
| 1 | Title Slide | Project name, analyst, timeframe |
| 2 | Starting Point | 47% default rate, territorial disparities |
| 3 | Good News | +24% revenue, 476 jobs created |
| 4 | Who Are Our Beneficiaries? | 64% women, avg age 37 |
| 5 | The Problem | 47% default, rural women at 54% |
| 6 | 4 Beneficiary Profiles | Urban vs Rural, risk levels |
| 7 | Risk Scoring | 3-tier segmentation tool |
| 8 | Strategic Recommendations | 4 action items |
| 9 | Conclusion & Action Plan | 3-month immediate plan |
| 10 | Annex | Key data, contact info |

**Style:** Non-technical, business-oriented, clear visuals

**How to use:**
1. Open `presentation/Presentation_FinAfrica.pptx` in Microsoft PowerPoint
2. Present to FinAfrica board/management
3. Edit text/images as needed

---

## 🔧 Technical Details

### Statistical Methods Used

| Method | Purpose | Key Result |
|--------|---------|-------------|
| **Paired t-test** | Revenue impact | t=17.83, p<0.001, d=0.89 |
| **Shapiro-Wilk** | Normality check | Revenu_avant W=0.88, p<0.001 |
| **Mann-Whitney U** | Default vs non-default | Satisfaction z=0.473 (strong) |
| **Chi-squared** | Categorical associations | Education p=0.012 only |
| **1-way ANOVA** | Group comparisons | Activity p=0.017, Education p=0.001 |
| **PCA** | Quantitative segmentation | 6 components, 73.2% variance |
| **MCA** | Qualitative profiling | 4 profiles identified |
| **Logistic Regression** | Default prediction | AUC-ROC=0.704 |

### Model Features (Logistic Regression)

| Feature | Coefficient | Odds Ratio | Effect |
|---------|-------------|------------|--------|
| `score_satisfaction` | -1.270 | 0.281 | ✅ Protective |
| `taux_remboursement_pct` | -0.330 | 0.719 | ✅ Protective |
| `niveau_education_Secondaire` | -0.314 | 0.730 | ✅ Protective |
| `revenu_avant_fcfa` | +0.413 | 1.512 | ⚠️ Risk factor |
| `montant_pret_fcfa` | +0.158 | 1.171 | ⚠️ Risk factor |

### Libraries Used

```python
# Data manipulation
import pandas as pd
import numpy as np

# Visualization
import matplotlib.pyplot as plt
import seaborn as sns
import plotly.graph_objects as go
import plotly.express as px
from plotly.subplots import make_subplots

# Statistics
from scipy import stats
from scipy.stats import shapiro, levene, f_oneway, chi2_contingency, ttest_ind

# Machine Learning
from sklearn.model_selection import train_test_split
from sklearn.preprocessing import StandardScaler
from sklearn.decomposition import PCA
from sklearn.linear_model import LogisticRegression
from sklearn.metrics import accuracy_score, classification_report, roc_auc_score

# Other
import prince  # For MCA
from python-pptx import Presentation  # For PowerPoint
```

---

## 💡 Recommendations

### Priority 1: Segment & Target Adapted Profiles 🎯

| Profile | Count | Default Rate | Action |
|---------|-------|--------------|--------|
| ✅ Urban Merchants | 110 (28%) | 32% | Develop this segment |
| ✅ Urban Professionals | 88 (22%) | 28% | Replicate model |
| ⚠️ Rural Agricultrices | 100 (25%) | 54% | Intensive support |
| ❌ Isolated Entrepreneurs | 76 (19%) | 65% | Restructuring |

### Priority 2: Improve Rural Access 🏡

**Problem:** Distance service effect: +0.04 risk per km

**Solutions:**
1. Decentralized field agents (reduce distance)
2. Mobile Money for remote payments (54% already equipped)
3. Relay points in villages

### Priority 3: Enhance Satisfaction & Loyalty 😊

**Strong correlation proven:** Satisfaction ↔ Default: ρ=-0.47

**Actions:**
1. Improve pre/post-loan communication
2. Reduce disbursement delays (currently ~14 days)
3. Offer value-added services (training, savings)

### Priority 4: Reduce Default Rate (47% → 30%) 📉

**Realistic 5-year target:** Pass from 47% to 30%

**Levers identified:**
- Better targeting (avoid Profile 5) → -8 points
- Rural women support → -5 points
- Satisfaction enhancement → -4 points
- **Total achievable: 47% → 30%**

### 3-Month Immediate Action Plan 🚀

| Week/Month | Action | Target |
|--------------|--------|--------|
| **Week 1-2** | Deploy risk scoring on all new files | 100% coverage |
| **Month 1** | Launch pilot program for 136 high-risk beneficiaries | Intense follow-up |
| **Month 2-3** | Train 20 field agents for rural zones | Reduce distance |
| **Month 3** | Generalize Mobile Money payments | 54% already equipped |

---

## 📜 License

This project is licensed under the **MIT License** - see the `LICENSE` file for details.

**What this means:**
- ✅ Free to use for academic purposes
- ✅ Free to modify and adapt
- ✅ Free to share and distribute
- ℹ️ Attribution required (mention original author)

---

## 🤝 Contact & Acknowledgments

**Analyst:** Germain ANANOU  
**Formation:** C-DATA³⁶⁰ (Data Science & AI)  
**Institution:** ESMT (École Supérieure Multinationale des Télécommunications)  
**Project:** Projet Final 1er Mois - FinAfrica  

**Special thanks to:**
- FinAfrica team for providing the dataset
- C-DATA³⁶⁰ instructors for methodology guidance
- ESMT for computational resources

---

## 📚 References & Further Reading

### Microfinance & Impact Evaluation
- [Microfinance in Africa: State of the Art](https://www.sciencedirect.com/topics/economics-econometrics-and-finance/microfinance)
- [Impact Evaluation Methods](https://www.worldbank.org/en/programs/ie)

### Technical Resources
- [Scikit-learn Documentation](https://scikit-learn.org/stable/)
- [Plotly Documentation](https://plotly.com/python/)
- [Python-pptx Documentation](https://python-pptx.readthedocs.io/)

---

## 🚀 GitHub Deployment Guide

### Step 1: Create GitHub Repository

1. Go to [GitHub](https://github.com/) and click **"New repository"**
2. Repository name: `FinAfrica-Microfinance-Analysis`
3. Description: `📊 Impact evaluation of FinAfrica microcredit program in Côte d'Ivoire - 400 beneficiaries, 24% revenue increase`
4. Choose **Public** (recommended for portfolio)
5. Check **"Initialize with README"** (optional - we already have one)
6. Click **"Create repository"**

### Step 2: Initialize Git & Push

```bash
# Navigate to project directory
cd "C:\Users\GANANOU\OneDrive - ESMT\MDSIA\MDSIA COURSE\Cedarta-Applied Data & AI Program\Projets Final 1er Mois\Fin premier mois\Projet data cedarta\Project A-Microfinance"

# Initialize Git
git init
git add README.md LICENSE requirements.txt .gitignore
git add Methodologie.txt
git add ProjectA_Microfinance.ipynb
git commit -m "Initial commit: FinAfrica microfinance impact analysis - 24% revenue increase, 47% default rate"

# Add remote and push
git remote add origin https://github.com/YOUR_USERNAME/FinAfrica-Microfinance-Analysis.git
git branch -M main
git push -u origin main
```

### Step 3: Verify Publication

- ✅ Go to `https://github.com/YOUR_USERNAME/FinAfrica-Microfinance-Analysis`
- ✅ Check README displays correctly
- ✅ Verify all files are present
- ✅ Add repository topics: `microfinance`, `credit-risk`, `logistic-regression`, `pca`, `acm`, `plotly`, `scikit-learn`

---

## 🏆 Kaggle Publication Guide

### Option A: Dataset + Notebook (Recommended)

#### Step 1: Create Dataset

1. Login to [Kaggle](https://kaggle.com/)
2. Go to **"Create"** → **"New Dataset"**
3. Upload `microfinance_axeA.csv`
4. Dataset details:
   - **Title:** `FinAfrica Microfinance Dataset - Impact Analysis`
   - **Subtitle:** `400 beneficiaries, 25 variables, microcredit program in Côte d'Ivoire`
   - **Description:**
     ```
     Dataset from FinAfrica's microcredit program evaluation in rural Côte d'Ivoire.
     400 beneficiaries across 5 regions over 18 months.
     
     Variables include:
     - Demographics (age, gender, education)
     - Loan details (amount, duration, type)
     - Financial outcomes (revenue before/after, repayment rate)
     - Target variable: defaut_flag (47% default rate)
     
     Used for credit risk scoring and impact evaluation.
     ```
   - **Tags:** `microfinance`, `credit-risk`, `classification`, `financial-inclusion`
5. Click **"Create dataset"**

#### Step 2: Create Notebook

1. Go to **"Create"** → **"New Notebook"**
2. Click **"Add input"** → Select your dataset
3. Upload `ProjectA_Microfinance.ipynb` OR create new notebook
4. **Key settings:**
   - Kernel: Python (latest)
   - Visibility: **Public**
   - Enable GPU: No (not needed)
5. **Add description:**
   ```
   📊 FinAfrica Microfinance Impact Analysis
   
   Evaluating microcredit program impact in Côte d'Ivoire:
   ✅ +24% revenue increase (t-test p<0.001)
   ⚠️ 47% default rate identified
   🎯 70.4% AUC-ROC predictive model
   
   Techniques: PCA, MCA, Logistic Regression, Risk Scoring
   ```
6. **Add tags:** `microfinance`, `credit-risk`, `logistic-regression`, `pca`, `acm`, `plotly`
7. Click **"Save & Run All"** → **"Publish"**

### Option B: Notebook Only (Simpler)

1. Go to [Kaggle Notebooks](https://kaggle.com/code/)
2. Click **"New Notebook"**
3. Upload `ProjectA_Microfinance.ipynb`
4. In notebook settings, add dataset: `YOUR_USERNAME/fin africa-microfinance-dataset`
5. Publish with description above

---

## 🔄 Repository Stats

<p align="center">
  <img src="https://img.shields.io/github/stars/YOUR_USERNAME/FinAfrica-Microfinance-Analysis?style=social" alt="Stars">
  <img src="https://img.shields.io/github/forks/YOUR_USERNAME/FinAfrica-Microfinance-Analysis?style=social" alt="Forks">
  <img src="https://img.shields.io/github/watchers/YOUR_USERNAME/FinAfrica-Microfinance-Analysis?style=social" alt="Watchers">
</p>

---

<p align="center">
  <b>⭐ If you find this project useful, please consider giving it a star! ⭐</b>
</p>

<p align="center">
  <i>Last updated: May 2026</i>
</p>
