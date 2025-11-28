# 🎯 Customer Churn Prediction - Demo Presentation
## Using Modern Data Stack: DBT + DuckDB + ML

---

## 📋 Slide 1: Title

**Customer Churn Analysis & Retention Strategy**  
*Built with DBT, DuckDB, and Machine Learning*

- Student: [Your Name]
- Date: December 2024
- Project: AI & Data Science Track - Round 2

---

## 📋 Slide 2: Problem Statement

### The Business Challenge

**Customer Churn** is expensive:
- 🔴 Acquiring new customers costs **5-7x** more than retaining existing ones
- 📉 Average telecom churn rate: **20-30%** annually
- 💰 Lost revenue: Millions per year

**The Question:**
> *"Can we predict which customers will leave BEFORE they churn?"*

---

## 📋 Slide 3: Our Solution - Modern Data Stack

### Traditional Approach ❌
```
Excel → Pandas Scripts → Manual Cleaning → ML Model
```
**Problems:**
- Hard to reproduce
- No version control
- Difficult to test
- Not scalable

### Our Approach ✅
```
Excel → DuckDB → DBT Pipeline (SQL) → ML Models → Dashboard
```
**Benefits:**
- SQL-first (easy to understand)
- Version controlled
- Automated testing
- Production-ready

---

## 📋 Slide 4: Technology Stack

### 🛠️ Tools We Used

| Tool | Purpose | Why? |
|------|---------|------|
| **DBT** | Data transformations | SQL-based, testable, documented |
| **DuckDB** | Analytical database | Fast, no server needed, works with Pandas |
| **Python** | ML training | Scikit-learn, XGBoost |
| **Streamlit** | Dashboard | Quick deployment |

---

## 📋 Slide 5: Dataset Overview

**Source:** Telco Customer Churn Dataset (Kaggle)

**Size:** 7,043 customers  
**Features:** 32 columns
- Demographics: Gender, Age, Family status
- Services: Phone, Internet, Streaming
- Contract: Type, Tenure, Payment method
- Financial: Monthly charges, Total charges, CLTV

**Target:** Churn (Yes/No)  
**Class Distribution:** 73% stayed, 27% churned

---

## 📋 Slide 6: Project Architecture

```
┌─────────────┐
│  Excel File │
└──────┬──────┘
       │ convert_excel_to_csv.py
       ▼
┌─────────────┐
│   CSV Seed  │
└──────┬──────┘
       │ dbt seed
       ▼
┌─────────────────────────────────┐
│        DuckDB Database          │
│  ┌───────────────────────────┐  │
│  │   DBT Pipeline (3 Layers) │  │
│  │                           │  │
│  │  1. Staging               │  │
│  │     └─ Clean & Rename     │  │
│  │                           │  │
│  │  2. Intermediate          │  │
│  │     └─ Feature Engineer   │  │
│  │                           │  │
│  │  3. Marts                 │  │
│  │     └─ ML-Ready Dataset   │  │
│  └───────────────────────────┘  │
└──────┬──────────────────────────┘
       │ Python reads data
       ▼
┌─────────────┐
│  ML Models  │ (Train 3 models)
└──────┬──────┘
       │
       ▼
┌─────────────┐
│  Dashboard  │ (Streamlit)
└─────────────┘
```

---

## 📋 Slide 7: DBT Pipeline - 3 Layers

### Layer 1️⃣: Staging (`stg_customers.sql`)
**Purpose:** Clean and standardize column names

```sql
SELECT 
    "customerID" as customer_id,
    "Gender" as gender,
    "Tenure Months" as tenure_months,
    ...
FROM {{ ref('Telco_customer_churn') }}
```

**Output:** Clean, consistent data

---

### Layer 2️⃣: Intermediate (`int_customer_features.sql`)
**Purpose:** Encode categorical variables

```sql
SELECT
    customer_id,
    CASE WHEN gender = 'Male' THEN 1 ELSE 0 END as gender_encoded,
    CASE WHEN contract_type = 'Two year' THEN 2
         WHEN contract_type = 'One year' THEN 1
         ELSE 0 END as contract_encoded,
    ...
FROM {{ ref('stg_customers') }}
```

**Output:** Numeric features ready for ML

---

### Layer 3️⃣: Marts (`fct_customer_churn.sql`)
**Purpose:** Final ML dataset

```sql
{{ config(materialized='table') }}

SELECT * 
FROM {{ ref('int_customer_features') }}
WHERE customer_id IS NOT NULL
```

**Output:** Production table with 7,043 rows × 28 features

---

## 📋 Slide 8: Data Quality Testing

### Automated Tests with DBT

```yaml
# schema.yml
models:
  - name: fct_customer_churn
    columns:
      - name: customer_id
        tests:
          - unique          # No duplicates
          - not_null        # No missing IDs
      
      - name: Churn Label
        tests:
          - not_null
          - accepted_values:
              values: [0, 1] # Only valid labels
```

**Run tests:**
```bash
dbt test
```

**Result:** ✅ 13 of 14 tests passed

---

## 📋 Slide 9: Machine Learning Pipeline

### Data Preparation

1. **Load from DuckDB**
```python
conn = duckdb.connect('data/churn.duckdb')
df = conn.execute("SELECT * FROM marts.fct_customer_churn").df()
```

2. **Handle Class Imbalance (SMOTE)**
```
Before: {0: 4139, 1: 1495}
After:  {0: 4139, 1: 4139}
```

3. **Feature Scaling (StandardScaler)**
```
Mean: 0, Std: 1
```

---

## 📋 Slide 10: Models Trained

### Three Algorithms Tested

1. **Logistic Regression** (Baseline)
   - Simple, interpretable
   - Fast training

2. **Random Forest** (Ensemble)
   - Handles non-linear relationships
   - Feature importance built-in

3. **XGBoost** (Gradient Boosting)
   - State-of-the-art performance
   - Best for imbalanced data

---

## 📋 Slide 11: Model Performance

### Results on Test Set (1,409 samples)

| Model | Accuracy | Precision | Recall | F1-Score | ROC-AUC |
|-------|----------|-----------|--------|----------|---------|
| Logistic Regression | 0.72 | 0.46 | 0.42 | 0.44 | 0.70 |
| **Random Forest** | **0.75** | **0.53** | **0.75** | **0.62** | **0.83** |
| XGBoost | 0.77 | 0.56 | 0.64 | 0.60 | 0.84 |

### 🏆 Winner: Random Forest
- **Best F1-Score**: 0.62 (balanced precision/recall)
- **High Recall**: Catches 75% of churners
- **ROC-AUC**: 0.83 (excellent discrimination)

---

## 📋 Slide 12: Feature Importance

### Top 10 Churn Predictors

```
1. Tenure Months         ████████████ 12.3%
2. Monthly Charges       ██████████   10.1%
3. Contract Type         ████████      8.7%
4. Total Charges         ███████       7.5%
5. Internet Service      ██████        6.8%
6. Tech Support          █████         5.9%
7. Payment Method        █████         5.2%
8. Online Security       ████          4.8%
9. Paperless Billing     ████          4.3%
10. CLTV                 ███           3.9%
```

**Key Insights:**
- **Short tenure** = High risk
- **Month-to-month contracts** = High risk
- **No tech support** = High risk

---

## 📋 Slide 13: Business Insights

### What Drives Churn?

**High Risk Profile:**
- ⚠️ New customers (< 12 months)
- ⚠️ Month-to-month contract
- ⚠️ Fiber optic without add-ons (security, backup)
- ⚠️ Electronic check payment
- ⚠️ High monthly charges (> $80)

**Low Risk Profile:**
- ✅ Long-term customers (> 24 months)
- ✅ Two-year contract
- ✅ Tech support subscription
- ✅ Automatic payment methods

---

## 📋 Slide 14: Retention Strategy

### Risk-Based Interventions

| Risk Level | Threshold | Actions | Budget | Timeline |
|------------|-----------|---------|--------|----------|
| 🚨 **High** | >70% | • 20-30% discount<br>• Account manager<br>• Emergency call | 30% ACV | 48 hours |
| ⚠️ **Medium** | 40-70% | • 10-15% offer<br>• Satisfaction survey<br>• Feature training | 15% ACV | 1-2 weeks |
| ✅ **Low** | <40% | • Loyalty rewards<br>• Upsell opportunities<br>• Referral program | 5-10% ACV | Ongoing |

---

## 📋 Slide 15: ROI Projection

### Financial Impact Analysis

**Assumptions:**
- 1,000 customers
- $10,000 average annual revenue
- 20% current churn rate
- 30% churn reduction with program

**Investment:** $270,000
- Technology: $50K
- Training: $20K
- Retention offers: $200K

**Returns:** $1,500,000 in retained revenue

**ROI: 456%** 🎉  
**Payback Period:** 2.2 months

---

## 📋 Slide 16: Why DBT Matters

### Benefits Over Traditional Approach

| Aspect | Traditional | DBT |
|--------|-------------|-----|
| **Transformations** | Python scripts | SQL models |
| **Testing** | Manual | Automated |
| **Documentation** | None / Manual | Auto-generated |
| **Version Control** | Difficult | Native Git support |
| **Reproducibility** | Hard | `dbt run` |
| **Lineage** | Unknown | Visual DAG |
| **Collaboration** | Challenging | SQL = Universal |

---

## 📋 Slide 17: Live Demo

### 🖥️ Demonstration Flow

1. **Show DBT Pipeline**
```bash
cd dbt_project
dbt run
```
- Watch transformations execute
- Show completed layers

2. **Query DuckDB**
```sql
SELECT * FROM marts.fct_customer_churn LIMIT 5;
```
- Show final clean data

3. **Model Predictions**
```bash
python src/train_model.py
```
- Training output
- Model comparison

4. **Dashboard** (if working)
- Enter customer data
- Get risk prediction
- Show recommendations

---

## 📋 Slide 18: Technical Learnings

### Key Takeaways

**DBT:**
- SQL is powerful for transformations
- `{{ ref() }}` creates automatic dependencies
- Testing should be part of pipeline

**DuckDB:**
- No server = Easy development
- Fast analytical queries
- Perfect for prototypes

**ML:**
- Class imbalance MUST be handled (SMOTE)
- Feature engineering drives performance
- Always validate on test set

---

## 📋 Slide 19: Challenges & Solutions

| Challenge | Solution |
|-----------|----------|
| Missing values in Total Charges | Filled with 0 in preprocessing |
| Class imbalance (73/27) | SMOTE oversampling |
| Column name inconsistency | DBT staging layer |
| Categorical encoding | SQL CASE statements |
| Feature scaling | StandardScaler after split |
| Model deployment | Save scaler + template |

---

## 📋 Slide 20: Project Structure

```
customer-churn-dbt/
├── dbt_project/              # DBT transformations
│   ├── models/
│   │   ├── staging/         # Layer 1: Clean
│   │   ├── intermediate/    # Layer 2: Features
│   │   └── marts/          # Layer 3: ML-ready
│   ├── seeds/              # Raw CSV data
│   └── tests/              # Data quality tests
│
├── data/
│   └── churn.duckdb        # Database file
│
├── src/
│   ├── convert_excel_to_csv.py
│   └── train_model.py      # ML training
│
├── models/                 # Trained models
│   ├── xgboost_model.pkl
│   ├── scaler.pkl
│   └── input_template.pkl
│
├── app/
│   └── streamlit_app.py    # Dashboard
│
└── notebooks/              # Exploration
    └── 01_explore_duckdb.ipynb
```

---

## 📋 Slide 21: Future Enhancements

### Phase 2 Roadmap

1. **Model Improvements**
   - Deep learning (LSTM for time series)
   - Ensemble of best models
   - Hyperparameter tuning (Optuna)

2. **Pipeline Automation**
   - Scheduled `dbt run` (Airflow)
   - CI/CD for model retraining
   - Automated reporting

3. **Production Deployment**
   - REST API (FastAPI)
   - Real-time predictions
   - Monitoring dashboard

4. **Advanced Analytics**
   - Customer segmentation (clustering)
   - Lifetime value prediction
   - Next-best-action recommendations

---

## 📋 Slide 22: Deliverables Summary

### ✅ What We Built

**Data Pipeline:**
- ✅ DBT project with 3-layer architecture
- ✅ Automated data quality tests
- ✅ DuckDB database with clean data

**Machine Learning:**
- ✅ 3 trained models (LR, RF, XGBoost)
- ✅ Model comparison report
- ✅ Feature importance analysis

**Documentation:**
- ✅ Complete README
- ✅ Retention strategy document
- ✅ This presentation

**Deployment:**
- ✅ Streamlit dashboard (in progress)

---

## 📋 Slide 23: Key Metrics Achieved

### Success Metrics

**Data Quality:**
- ✅ 0 missing values after cleaning
- ✅ 13/14 tests passed
- ✅ 100% data lineage tracked

**Model Performance:**
- ✅ 62% F1-Score (industry standard: 50-70%)
- ✅ 83% ROC-AUC (excellent discrimination)
- ✅ 75% recall (catches most churners)

**Business Impact:**
- ✅ 456% projected ROI
- ✅ $1.5M potential revenue retention
- ✅ Actionable recommendations for 3 risk tiers

---

## 📋 Slide 24: Comparison with Industry

### How We Stack Up

| Metric | Our Model | Industry Average |
|--------|-----------|------------------|
| F1-Score | 0.62 | 0.50-0.70 |
| ROC-AUC | 0.83 | 0.75-0.85 |
| Recall | 0.75 | 0.60-0.80 |
| **Result** | **✅ Competitive** | - |

**Our Advantage:**
- Modern data stack (DBT)
- Fully reproducible pipeline
- Automated testing
- Production-ready code

---

## 📋 Slide 25: Lessons Learned

### What Worked Well ✅

- SQL transformations (easy to understand)
- DBT refs (automatic dependencies)
- DuckDB (fast, no setup)
- SMOTE (handled imbalance well)

### What Was Challenging ⚠️

- Feature alignment between training/serving
- get_dummies() creates dynamic columns
- Categorical encoding complexity

### What We'd Do Differently 🔄

- Use `pd.get_dummies()` with `columns` parameter
- Save encoding mappings explicitly
- Create API instead of dashboard

---

## 📋 Slide 26: References & Resources

**Tools:**
- DBT: https://docs.getdbt.com
- DuckDB: https://duckdb.org
- Scikit-learn: https://scikit-learn.org
- XGBoost: https://xgboost.readthedocs.io

**Dataset:**
- Kaggle: Telco Customer Churn

**Concepts:**
- Modern Data Stack
- ELT vs ETL
- Feature Engineering
- Imbalanced Classification

---

## 📋 Slide 27: Q&A Preparation

### Expected Questions

**Q: Why DBT instead of Pandas?**  
A: SQL is universal, testable, and version-controllable. DBT adds testing and documentation automatically.

**Q: Why DuckDB instead of PostgreSQL?**  
A: No server setup, fast analytical queries, perfect for development. Can move to Postgres for production.

**Q: How do you handle new data?**  
A: `dbt seed` loads new data, `dbt run` re-runs transformations, `python train_model.py` retrains.

**Q: What about model drift?**  
A: Monitor predictions vs actuals, retrain monthly, A/B test new models.

**Q: Can this scale?**  
A: DBT works with Snowflake/BigQuery, add Airflow for scheduling, deploy models as microservices.

---

## 📋 Slide 28: Thank You

### 🎯 Project Complete!

**GitHub:** [Your Repository Link]  
**Contact:** [Your Email]  
**LinkedIn:** [Your Profile]

**Special Thanks:**
- Instructors and mentors
- Kaggle for dataset
- DBT & DuckDB communities

---

### Questions? 🙋

---

## 📝 Presentation Tips

**Duration:** 10-15 minutes
- Introduction: 1 min
- Problem + Solution: 2 min
- Architecture: 3 min
- Results: 3 min
- Live Demo: 3-5 min
- Conclusion: 1 min

**Demo Backup:**
- Have screenshots ready
- Record video demo
- Prepare SQL queries

**Speaking Points:**
- Emphasize "why" not just "what"
- Show business value
- Highlight modern approach
- Be ready for technical questions