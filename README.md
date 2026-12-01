# Hotel Booking Cancellation Prediction | XGBoost

## Project Overview

This project focuses on predicting hotel booking cancellations using XGBoost, a powerful gradient boosting machine learning algorithm for classification problems.

The objective is to develop and optimize a predictive model capable of identifying bookings that are likely to be canceled, supporting better decision-making in the hospitality industry.

## Business Problem

Hotel booking cancellations can negatively impact revenue, occupancy rates, and operational efficiency. Machine learning can help hotels anticipate potential cancellations and improve their booking management strategies.

## Dataset

The project uses a hotel booking dataset containing information related to:

- Booking lead time
- Guest characteristics
- Previous booking cancellations
- Length of stay
- Average daily rate
- Special requests
- Booking history

The target variable is `is_canceled`:

- **0:** Booking not canceled
- **1:** Booking canceled

## Technologies & Libraries

- Python
- Pandas
- NumPy
- Scikit-learn
- XGBoost
- Matplotlib
- Jupyter Notebook

## Machine Learning Workflow

1. Data exploration and preparation
2. Feature and target variable selection
3. Training and testing dataset separation
4. Baseline XGBoost model development
5. Hyperparameter tuning using RandomizedSearchCV
6. Cross-validation and model evaluation
7. Feature importance analysis
8. Decision tree visualization

## Project Structure

| Notebook | Description |
|---|---|
| `XGBoost.ipynb` | Baseline classification model, training and performance evaluation. |
| `XGBoost2.ipynb` | Hyperparameter optimization, cross-validation and evaluation of the optimized model. |

## Model Optimization

RandomizedSearchCV is applied to explore different combinations of XGBoost hyperparameters, aiming to improve predictive performance and model generalization.

Feature importance and decision tree visualizations are used to better understand the model's predictions and decision-making process.

## Business Applications

- Hotel cancellation risk assessment
- Revenue management
- Occupancy planning
- Booking management optimization
- Data-driven business decision-making

## Key Skills Demonstrated

- Machine Learning
- Predictive Analytics
- Binary Classification
- Hyperparameter Tuning
- Cross-Validation
- Model Evaluation
- Feature Importance Analysis
- Data Visualization
- Model Interpretability

## Future Improvements

- Evaluate additional classification metrics, including precision, recall, F1-score and ROC-AUC.
- Compare XGBoost with other machine learning algorithms.
- Implement SHAP for enhanced model explainability.
- Explore deployment through an interactive prediction application.

