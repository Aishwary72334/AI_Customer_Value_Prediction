# AI-Powered Customer Value Prediction & Retention System

A machine learning project built using RapidMiner Studio to identify and predict high-value customers from retail transaction data. The project focuses on customer retention, revenue analysis, and business intelligence through data-driven insights.

---

## Project Overview

Businesses often struggle to identify which customers contribute the most revenue. This project uses transaction data and machine learning to classify high-value customers and help businesses make smarter retention and marketing decisions.

The workflow was developed using RapidMiner Studio and includes:
- Data preprocessing
- Revenue feature engineering
- Customer-level aggregation
- Machine learning classification
- Performance evaluation

---

## Features

- Data cleaning and preprocessing
- Revenue calculation using Quantity × UnitPrice
- Customer-wise revenue aggregation
- High-value customer classification
- Decision Tree machine learning model
- Prediction performance evaluation

---

## Tech Stack

- RapidMiner Studio
- Machine Learning
- Decision Tree Classification
- Data Analytics

---

## Workflow

1. Import Dataset
2. Filter Invalid Values
3. Generate Revenue Feature
4. Aggregate Customer Revenue
5. Create High_Value Labels
6. Train-Test Split
7. Decision Tree Training
8. Model Evaluation

---

## Workflow Screenshot

![Workflow](Screenshots/Workflow.png)

---

## Performance Results

![Performance](Screenshots/Performance.jpeg)

---

## Dataset

Dataset used:
**Online Retail Dataset** from the UCI Machine Learning Repository.

Dataset Link:
https://archive.ics.uci.edu/ml/datasets/Online+Retail

Direct Download:
https://archive.ics.uci.edu/ml/machine-learning-databases/00352/Online%20Retail.xlsx

---

## How to Run

1. Open the `.rmp` file in RapidMiner Studio
2. Open the `Read CSV` operator
3. Re-select the dataset file if the path is broken
4. Run the workflow

---

## Project Structure

```text
├── Process/
│   └── Customer_Value_Prediction.rmp
│
├── Presentation/
│   └── project_presentation.pdf
│
├── Screenshots/
│   ├── workflow.png
│   └── performance.jpeg
│
└── README.md
```
---

## Results

The model successfully identifies high-value customers using transaction history and revenue patterns.

Key insights:
- A small percentage of customers contribute most of the revenue
- Customer segmentation improves business targeting
- Machine learning can support retention strategies

---

## Future Improvements

- Real-time customer prediction
- Recommendation systems
- Dashboard integration
- Advanced ML models

---

## Author

Aishwary Agarwal

GitHub: https://github.com/Aishwary72334

Instagram: https://www.instagram.com/aish.kiaish/
