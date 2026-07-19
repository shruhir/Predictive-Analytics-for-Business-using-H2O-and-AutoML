## Project Overview
This project applies predictive analytics and automatic machine learning (AutoML) to solve real-world customer churn problems in two industries:

Banking (customer exit prediction)

Telecom (customer churn prediction)

By leveraging H2O AutoML and deep learning models, the project demonstrates how businesses can use data-driven approaches to improve customer retention strategies.

## Objectives
-Apply machine learning and predictive analytics to business churn problems.
-Explain and implement automatic machine learning (AutoML) using H2O.
-Build and evaluate Neural Network models for churn prediction.
-Compare performance between traditional ML pipelines and AutoML ensembles.

## Datasets
Banking Dataset: Churn_Modelling.csv
Telecom Dataset: Telco Customer Churn (raw.githubusercontent.com)
Both datasets contain customer demographics, account information, and churn labels.

## Tech Stack
Languages: Python
Libraries: Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn, TensorFlow/Keras
AutoML Framework: H2O.ai AutoML

## Workflow
1.Data Preprocessing
-Handle missing values
-Encode categorical variables
-Scale numerical features
2.Exploratory Data Analysis (EDA)
-Visualize churn distribution
-Analyze churn by demographics, services, and contracts
-Feature engineering (ratios, tenure by age, etc.)
3.Model Development
-Build a Neural Network with Keras
-Evaluate using accuracy, confusion matrix, classification report
4.AutoML with H2O
-Initialize H2O cluster
-Train AutoML models with leaderboard comparison
-Evaluate best model (Stacked Ensemble) on test data

## Results
Banking Dataset: Neural Network achieved ~80–85% accuracy; AutoML stacked ensemble improved performance further.
Telecom Dataset: AutoML models captured complex churn patterns better than manual NN, highlighting contract type and payment method as key churn drivers.

## Business Impact
Banking: Helps identify customers likely to exit, enabling proactive retention offers.
Telecom: Provides insights into churn drivers (e.g., contract type, internet service), guiding customer loyalty programs.

## How to Run
# Install dependencies
pip install requests tabulate "colorama>=0.3.8" future h2o tensorflow scikit-learn seaborn matplotlib

# Run Jupyter Notebook or Python script
jupyter notebook

## References
H2O.ai AutoML Documentation
TensorFlow/Keras Neural Networks
Customer Churn Analytics case studies
