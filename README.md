# 💰 Stripe to Postgres: Financial Reconciliation Engine

## 🏗️ Architecture Overview
This system automates the daily synchronization of financial data, converting raw Stripe API payloads into structured, audit-ready PostgreSQL records.



### 🛠️ Key Technical Features:
* **Time-Windowed Extraction:** Optimized to fetch only the last 24 hours of data to minimize memory overhead.
* **JS Data Normalization:** Custom Code node flattens nested JSON and handles currency conversion (Cents -> USD).
* **Idempotent Upsert:** Prevents duplicate entries by matching on `transaction_id`.
* **Global Error Handling:** Dedicated error-trigger branch for real-time DevOps alerts via Slack.

### 🚀 How to Use
1. Import the `.json` file into your n8n instance.
2. Configure Stripe (OAuth2) and PostgreSQL credentials.
3. Set the 'Alert DevOps' Slack webhook URL.
