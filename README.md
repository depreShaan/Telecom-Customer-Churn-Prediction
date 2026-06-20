# Telecom Customer Churn Prediction using Machine Learning

## Overview

Customer churn is a major challenge in the telecommunications industry, where losing existing customers directly impacts revenue and growth. This project develops and evaluates multiple machine learning models to predict customer churn using the IBM Telco Customer Churn dataset.

The objective is to identify customers who are likely to leave a telecom service provider so that proactive retention strategies can be implemented.

This project was completed as part of a Machine Learning research study and includes:

* Research Paper (IEEE Format)
* Complete Jupyter Notebook Implementation
* Dataset
* Project Demonstration Video

---

## Research Paper

The complete IEEE-format research paper can be found in:

```text
paper/IEEE_Paper.pdf
```

The paper presents:

* Literature Review
* Dataset Analysis
* Data Preprocessing Pipeline
* Model Development
* Experimental Results
* Comparative Performance Evaluation

---

## Dataset

Dataset: IBM Telco Customer Churn Dataset

Features include:

* Customer Demographics
* Service Subscriptions
* Contract Information
* Billing Information
* Customer Tenure

Target Variable:

```text
Churn
```

Classification Labels:

* Yes → Customer Left
* No → Customer Stayed

---

## Methodology

### Data Preprocessing

The following preprocessing steps were performed:

* Removal of non-predictive features
* Handling categorical variables
* Binary Encoding
* One-Hot Encoding
* Correlation Analysis
* Multicollinearity Reduction
* Train-Test Split (80:20)

---

## Machine Learning Models

Five supervised learning algorithms were implemented:

1. Logistic Regression
2. Random Forest
3. XGBoost
4. Support Vector Machine (SVM)
5. Decision Tree

---

## Results

| Model               | Accuracy | Precision | Recall | F1 Score | AUC-ROC |
| ------------------- | -------- | --------- | ------ | -------- | ------- |
| Logistic Regression | 80.41%   | 0.7980    | 0.8041 | 0.8002   | 0.8475  |
| Random Forest       | 79.21%   | 0.7787    | 0.7921 | 0.7699   | 0.8509  |
| SVM                 | 79.35%   | 0.7855    | 0.7935 | 0.7882   | 0.5278  |
| XGBoost             | 76.79%   | 0.8000    | 0.7679 | 0.7774   | 0.8427  |
| Decision Tree       | 76.44%   | 0.7583    | 0.7644 | 0.7609   | 0.7673  |

### Key Findings

* Logistic Regression achieved the highest overall accuracy.
* Random Forest achieved the best AUC-ROC score.
* XGBoost produced the highest precision.
* Decision Tree provided the most interpretable model.
* Simple linear models can perform competitively for churn prediction.

---

## Visualizations

The project includes:

* Churn Class Distribution
* Feature Distributions
* Correlation Matrix
* Model Performance Comparison

All visualizations are available in the `images/` directory.

---

## Project Demonstration

Watch the project demonstration here:

```text
https://youtu.be/ZBINhokDbuE
```

---

## Repository Structure

```text
Telecom-Customer-Churn-Prediction/
│
├── README.md
├── paper/
├── notebook/
├── dataset/
├── images/
├── presentation/
└── requirements.txt
```

---

## Installation

Clone the repository:

```bash
git clone https://github.com/yourusername/Telecom-Customer-Churn-Prediction.git
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

---

## Technologies Used

* Python
* Pandas
* NumPy
* Scikit-Learn
* XGBoost
* Matplotlib
* Seaborn
* Jupyter Notebook

---

## Authors

Saif Alam Shaan
Department of Computer Science
BRAC University

Rhydnan Tabassum
Department of Computer Science and Engineering
BRAC University

---

## License

This project is intended for academic and educational purposes.
