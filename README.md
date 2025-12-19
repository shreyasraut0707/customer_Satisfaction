# Customer Satisfaction Prediction

A machine learning project that predicts customer satisfaction ratings for tech product support tickets.

**GitHub**: https://github.com/shreyasraut0707/customer_Satisfaction

## About This Project

I built this project for my data science internship. It takes customer support ticket data and predicts how satisfied the customer will be on a 1-5 scale. The main goal was to help identify at-risk customers early so support teams can prioritize them.

## What's in This Repo

```
customer_Satisfaction/
|-- Customer_Satisfaction_Prediction.ipynb   (Main notebook)
|-- customer_support_tickets.csv             (Dataset)
|-- README.md                                  
|-- requirements.txt                           
|-- models/                                    
|   |-- customer_satisfaction_model.pkl       
|   |-- feature_scaler.pkl                    
|   |-- label_encoders.pkl                    
|   +-- feature_names.pkl                     
+-- results/                                   
    |-- customer_segments.csv         
    |-- model_performance_metrics.csv
    |-- model_predictions.csv                 
    +-- feature_importance.csv                
```

## Dataset

- 8,469 customer support tickets
- 17 features including customer age, ticket type, priority, channel, response time
- Target: Customer satisfaction rating (1-5)

## How to Run

1. Install the required packages:
```bash
pip install -r requirements.txt
```

2. Open the notebook:
```bash
jupyter notebook Customer_Satisfaction_Prediction.ipynb
```

3. Run all cells

## What I Did

- Cleaned the data (67% of satisfaction ratings were missing)
- Created new features like response time categories and complexity scores
- Tried multiple ML models - Random Forest, Gradient Boosting, KNN, etc.
- Used GridSearchCV to tune hyperparameters
- Segmented customers into 4 groups using K-Means
- Analyzed trends over time

## Models Trained

| Model | Accuracy |
|-------|----------|
| Stacking Ensemble | 60.4% |
| Random Forest | 60.0% |
| Gradient Boosting | 58.8% |
| Decision Tree | 54.6% |
| K-Nearest Neighbors | 54.5% |
| Logistic Regression | 54.0% |

## Main Findings

1. Response time is the biggest factor affecting satisfaction
2. High priority tickets need faster responses
3. Some products consistently get lower ratings
4. Weekend tickets tend to have different patterns

## Libraries Used

- pandas, numpy - data handling
- matplotlib, seaborn - visualization
- scikit-learn - machine learning
- joblib - saving models

## Author

Shreyas - Data Science Intern

December 2025
