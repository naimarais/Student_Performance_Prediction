# Student_Performance_Prediction
Developed a machine learning regression model to predict student final grades (G3) using a dataset from a Portuguese school system. The project involved a comprehensive data analysis pipeline:

Data Preparation: Handled missing values, identified a target variable, and split data into training and testing sets. Implemented a custom transformer to sum absence data and conditionally drop G1/G2 grades, demonstrating flexible feature engineering.
Feature Engineering: Utilized sklearn pipelines with SimpleImputer, StandardScaler, OneHotEncoder, and OrdinalEncoder for numeric, categorical, and ordinal features.
Model Selection & Evaluation: Explored Linear Regression, Support Vector Machine (SVM), and Lasso Regression. Employed 3-fold cross-validation with RMSE metric to compare models, revealing the significant impact of G1/G2 grades on prediction accuracy.
Hyperparameter Tuning: Fine-tuned the best-performing SVM model using GridSearchCV to optimize hyperparameters (C, gamma, kernel) and enhance model performance for both scenarios (with and without G1/G2 grades).
Performance Measurement: Evaluated the final selected models on an unseen test set, calculating RMSE and R² scores to assess generalization error and validate the model's predictive capability.
Key Outcome: Demonstrated proficiency in end-to-end machine learning project development, from data ingestion and preprocessing to model selection, hyperparameter tuning, and robust evaluation.
