# Employee Attrition Analysis: Predicting Staff Turnover Risk

Overview:
---
This project analyzes employee and workplace characteristics associated with staff turnover using exploratory data analysis and machine learning. The study compares classification models to identify potential employee retention opportunities.

Business Motivation:
---
Employee turnover increases recruitment, training, and operational costs. Understanding attrition patterns helps HR teams:
- Identify employee groups with higher observed turnover
- Understand relationships between working conditions and attrition
- Prioritize supportive employee retention initiatives

Dataset:
---
- Source: [IBM HR Analytics Employee Attrition & Performance](https://www.kaggle.com/datasets/pavansubhasht/ibm-hr-analytics-attrition-dataset)
- Volume: 1,470 employee records and 35 original variables
- Target: Attrition (Yes/No)
- Attrition rate: 16.12% (237 employees)
  
Four non-informative variables were removed. No missing values or duplicate records were identified. The dataset is synthetic.

Methodology:
---
Exploratory Data Analysis
- Examined overtime, job satisfaction, work-life balance, monthly income, and tenure
- Used descriptive statistics, cross-tabulations, bar charts, and boxplots

  
Predictive Modeling:
---
- Encoded categorical variables and performed an 80/20 stratified train-test split
- Developed logistic regression and decision tree models using balanced class weights
- Tuned logistic regression using five-fold cross-validation
- Compared the models with a majority-class baseline using accuracy, precision, recall, F1 score, and confusion matrices

Key Findings:
---
- Overtime employees had an attrition rate of 30.53%, compared with 10.44% for employees without overtime (approximately 2.9 times higher).
- Employees with two years or less of tenure had an attrition rate of 29.82%, compared with 11.97% for longer-tenured employees.
- Median monthly income was $3,202 for employees who left and $5,204 for those who stayed.
- Lower job satisfaction and poorer work-life balance were associated with higher attrition.
  
| Model | Accuracy | Recall | F1 Score |
| :--- | :---: | :---: | :---: |
| Majority-class baseline | 84.0% | 0.0% | 0.000 |
| Logistic regression | 75.2% | 61.7% | 0.443 |
| Decision tree | 72.8% | 63.8% | 0.429 |

Logistic regression achieved the highest test F1 score, identifying 29 of 47 actual departures.

The baseline model achieved 84% accuracy, but it failed to identify any employees who left the organization, highlighting the importance of evaluating precision, recall, and F1 score with imbalanced datasets.

Business Insights
---
- Review sustained overtime and employee workloads.
- Strengthen onboarding and mentorship for early-tenure employees.
- Evaluate compensation and workplace satisfaction patterns.
- Use risk indicators for supportive retention conversations, not automated employment decisions.
  
Findings are associations from a synthetic dataset, not evidence of causation.

Tools & Libraries
---
- Python
- pandas
- Matplotlib
- scikit-learn
- Google Colab / Jupyter Notebook

Contributors:
---
Jessica Guevara · Samantha Igoe · Milli Mahajan · Ella Tu

