KMT Purchase Predictor v1
Overview
KMT Purchase Predictor v1 is a machine learning project that predicts whether a customer is likely to purchase a product based on social network advertisement data.
The model uses a Decision Tree Classifier to analyze user attributes such as age and estimated salary, and outputs a prediction of purchase behavior.
This project demonstrates a complete ML workflow including:

Data loading
Data preprocessing
Model training
Model evaluation
Model persistence

Problem Statement
Businesses often struggle to identify which customers are likely to respond to advertisements. This model helps solve that by predicting purchase decisions using historical user data.

Dataset

The dataset used is:
Social_Network_Ads.csv
Features:
User ID (ignored)
Gender (ignored in this version)
Age
Estimated Salary
Target:
Purchased (0 = No, 1 = Yes)

Technologies Used
Python 🐍
Pandas
Scikit-learn
Joblib

Model Details
Algorithm: Decision Tree Classifier
Train/Test Split: 80% training, 20% testing
Evaluation Metric: Accuracy Score

Model Workflow
Load dataset using Pandas
Remove unnecessary columns (User ID, Gender)
Split data into features (X) and target (y)
Split dataset into training and testing sets
Train model using Decision Tree
Make predictions on test data
Evaluate model accuracy

Model Saving & Loading
You can save and reuse the trained model:

The model achieves an accuracy score depending on the train-test split.
Typical performance ranges between:

~85% – 95% accuracy

(May vary due to randomness in data splitting)

Limitations
Gender feature is not used (could improve accuracy if included)
No feature scaling applied
Model may overfit (Decision Trees are prone to overfitting)
Dataset is relatively small

Future Improvements
Use Random Forest or Gradient Boosting
Apply feature scaling
Include Gender encoding
Perform hyperparameter tuning
Build a web interface (Django/Flask)
Deploy as an API

Real-World Applications
Digital marketing optimization
Customer targeting
Sales prediction systems
E-commerce recommendation engines

Author

Kamate Ntuyenabo
Executive Director, Kamate Group Ltd (www.kamategroup.online)
Computer Science Student

Licence:
This project is open-source and available for learning and improvement.
Final Note
This project is a foundational machine learning implementation and can be expanded into a production-level predictive system.
