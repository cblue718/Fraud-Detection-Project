# Financial-Fraud-Detection 

Overview

In this project Machine Learning is used to detect fraudulent financial transactions. The goal is to accurately classify transactions as fraudulent (1) or legitimate (0) while handling a highly imbalanced dataset.

The workflow follows:

1. Exploratory Data Analysis (EDA)
2. Data Cleaning & Preprocessing
3. Model Development & Hyperparameter Tuning
4. Model Evaluation using F1 Score

Dataset Description with key features:

- "step": Time step (hours)
- NameOrig: The origin account name
- "type": Transaction type (TRANSFER, CASH_OUT, etc.)
- "amount": Transaction amount
- "oldbalanceOrg": Sender balance before transaction
- "newbalanceOrig": Sender balance after transaction
- "oldbalanceDest": destination balance before transaction
- "newbalanceDest": destination balance after transaction
- "isFlaggedFraud": fraud flag for transactions greater than 200,0000
- "isFraud": Target variable (1 = Fraud, 0 = Not Fraud)

Project Structure

── Explore.ipynb
── Transform.ipynb
── Model.ipynb
── report.md
── cleaned_fraud_data.csv
── README.md

1. Exploratory Data Analysis (EDA)

Steps:

- Univariate analysis (distribution of variables)
- Bivariate analysis (feature vs target)
- Multivariate analysis (feature interactions)
- Pair plots and correlation heatmaps

Insights:

- Dataset is highly imbalanced
- Fraud mainly occurs in:
  - TRANSFER
  - CASH_OUT
- Fraud transactions often involve:
  - Large amounts
  - Abnormal balance changes

Hypothesis:

Fraudulent transactions are more likely to occur in TRANSFER and CASH_OUT transaction types, particularly when large amounts are involved and balance changes deviate from expected patterns.

🧹 2. Data Cleaning & Preprocessing

Steps:

- Removed unnecessary columns:
  - "nameOrig", "nameDest", "steps (identifiers)
- Checked for missing values
- Encoded categorical variable ("type")
- Engineered new features:
  - "orig_diff = oldbalanceOrg - newbalanceOrig"
  - "dest_diff = newbalanceDest - oldbalanceDest"
- Saved cleaned dataset for modeling

🤖 3. Model Development

Models Used:

- RandomForestClassifier
- LogisticRegression

Why Random Forest?

- Handles nonlinear relationships
- Works well with imbalanced datasets
- Tough to noise and outliers

⚙️ Hyperparameter Tuning

Hyperparameters were optimized using:

- RandomizedSearchCV
- Evaluation metric: F1 Score

Optimization Strategy:

- Used a subset of training data to reduce computation time
- Final model retrained on full training data

📊 4. Model Evaluation

Metrics Used:

- Confusion Matrix
- Precision (false positives)
- Recall (false negatives)
- F1 Score

Why F1 Score?

The dataset is imbalanced.
F1 Score balances

Results

- Hyperparameter tuning improved:
  - Fraud detection rate
  - Balance between precision and recall

Final F1 Score:
0.9180327868852459



1. Which insights did you gain from you EDA?

The dataset is imbalanced. There was not mamy fraudulent transactions. Fraud mostly appeared in the "Transfer and Cash Out" transactions. Transaction amounts were highly right skewed.

2. How did you determine which columns to drop?
I droped "step, name org, and dest name" becaused they are behavioral features in this dataset. They did not provide any information that could be used to predict fraud

3. Which hyperparameter tuning strategy did you use? Why?
I used RandomSearchCV because I thought it would be the best way to identify model configuratons and and optimize F1 Score. Also, it runs fasters than GridSearchCV considering that the dataset is fairly large.

4. How did your model's performance change after discovering optimal hyperparameters? 
The model improved and the F1 Score increased with a better balance between precision and recall.

5. What was your final F1 Score?
Final F1 Score: 0.9180327868852459
Original F1 Score: 0.8793103448275862


