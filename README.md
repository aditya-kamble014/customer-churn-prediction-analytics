# Customer Churn Prediction and Analytics System

## Project Overview
The Customer Churn Prediction and Analytics System is a machine learning and business intelligence project designed to identify customers who are likely to discontinue a company's services.

The project uses the IBM Telco Customer Churn dataset to analyze customer behavior, build predictive machine learning models, categorize customers based on churn risk, and visualize business insights using Power BI.

## Objectives
- Analyze customer behavior and churn patterns.
- Perform data cleaning and exploratory data analysis.
- Build machine learning models to predict customer churn.
- Compare Logistic Regression and Random Forest models.
- Identify customers based on churn risk categories.
- Develop an interactive Power BI dashboard for business insights.

## Technologies Used
- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Power BI

## Dataset
**Source:** IBM Telco Customer Churn Dataset (Kaggle)

- Total Records: 7,043
- Total Features: 21
- Churned Customers: 1,869
- Non-Churned Customers: 5,174

## Machine Learning Models

Two machine learning algorithms were implemented and evaluated:

| Model | Accuracy | Precision | Recall | F1 Score |
|---|---:|---:|---:|---:|
| Logistic Regression | 80.70% | 65.84% | 56.68% | 60.92% |
| Random Forest | 79.13% | 63.89% | 49.20% | 55.59% |

Logistic Regression achieved better performance across the reported evaluation metrics.

## Customer Churn Risk Segmentation

Customers were categorized into three risk levels:

| Risk Category | Customers |
|---|---:|
| Low Risk | 866 |
| Medium Risk | 333 |
| High Risk | 210 |

Total Risk Categorized Customers: 1,409

## Power BI Dashboard
The project includes a four-page Power BI dashboard designed to visualize customer demographics, service usage, churn patterns, and customer risk insights.

## Project Structure
```text
customer-churn-prediction-analytics/
│
├── notebooks/
│   └── Customer_Churn_Prediction_Analytics.ipynb
│
├── data/
├── predictions/
├── dashboard/
├── results/
└── README.md
```

## Expected Business Benefits
- Identify customers at risk of leaving.
- Understand important churn patterns.
- Support customer retention strategies.
- Enable data-driven business decisions.

## Future Scope
- Improve model performance through hyperparameter tuning.
- Explore advanced machine learning algorithms.
- Integrate real-time churn prediction.
- Develop automated customer retention recommendations.

## Author
**Aditya Kamble**

B.Sc. Artificial Intelligence and Data Analytics

## Acknowledgements
Dataset: IBM Telco Customer Churn Dataset, available on Kaggle.
