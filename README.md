# AfriMarket — Near-Real-Time E-Commerce Fraud Intelligence Platform

## Project Overview

AfriMarket is an end-to-end fraud intelligence platform designed to detect suspicious e-commerce transactions, assess fraud risk, and support investigation and business decision-making.

The platform integrates streaming data ingestion, distributed processing, machine learning, multiple storage systems, and an interactive analytics dashboard.

This project was developed as a group project for CIS 641 — Big Data Systems at Minnesota State University, Mankato, during Fall 2026.

**Project Scope:** The primary focus of this project was the design, integration, and optimization of an end-to-end big data architecture rather than maximizing machine learning model performance. The fraud detection model served as an important component of the platform, while further feature engineering, hyperparameter tuning, and model performance improvements remain areas for future work.

## Business Problem

As e-commerce businesses grow, increasing transaction volumes and evolving fraud patterns make traditional fraud detection methods less effective.

AfriMarket addresses these challenges by:

- Processing incoming transactions in near real time.
- Identifying potentially fraudulent transactions using machine learning.
- Supporting fraud investigations and analyst decision-making.
- Connecting customer complaints with transaction records.
- Providing operational, management, and system performance insights.
- Supporting model retraining as fraud patterns evolve.

## Dataset

| Dataset | Description |
|---|---|
| IEEE-CIS Fraud Detection | Original dataset containing 590,540 transactions and 434 columns after merging transaction and identity data |
| Transaction sample | 30,000 unique transactions used for development and testing |
| Customer complaints | 1,200 synthetic complaint records linked to transactions through TransactionID |

The project combines structured transaction data with unstructured customer complaint text.

## System Architecture

![System Architecture](docs/architecture.png)

The platform uses a containerized architecture in which different technologies serve specialized purposes.

| Technology | Purpose |
|---|---|
| Apache Kafka | Transaction and customer complaint ingestion |
| Apache Spark | Distributed processing, feature engineering, and fraud scoring |
| Spark MLlib | Machine learning model training and prediction |
| Hadoop HDFS | Historical data, models, processed data, and streaming checkpoints |
| MySQL | Fraud scores and investigation case management |
| Apache Cassandra | Customer complaint storage and retrieval |
| Streamlit | Interactive dashboard and investigation interface |
| Docker Compose | Containerized deployment and service integration |

Transactions and complaints enter Kafka through separate topics. Spark processes incoming transactions in micro-batches, generates fraud risk scores, and stores the results.

The Streamlit dashboard retrieves information from MySQL and Cassandra to support monitoring, investigation, and business decision-making.

## Machine Learning and Fraud Scoring

The system compares Logistic Regression and Gradient Boosted Trees using chronological data splitting and historical transaction features designed to avoid data leakage.

The Gradient Boosted Trees model generates a fraud risk score between 0 and 1 for each transaction.

Based on the selected thresholds, transactions receive one of three decisions:

- **APPROVE:** Low-risk transaction.
- **REVIEW:** Transaction requiring further investigation.
- **BLOCK:** High-risk transaction.

These decisions represent model recommendations rather than actual payment processing actions.

Model performance is evaluated using precision-recall metrics because of the imbalanced nature of fraud detection.

The project also evaluates estimated business savings using:

**Net Savings = Fraud Dollars Caught − (False Positives × $15)**

The $15 represents an assumed business cost per false positive. Therefore, the calculated savings are estimated rather than actual financial gains.

## Model Retraining

Since fraud patterns can change over time, the platform includes a model retraining pipeline.

The pipeline:

- Combines historical data with newly archived transactions.
- Removes duplicate transaction records.
- Trains a candidate model.
- Compares candidate and existing model performance.
- Supports model promotion and rollback based on evaluation results.

The retraining workflow is designed to operate during periods of lower transaction activity to reduce competition for computing resources.

## Interactive Dashboard

The Streamlit dashboard provides six main sections.

### 1. Transaction Overview

![Transaction Overview](docs/screenshots/overview.png)

- Transaction volume and risk distribution.
- Approved, reviewed, and blocked transactions.
- Time-based filtering and transaction search.
- Data export for further analysis.

### 2. Fraud Investigations

![Investigation Performance](docs/screenshots/investigation_performance.png)

![Investigation Queue](docs/screenshots/investigation_queue.png)

![Investigation Details](docs/screenshots/investigation_details.png)

- Investigation case management.
- Transaction risk scores and associated complaints.
- Analyst assignments and case status updates.
- Investigation notes and final analyst decisions.

### 3. Complaint Analytics

![Complaint Performance](docs/screenshots/complaint_performance.png)

![Complaint Analytics](docs/screenshots/complaint_analytics.png)

- Customer complaint categories and statuses.
- Relationships between complaints and suspicious transactions.
- Integration of Cassandra complaint records with MySQL fraud results.

### 4. Management Reporting

![Management Reporting](docs/screenshots/management.png)

- Transaction trends and fraud risk.
- Investigation completion rates.
- Analyst workloads.
- Operational performance insights.

### 5. System Monitoring

![System Monitoring](docs/screenshots/system_monitoring.png)

![HDFS Monitoring](docs/screenshots/hdfs_monitoring.png)

- Infrastructure and service health.
- Spark worker monitoring.
- HDFS storage information.
- Streaming progress and checkpoint monitoring.

### 6. Model & Retraining

![Model and Retraining](docs/screenshots/model_retraining.png)

- Model evaluation.
- Retraining management.
- Performance comparison between existing and candidate models.

## My Contributions

**Bintou Germaine Ba**

My primary responsibilities included:

- Implementing MySQL for fraud scoring results and investigation case management.
- Implementing Cassandra for customer complaint storage and retrieval.
- Developing the six-section Streamlit dashboard and integrating information from multiple system components.
- Optimizing the Spark Structured Streaming pipeline.
- Participating in system integration, testing, debugging, and performance evaluation.

## Performance Optimization

One of my main contributions was improving the efficiency of the Spark streaming pipeline.

The optimization focused on:

- **Data persistence:** Reducing repeated computations by reusing previously processed data.
- **Broadcast joins:** Minimizing unnecessary data movement between Spark executors.
- **Spark configuration adjustments:** Improving resource utilization and micro-batch processing.

### Benchmark Results

| Metric | Before Optimization | After Optimization |
|---|---:|---:|
| Transactions tested | 1,000 | 1,000 |
| Processing time | 304 seconds | 121 seconds |

### Key Results

- **60.2% reduction in processing time.**
- **183 seconds saved during the benchmark.**
- **Approximately 2.51 times the original processing speed.**

These results represent an observed benchmark conducted in our development environment.

## Project Structure

```text
near-real-time-fraud-detection-system/
├── cassandra/          # Cassandra initialization and schema
├── dashboard/          # Streamlit dashboard
├── data/               # Local project datasets
├── ingestion/          # Kafka producers and complaint consumer
├── mysql/              # MySQL initialization and schemas
├── results/            # Model evaluation results
├── retraining/         # Model retraining pipeline
├── spark_processing/   # Data processing and fraud scoring
├── compose.yaml        # Docker service configuration
├── .env.example        # Environment configuration template
├── .gitignore
├── requirements.txt
└── README.md
```

## Running the Project

### Requirements

- Docker Engine
- Docker Compose
- Transaction and complaint datasets
- Trained fraud model and decision thresholds

### Configure Environment Variables

```bash
cp .env.example .env
```

Configure the required database credentials in the local `.env` file.

### Start the System

Once the required datasets and model artifacts have been prepared:

```bash
docker compose up -d --build
```

### Check Service Status

```bash
docker compose ps -a
```

### Access the Dashboard

Open the following address from the Docker host:

```text
http://localhost:8501
```

The system was developed and tested on an Ubuntu virtual machine. A completely fresh deployment requires initialization of the historical data and trained model artifacts and has not yet been independently validated.

## Current Limitations

- Limited computing resources and single-machine deployment.
- Use of historical transaction data and synthetic customer complaints.
- Manual customer complaint analysis.
- Limited large-scale scalability testing.
- Limited machine learning performance optimization.

## Future Improvements

- Multi-machine deployment and scalability testing.
- Integration with live e-commerce transaction sources.
- Further feature engineering and hyperparameter tuning to improve fraud detection performance.
- Automated customer complaint text analysis.
- Incorporation of analyst feedback into model retraining.
- Additional production-level reliability and security testing.

## Team and Acknowledgments

This project was developed collaboratively as part of CIS 641 — Big Data Systems.

Each team member contributed to different components of the platform, followed by collaborative integration, testing, and evaluation.

This repository presents the integrated project with particular emphasis on my individual contributions to database management, dashboard development, and streaming performance optimization.

**Original team repository:**  
https://github.com/abdull254/AfriMarket
