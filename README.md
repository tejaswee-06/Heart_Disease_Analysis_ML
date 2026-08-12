# ❤️ Heart Disease Prediction

A machine learning web application that predicts the **risk of heart disease** based on clinical and physiological parameters.

The project uses a **K-Nearest Neighbors (KNN)** classification model and provides an interactive **Streamlit** interface where users can enter patient parameters and receive a risk prediction.

> **Disclaimer:** This project is intended for educational and demonstration purposes only. It is not a medical diagnostic tool.

---

## 🚀 Features

* Interactive web interface built with **Streamlit**
* Machine learning-based heart disease risk prediction
* KNN classification model
* Feature scaling using **StandardScaler**
* Categorical feature encoding
* Pre-trained model and preprocessing objects saved using **Joblib**
* User-friendly input controls including sliders and dropdowns
* Instant prediction through the web interface
* Risk result displayed directly in the application

---

## 🧠 Machine Learning Pipeline

The application follows this workflow:

```text
Patient Input
      ↓
Data Preprocessing
      ↓
Feature Encoding
      ↓
Feature Scaling
      ↓
Trained KNN Model
      ↓
Prediction
      ↓
Heart Disease Risk
```

### Model

**K-Nearest Neighbors (KNN)** is used as the classification algorithm.

The model compares the input patient data with nearby observations in the training dataset and determines the predicted class based on the neighboring samples.

### Preprocessing

The application uses saved preprocessing objects to ensure that the input data follows the same format used during model training.

* Feature scaling
* Column ordering
* Categorical encoding
* Model serialization using Joblib

---

## 📊 Input Features

The application takes the following parameters:

| Feature                 | Description                                   |
| ----------------------- | --------------------------------------------- |
| Age                     | Patient age                                   |
| Sex                     | Patient sex                                   |
| Chest Pain Type         | Type of chest pain                            |
| Resting Blood Pressure  | Resting blood pressure in mm Hg               |
| Cholesterol             | Serum cholesterol in mg/dL                    |
| Fasting Blood Sugar     | Whether fasting blood sugar exceeds 120 mg/dL |
| Resting ECG             | Resting electrocardiographic result           |
| Max Heart Rate          | Maximum heart rate achieved                   |
| Exercise-Induced Angina | Exercise-induced angina indicator             |
| Oldpeak                 | ST depression induced by exercise             |
| ST Slope                | Slope of the peak exercise ST segment         |

---

## 🖥️ Application

The Streamlit application provides an interactive form where users can enter the required parameters.

Example workflow:

```text
Enter Patient Details
        ↓
Click "Predict"
        ↓
KNN Model Processes Input
        ↓
Display Risk Prediction
```

The application can return results such as:

**⚠️ High Risk of Heart Disease**

or the corresponding low-risk prediction.

---

## 📂 Project Structure

```text
HEART-DISEASE/
│
├── app.py
├── heart.csv
│
├── EDA.ipynb
│
├── KNN_heart_model.pkl
├── KNN_heart.pkl
│
├── heart_scaler.pkl
├── scaler.pkl
│
├── heart_columns.pkl
├── columns.pkl
│
└── README.md
```

### Important Files

**`app.py`**
Streamlit application responsible for the user interface and prediction pipeline.

**`heart.csv`**
Dataset used for training and analysis.

**`EDA.ipynb`**
Exploratory Data Analysis and dataset investigation.

**`KNN_heart_model.pkl`**
Saved trained KNN model.

**`heart_scaler.pkl`**
Saved feature scaler used during preprocessing.

**`heart_columns.pkl`**
Saved feature-column structure used to maintain consistent model input.

---

## 🛠️ Technologies Used

* **Python**
* **Pandas**
* **NumPy**
* **Scikit-learn**
* **Joblib**
* **Streamlit**
* **Jupyter Notebook**

---

## ⚙️ Installation

Clone the repository:

```bash
git clone https://github.com/tejaswee-06/HEART-DISEASE.git
cd HEART-DISEASE
```

Install the required dependencies:

```bash
pip install streamlit pandas numpy scikit-learn joblib
```

---

## ▶️ Run the Application

Start the Streamlit application using:

```bash
streamlit run app.py
```

The application will open in your browser at:

```text
http://localhost:8501
```

---

## 🔬 Exploratory Data Analysis

The `EDA.ipynb` notebook contains the exploratory analysis of the heart disease dataset, including:

* Dataset inspection
* Feature analysis
* Data preprocessing
* Distribution analysis
* Relationship between features
* Preparation of data for machine learning

---

## 🎯 Learning Objectives

This project was developed to gain practical experience with:

* End-to-end machine learning workflows
* Classification algorithms
* KNN
* Feature preprocessing
* Model serialization
* Exploratory Data Analysis
* Building ML applications with Streamlit
* Integrating a trained ML model into a web interface

---

## 👨‍💻 Author

**Tejaswee Rajput**

Electronics & Telecommunication Engineering
Thadomal Shahani Engineering College, Mumbai

---

⭐ If you found this project useful, consider starring the repository!
