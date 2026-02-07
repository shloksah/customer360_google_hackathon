# CLAUDE.md - AI Assistant Guide for Customer360 Google Hackathon

## Project Overview

**Customer360 AI Platform with BigQuery** is an end-to-end banking Customer360 platform for a financial services hackathon (BigQuery AI Hackathon on Kaggle). It unifies fraud detection, spend forecasting, K-Means customer clustering with HPARAM auto-tuning, product recommendations, and Vertex AI complaint tagging. The platform processes 1.2M+ transaction samples and generates personalized next-best-action recommendations using BigQuery ML and Vertex AI generative models.

The entire implementation lives in a single Jupyter notebook designed for Google Colab execution. There is no traditional backend, frontend, API, or deployment infrastructure.

## Repository Structure

```
customer360_google_hackathon/
├── Customer360_Google_Hackathon.ipynb   # Main deliverable (44 cells)
├── README.md                            # Project overview and documentation
└── CLAUDE.md                            # This file
```

## Technology Stack

- **Runtime:** Google Colab (Python 3)
- **Data Warehouse:** Google BigQuery
- **ML/AI:** BigQuery ML (`CREATE MODEL`, `ML.PREDICT`, `ML.EVALUATE`, `AI.FORECAST`, `AI.GENERATE`)
- **Generative AI:** Vertex AI Gemini (via BigQuery `connection_id => 'us.my_vertex_connection'`)
- **Python Libraries:** pandas, numpy, matplotlib, seaborn, plotly, scikit-learn
- **Authentication:** Google Colab `auth.authenticate_user()`

## Notebook Structure (44 cells: 17 markdown + 27 code)

The notebook follows a sequential pipeline:

1. **Authentication & Setup** - Google Cloud auth, BigQuery client init
2. **Data Sampling** - Select 123 client IDs from fraud dataset (balanced fraud/non-fraud)
3. **Data Loading** - Sample transactions (~1.2M+), complaints (CFPB), users, and card data into BigQuery tables
4. **Data Enrichment** - Join with external MCC code reference data
5. **Fraud Detection** - `BOOSTED_TREE_CLASSIFIER` trained on transaction features + demographics, evaluated via `ML.EVALUATE`, per-client fraud scores stored in `fraud_predictions`
6. **Complaint Classification** - Use `AI.GENERATE` with Vertex AI Gemini to tag complaints into 9 categories
7. **Spend Forecasting** - Use `AI.FORECAST` for 6-month per-client predictions (95% confidence)
8. **Customer Feature Engineering** - Build behavioral features (age, credit_score, txn_count, avg_spend, fraud_ratio, etc.)
9. **Customer Segmentation** - K-Means clustering with `HPARAM_RANGE(3,10)` auto-tuning via `RANDOM_SEARCH`, validated with `ML.EVALUATE`
10. **Product Recommendations** - Cluster-based collaborative filtering for next-best-product scoring
11. **K-Means Evaluation & Recommendation Visualization** - Cluster quality metrics, distribution charts
12. **Customer360 Assembly** - Join all signals (including ML fraud scores) into unified table with AI-generated personalized next-best-action recommendations
13. **Visualization** - PCA 3D scatter plots, segment distributions, interactive Plotly charts

## BigQuery Tables Created

| Table | Purpose |
|-------|---------|
| `sample_client_ids` | 123 sampled client IDs |
| `transactions_data_sampled` | Transaction history with fraud labels |
| `complaints_sampled` | CFPB consumer complaints |
| `users_data_sampled` | Customer demographics |
| `card_data_sampled` | Card product info |
| `complaints_tagging` | Complaints + AI-generated category tags |
| `customer_features` | Behavioral feature vectors |
| `customer_segments` | K-Means cluster assignments |
| `timeseries_forecast_spend` | Per-client 6-month spend forecasts |
| `timeseries_forecast_avg_spend` | Aggregated average spend forecasts |
| `customer_product_recommendation` | Product recommendations with strength scores |
| `fraud_predictions` | Per-client ML fraud scores from Boosted Tree model |
| `customer360` | Final unified view with next-best-action |

## Development Workflow

### Running the Project

1. Open `Customer360_Google_Hackathon.ipynb` in Google Colab
2. Authenticate with a Google Cloud account that has BigQuery access
3. Run cells sequentially (top to bottom) - order matters due to table dependencies
4. Vertex AI connection (`us.my_vertex_connection`) must be pre-configured in the GCP project

### Making Changes

- Edit cells directly in Google Colab or Jupyter
- All SQL queries reference `my_database` as the BigQuery dataset
- Table creation uses `CREATE OR REPLACE TABLE` for idempotent re-runs
- Commit from Colab using the "Save a copy in GitHub" feature, or commit locally

### No Build/Test/Lint Commands

This is a notebook-only project. There are no:
- Build scripts or package managers
- Test suites or test runners
- Linters or formatters
- CI/CD pipelines
- Docker configurations

Validation is done visually by inspecting DataFrame outputs, query results, and chart visualizations within the notebook.

## Key Conventions

- **SQL Style:** BigQuery Standard SQL, uppercase keywords (`SELECT`, `CREATE`, `FROM`), backtick-quoted table references
- **Table Naming:** snake_case (e.g., `customer_features`, `transactions_data_sampled`)
- **Python Style:** Standard data science patterns - pandas DataFrames, inline visualizations
- **Commit Messages:** Typically auto-generated by Colab ("Created using Colab") or brief descriptions
- **License:** MIT

## Datasets (Public Sources)

- **Transactions Fraud Dataset** (Kaggle) - customer transactions with fraud labels
- **Card Data** - product ownership information
- **Users Data** - demographics (age, gender, income, location)
- **MCC Codes** - merchant category reference
- **CFPB Complaints** - real-world consumer complaint narratives

## Important Notes for AI Assistants

- The notebook is the single source of truth - there are no separate source files
- Cell execution order is critical due to BigQuery table dependencies
- Hardcoded GCP references (`my_database`, `us.my_vertex_connection`) are specific to the author's environment
- The project is demonstration-grade for a hackathon, not production-ready
- When modifying SQL queries, ensure `CREATE OR REPLACE TABLE` pattern is maintained for idempotency
- Python analytics cells depend on BigQuery query results being loaded into DataFrames first
