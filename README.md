# Credit-Card-Project
Readme only explains the structure of project for explanation of project please look at the report in report folder.
Dataset Link: https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud

## Project Structure

```
.
├── code/                           # All code files
│   ├── EDA.ipynb                   # Cleaning, splitting and SMOTE
│   ├── Logistic Regression.ipynb
│   ├── Dummy.ipynb
│   ├── KNN.ipynb
│   ├── Random Forest.ipynb
│   ├── XGBoost.ipynb
│   ├── MLP.ipynb
│   ├── Model Comparisons.ipynb     # All models side by side
│   └── SHAP Comparison.ipynb       # Which features drive predictions
├── metrics/                        # Metrics and reports of each model
│   ├── KNN/
│   ├── MLP/
│   ├── XGBoost/
│   ├── logistic_regression/
│   └── random_forest/
│   └── Dummy/
└── Report/
│   ├── Comparitive_Analysis_of_Machine_Learning_forCredit_Card_Fraud_Detection.pdf
│   ├── AI Report.pdf
│   ├── Similarity Report.pdf
└── README.md
└── Video.md                        
```
In code Section each file's name highlights the function of code in it, while in metrics section each folder's name tells which model's metrics are stored in it the metrics are stored in four files a classification report in classification_report.txt, confusion matrix for the model in confusion_matrix.csv, the detailed metrics in metrics.json, the predictions of model, actual label, and probability assigned by the model are located in predictions.csv.

Video.md contains the link of video walkthrough of the report and the code.
