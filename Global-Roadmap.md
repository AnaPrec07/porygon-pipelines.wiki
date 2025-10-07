# Global Roadmap

This project aims to build internal BI, DE, DS and AI capabilities using a fictitious ecommerce business called `thelook`. This project uses data from `theLook eCommerce` at BigQuery public data. 
Link: https://console.cloud.google.com/marketplace/product/bigquery-public-data/thelook-ecommerce?project=porygon-pipelines.

## Key Objective:

- Build end-to-end internal capabilities to support data-driven decision making by leveraging cutting edge technologies across three pillars:
1. Business Intelligence through automated reporting and visualizations:
    - Centralized dashboards that provide real-time insights.
    - Self-service reporting for business users.
    - KPI tracking and alerts to identify trends and deviations early. 

2. Machine Learning and Predictive Analytics:
    - Support business strategy decision making through analytics.

3. Agentic AI for Decision Support:
    - AI-powered recommendations that suggest actionable business steps, e.g., promotions, inventory adjustments, or targeted campaigns.
    - Intelligent automation that frees teams from repetitive decision-making tasks.
    - Continuous learning loop where AI recommendations improve as new data is ingested.


## Roadmap

### Phase 0: Project Planning & Architecture
- Define KPIs and Business Questions.
- Identify and Document priority 1 Data Source.
- Define Data Model for raw priority 1 ingestions. 
- Define Data Model for priority 1 dataset.
- Define, Document and Create GCP project Infrastructure.
- Define Basic Reporting Visualizations.
- Implement Software Development Lifecycle.
- Design and Implement Automated Pipeline Demo.
- Design Logging and Monitoring Strategy for Pipeline.

### Phase 1: Data Ingestion & ETL
- Design repository file structure.
- Define Data Quality Checks.
- Define Data Versioning Strategy.
- Design, implement and test core repository methods.
- Design and implement raw data extraction pipelines.
- Design and implement transform data pipelines.
- Design and Build Basic Business Monitoring Dashboards.

### Phase 3: Apply First ML Use Case
- Define potential use cases, impact and priority.
- Define ML Lifecycle and required repository file structure.
- Identify relevant data for selected use case.
- Identify target and populations to train, test, validate and predict.
- Train, evaluate and deploy model.
- Document impact from ML deployment.
- Implement Feature engineering and feature store set up.
- Define Hyperparameter tuning strategy.
- Define Explainability/interpretability strategy in dashboard visualizations.
- Define Model Monitoring Strategy (such as data drift). 

### Phase 4: Agentic AI Automation
- Define Agentic AI use case
- Design and Implement AI workflow for automated insights
- Integrate Agentic AI with dashbords and reporting
- Define evaluation metrics for Ai Recommendations
- Visibility 
