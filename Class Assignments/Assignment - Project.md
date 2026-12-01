# **🔵 Assignment — Smart Meter Fault Prediction using Machine Learning**

**Difficulty Level:** Beginner to Intermediate\
**Duration:** 30 minutes\
**Tools:** Python, NumPy, Pandas, Matplotlib and Scikit-learn

## **🎯 1. Business Scenario**

An electricity meter manufacturing and monitoring company maintains operational records of smart meters. The company wants to predict whether a meter is likely to develop a fault within the next seven days based on its operational characteristics.

Develop a Machine Learning classification model to assist in identifying potentially faulty meters.

## **📂 2. Dataset**

**Download Smart_Meter_Fault_Data.csv**

The dataset contains **300 synthetic records** with the following columns:

| Column                   | Description                                        |
| ------------------------ | -------------------------------------------------- |
| `Meter_ID`               | Unique meter identification number                 |
| `Voltage_Deviation_V`    | Voltage deviation from the nominal value, in volts |
| `Temperature_C`          | Operating temperature in Celsius                   |
| `Communication_Failures` | Number of recent communication failures            |
| `Meter_Age_Months`       | Age of the meter in months                         |
| `Fault_Next_7_Days`      | 0 = No Fault, 1 = Fault                            |

The dataset intentionally contains a few missing values for practising data cleaning. It contains no actual Secure Meters operational data.

## **📋 3. Assignment Tasks**

- Import the dataset, display its structure and descriptive statistics, and handle missing values.
- Generate a bar chart showing the number of faulty and non-faulty meters.
- Identify the independent and dependent variables, excluding `Meter_ID`, and split the dataset into 70% training and 30% testing data.
- Apply `StandardScaler`, fitting it only on training data, and develop a Logistic Regression model.
- Generate the Confusion Matrix and calculate Accuracy, Precision, Recall and F1-score.
- Predict the fault status and probability for the following hypothetical meter.

| Input parameter        | Value     |
| ---------------------- | --------- |
| Voltage Deviation      | 18 V      |
| Temperature            | 58°C      |
| Communication Failures | 5         |
| Meter Age              | 48 months |

## **✅ 4. Expected Deliverables**

A single Jupyter Notebook containing data exploration, preprocessing, visualization, model training, performance evaluation, prediction and at least three meaningful observations.

## **⏱️ 5. Suggested Time Allocation**

| Activity                      | Duration       |
| ----------------------------- | -------------- |
| Data Exploration and Cleaning | 5 minutes      |
| Data Visualization            | 5 minutes      |
| Data Preparation and Scaling  | 5 minutes      |
| Model Training                | 5 minutes      |
| Model Evaluation              | 5 minutes      |
| Prediction and Conclusion     | 5 minutes      |
| **Total**                     | **30 minutes** |

## **📘 6. Reference Classwork**

Participants may refer to the following notebooks from your repository:

| Classwork                                                                                                                                          | Application                |
| -------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------- |
| [Pandas.ipynb](https://github.com/toarnabtrainer/Secure-Meter-Classwork/blob/main/Pandas.ipynb?utm_source=chatgpt.com)                             | Data handling and cleaning |
| [Numpy.ipynb](https://github.com/toarnabtrainer/Secure-Meter-Classwork/blob/main/Numpy.ipynb?utm_source=chatgpt.com)                               | Numerical operations       |
| [Data Visualization.ipynb](https://github.com/toarnabtrainer/Secure-Meter-Classwork/blob/main/Data%20Visualization.ipynb?utm_source=chatgpt.com)   | Visualization              |
| [LogisticRegression.ipynb](https://github.com/toarnabtrainer/Secure-Meter-Classwork/blob/main/LogisticRegression.ipynb?utm_source=chatgpt.com)     | Model development          |
| [ROC Error Analysis.ipynb](https://github.com/toarnabtrainer/Secure-Meter-Classwork/blob/main/ROC%20Error%20Analysis.ipynb?utm_source=chatgpt.com) | Performance evaluation     |

## **🏆 7. Evaluation Criteria**

| Evaluation Parameter          | Marks   |
| ----------------------------- | ------- |
| Data Exploration and Cleaning | 20      |
| Data Visualization            | 10      |
| Feature Selection and Scaling | 15      |
| Model Development             | 20      |
| Performance Evaluation        | 20      |
| Prediction and Interpretation | 15      |
| **Total**                     | **100** |
