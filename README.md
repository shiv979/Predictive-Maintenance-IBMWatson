#  Predictive Maintenance of Industrial Machinery
# 🔧 Predictive Maintenance of Industrial Machinery

![Python](https://img.shields.io/badge/Python-3.12-blue?logo=python)
![IBM Watson Studio](https://img.shields.io/badge/IBM-Watson%20Studio-052FAD?logo=ibm)
![Scikit-Learn](https://img.shields.io/badge/scikit--learn-ML-orange?logo=scikitlearn)
![Status](https://img.shields.io/badge/Status-Completed-success)


### 📖 Project Overview
This project focuses on predicting machine failures using machine learning techniques based on industrial sensor data. The objective is to identify potential equipment failures before they occur, enabling proactive maintenance, reducing downtime, and improving operational efficiency.

The project was developed using **IBM Watson Studio (IBM Cloud Lite)** and implements a **Random Forest Classifier** for multi-class machine failure prediction.

---

## 🎯 Objectives
- Predict machine failures using sensor data.
- Analyze industrial machinery data through Exploratory Data Analysis (EDA).
- Build and evaluate a machine learning classification model.
- Support predictive maintenance to reduce unexpected equipment breakdowns.

---

## 🛠️ Technologies Used
- Python
- IBM Watson Studio
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

---

## 📂 Dataset
**AI4I 2020 Predictive Maintenance Dataset**

The dataset contains industrial machine sensor readings including:
- Air Temperature
- Process Temperature
- Rotational Speed
- Torque
- Tool Wear
- Machine Type

Target:
- No Failure
- Heat Dissipation Failure
- Power Failure
- Overstrain Failure
- Tool Wear Failure
- Random Failures

---

## 📊 Exploratory Data Analysis
EDA was performed to:
- Understand feature distributions.
- Analyze failure type distribution.
- Compare sensor readings for normal and failed machines.
- Identify class imbalance.

---

## 🤖 Machine Learning Model
**Algorithm Used:** Random Forest Classifier

### Train-Test Split
- Training Data: 80%
- Testing Data: 20%

---

## 📈 Model Performance

**Accuracy:** **98.05%**

Evaluation Metrics:
- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix

---

## 💡 Key Features
- Predicts machine failures using industrial sensor data.
- Supports predictive maintenance strategies.
- Helps reduce equipment downtime.
- Enables data-driven maintenance decisions.

---

## 🚀 Future Scope
- Integrate real-time IoT sensor data.
- Improve prediction for rare failure classes using advanced balancing techniques.
- Deploy as a cloud-based predictive maintenance application.
- Develop an interactive monitoring dashboard.

---

## 📁 Repository Contents
- Predictive_Maintenance_Project.ipynb
- predictive_maintenance.csv
- Project Presentation (.pptx)
- Problem Statement PDF
- README.md
