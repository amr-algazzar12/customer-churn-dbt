# 📊 Customer Churn Analysis - DBT & DuckDB

Modern data pipeline for customer churn prediction using **DBT**, **DuckDB**, and **Machine Learning**.

---

## 🎯 What Makes This Different?

| Traditional | This Project |
|------------|--------------|
| Pandas scripts | SQL transformations (DBT) |
| No versioning | Git-tracked models |
| Hard to test | Built-in data tests |
| Manual pipeline | Automated ELT |

---

## 🏗️ Architecture

```
Excel → DuckDB (Seeds) → DBT (ELT) → ML Models → Streamlit Dashboard
```

### Pipeline Layers:
1. **Staging**: Clean raw data
2. **Intermediate**: Feature engineering
3. **Marts**: ML-ready dataset

---

## 🚀 Quick Start

### 1. Setup
```bash
# Install dependencies
pip install -r requirements.txt

# Convert Excel to CSV
python src/convert_excel_to_csv.py
```

### 2. Run DBT Pipeline
```bash
cd dbt_project

# Load data into DuckDB
dbt seed

# Run transformations
dbt run

# Test data quality
dbt test
```

### 3. Train Models
```bash
cd ..
python src/train_model.py
```

### 4. Launch Dashboard
```bash
streamlit run app/streamlit_app.py --server.port 8501 --server.address 0.0.0.0
```

---

## 📁 Project Structure

```
customer-churn-dbt/
├── dbt_project/
│   ├── models/
│   │   ├── staging/          # Clean raw data
│   │   ├── intermediate/     # Feature engineering
│   │   └── marts/           # Final ML dataset
│   └── seeds/               # Raw CSV data
│
├── data/
│   └── churn.duckdb         # DuckDB database
│
├── models/                  # Trained ML models
│   ├── xgboost_model.pkl
│   ├── scaler.pkl
│   └── encoded_columns.pkl
│
├── src/
│   ├── convert_excel_to_csv.py
│   └── train_model.py
│
└── app/
    └── streamlit_app.py     # Dashboard
```

---

## 🔄 DBT Pipeline

### Staging (`stg_customers.sql`)
```sql
-- Clean and rename columns
SELECT 
    "customerID" as customer_id,
    "Gender" as gender,
    ...
FROM {{ ref('Telco_customer_churn') }}
```

### Intermediate (`int_customer_features.sql`)
```sql
-- Encode categorical features
SELECT
    customer_id,
    CASE WHEN gender = 'Male' THEN 1 ELSE 0 END as gender_encoded,
    ...
FROM {{ ref('stg_customers') }}
```

### Marts (`fct_customer_churn.sql`)
```sql
-- Final ML-ready dataset
SELECT * FROM {{ ref('int_customer_features') }}
```

---

## 🤖 Machine Learning

### Models Trained:
- **Logistic Regression** (Baseline)
- **Random Forest** (Ensemble)
- **XGBoost** (Best: F1=0.62, ROC-AUC=0.83)

### Features:
- Demographics (gender, age, dependents)
- Services (internet, phone, support)
- Contract (type, tenure, payment)
- Financial (charges, CLTV)

### Handling Imbalance:
- **SMOTE** oversampling
- **StandardScaler** for features

---

## 📊 Dashboard Features

- **Real-time Prediction**: Enter customer data → Get churn risk
- **Risk Scoring**: Low/Medium/High classification
- **Retention Recommendations**: Data-driven actions

---

## 🧪 Data Quality Tests

```bash
dbt test
```

Tests include:
- Unique customer IDs
- No null values
- Valid churn labels (0/1)
- Feature ranges

---

## 🔧 Common Commands

```bash
# DBT
dbt run              # Run all transformations
dbt test             # Run data tests
dbt clean            # Clean build artifacts

# Training
python src/train_model.py

# Dashboard
streamlit run app/streamlit_app.py
```

---

## 📈 Model Performance

| Model | F1-Score | ROC-AUC | Best For |
|-------|----------|---------|----------|
| Logistic Regression | 0.44 | 0.70 | Baseline |
| Random Forest | 0.62 | 0.83 | Balance |
| **XGBoost** | **0.60** | **0.84** | **Production** |

---

## 💡 Key Learnings

### Why DBT?
- **Version Control**: SQL in Git
- **Testing**: Automated data quality
- **Documentation**: Auto-generated
- **Modularity**: Small, focused models

### Why DuckDB?
- **Fast**: Analytical queries in memory
- **Simple**: No server needed
- **Pandas Integration**: Easy ML workflow

---

## 🎓 DBT Concepts

**Materializations:**
- `view`: Query-time (fast to build)
- `table`: Pre-computed (fast to query)

**Refs:**
```sql
{{ ref('model_name') }}  -- Auto dependency tracking
```

**Tests:**
```yaml
tests:
  - unique
  - not_null
```

---

## 🐛 Troubleshooting

### DuckDB Install Issues
```bash
pip install --upgrade pip
pip install duckdb
```

### Missing Features Error
```bash
# Retrain model
python src/train_model.py
```

### DBT Schema Errors
```bash
# Rebuild pipeline
dbt clean
dbt seed
dbt run
```

---

## 📚 Resources

- [DBT Docs](https://docs.getdbt.com/)
- [DuckDB](https://duckdb.org/)
- [Streamlit](https://streamlit.io/)

---

## 🎯 Next Steps

1. **Add More Tests**: Expand data quality checks
2. **Feature Store**: Save features for reuse
3. **Model Monitoring**: Track prediction drift
4. **CI/CD**: Automate DBT runs

---

## 📝 License

MIT License

---

**Built with ❤️ using DBT, DuckDB, and Python**