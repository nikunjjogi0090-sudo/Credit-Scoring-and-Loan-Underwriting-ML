# Credit Scoring and Loan Underwriting Using Machine Learning

## Project Overview

This project demonstrates the practical application of Artificial Intelligence and Machine Learning in the banking, FinTech and digital lending industries.

The main purpose of this project is to assess borrower creditworthiness, predict credit risk probabilities and simulate loan underwriting decisions using machine learning algorithms.

The project combines predictive analytics and rule-based decision-making to demonstrate how financial institutions can support their lending operations.

## Project Objectives

- Understand credit scoring and loan underwriting.
- Analyze borrowers' financial and demographic characteristics.
- Predict customer credit risk using machine learning.
- Compare the performance of different classification models.
- Identify important factors affecting creditworthiness.
- Simulate loan approval and rejection decisions.
- Understand risk-based lending and pricing.

## Machine Learning Models

### 1. Logistic Regression

Predicts customer credit risk and estimates the probability of a borrower belonging to the risk category.

### 2. Decision Tree Classifier

Classifies borrowers through a tree-based decision-making structure and provides a visual representation of credit risk classification.

### 3. Random Forest Classifier

Combines multiple decision trees to predict borrower risk and identify important features influencing creditworthiness.

## Dataset and Features

The implementation is designed for the German Credit dataset with the following selected features:

- Loan Duration
- Loan Amount
- Installment Percentage
- Customer Age
- Existing Credits Count
- Number of Dependents

The target variable is Risk, classified into two categories:

- 0 – No Risk
- 1 – Risk

The dataset is divided into 70% training data and 30% testing data.

## Project Workflow

1. Import Python libraries.
2. Load and understand the dataset.
3. Analyze customer risk distribution.
4. Prepare data and select important features.
5. Train machine learning models.
6. Evaluate and compare model performance.
7. Calculate borrower risk probabilities.
8. Apply loan underwriting rules.
9. Visualize loan approval and rejection decisions.

## Automated Loan Underwriting

The project implements illustrative underwriting rules based on predicted credit risk probabilities.

| Risk Probability | Underwriting Decision |
|---|---|
| Below 30% | Approve – Standard Rate |
| 30% to below 50% | Approve – Higher Rate / Lower Limit |
| 50% and above | Reject or Manual Review |

These thresholds are academic assumptions used to demonstrate risk-based lending decisions.

## Model Evaluation

The project uses the following performance evaluation techniques:

- Accuracy Score
- ROC-AUC Score
- Precision
- Recall
- F1-Score
- Classification Report
- Feature Importance Analysis
- Model Performance Comparison

## Data Visualization

The project includes:

- Credit Risk Decision Tree
- Random Forest Feature Importance Chart
- Machine Learning Model Comparison Chart
- Loan Approval and Rejection Pie Chart
- Loan Underwriting Summary

## Technologies and Tools

- Python
- Google Colab
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Real-World FinTech Applications

- Digital loan underwriting
- Creditworthiness assessment
- Banking risk management
- Automated lending decisions
- Risk-based loan pricing
- Customer risk profiling
- Predictive financial analytics
- NBFC lending operations

## Repository Contents

- Jupyter Notebook containing the complete machine learning implementation.
- Python script containing model training, evaluation and underwriting logic.
- Compatible German Credit dataset required to execute the project.

## Future Improvements

- Develop an interactive credit scoring dashboard.
- Introduce additional financial and repayment history variables.
- Implement explainable AI techniques.
- Evaluate model fairness and potential bias.
- Improve risk probability calibration.
- Integrate human review and responsible lending controls.

## Conclusion

This project demonstrates how machine learning can support credit scoring and loan underwriting in the financial services industry. By combining predictive models with rule-based underwriting, the project illustrates the role of AI in modern digital lending and financial risk management.

## Disclaimer

This project is developed for academic and educational purposes. The models and underwriting thresholds are not validated for real-world lending decisions.
