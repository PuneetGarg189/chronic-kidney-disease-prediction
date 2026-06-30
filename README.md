# 🩺 Chronic Kidney Disease Prediction System

A Machine Learning-powered web application that predicts the likelihood of **Chronic Kidney Disease (CKD)** using patient clinical parameters. The project combines data preprocessing, machine learning, model evaluation, and an interactive Streamlit dashboard for real-time predictions.

---

## 🚀 Features

- 🩺 Predict Chronic Kidney Disease using Machine Learning
- 📊 Interactive Streamlit dashboard
- 📈 Exploratory Data Analysis (EDA)
- 🧹 Data preprocessing and feature engineering
- 🤖 Multiple ML models trained and evaluated
- 🏆 Random Forest selected as the best-performing model
- ⚡ Real-time disease prediction
- 📱 Clean and intuitive user interface

---

## 🛠️ Tech Stack

| Category | Technologies |
|----------|--------------|
| Language | Python |
| Machine Learning | Scikit-learn |
| Data Processing | Pandas, NumPy |
| Visualization | Matplotlib, Seaborn |
| Web Framework | Streamlit |

---

# 📂 Project Structure

```text
chronic-kidney-disease-prediction/
│
├── app.py
├── model_training.py
├── test.py
├── requirements.txt
├── README.md
├── .gitignore
│
├── data/
│   ├── ckd_cleaned.csv
│   └── ckd_data.csv
│
├── models/
│
├── pages/
│   ├── 1_Data_Analysis.py
│   ├── 2_Results.py
│   └── 3_Project_Info.py
│
└── screenshots/
    ├── dashboard.png
    ├── dataAnalysis1.png
    ├── dataAnalysis2.png
    ├── dataAnalysis3.png
    └── model-performance.png
```

---

# ⚙️ Installation

Clone the repository

```bash
git clone https://github.com/PuneetGarg189/chronic-kidney-disease-prediction.git
```

Move into the project

```bash
cd chronic-kidney-disease-prediction
```

Install dependencies

```bash
pip install -r requirements.txt
```

Run the application

```bash
streamlit run app.py
```

---

# 📊 Workflow

```text
Clinical Dataset
        │
        ▼
Data Cleaning
        │
        ▼
Feature Engineering
        │
        ▼
Train/Test Split
        │
        ▼
Model Training
        │
        ▼
Model Evaluation
        │
        ▼
Best Model Selection
        │
        ▼
Streamlit Dashboard
        │
        ▼
Real-Time CKD Prediction
```

---

# 📋 Dataset

The project uses a Chronic Kidney Disease dataset containing important clinical parameters including:

- Age
- Blood Pressure
- Specific Gravity
- Albumin
- Sugar
- Blood Glucose Random
- Blood Urea
- Serum Creatinine
- Sodium
- Potassium
- Hemoglobin
- Packed Cell Volume
- White Blood Cell Count
- Red Blood Cell Count
- Hypertension
- Diabetes Mellitus
- Appetite
- Pedal Edema
- Anemia

---

# 📈 Model Performance

After evaluating multiple machine learning algorithms, **Random Forest** achieved the best performance and was selected as the final model.

| Metric | Score |
|---------|------:|
| **Accuracy** | **98.75%** |
| **ROC-AUC Score** | **0.9995** |
| **F1 Score** | **0.99** |

### Why Random Forest?

- Handles complex non-linear relationships effectively.
- Robust against overfitting.
- Performs well on medical datasets.
- Supports class weighting for imbalanced data.
- Provides highly reliable CKD predictions.

---

# 📷 Application Screenshots

## Dashboard

<p align="center">
<img src="screenshots/dashboard.png" width="900">
</p>

---

## Data Analysis

<p align="center">
<img src="screenshots/dataAnalysis1.png" width="900">
</p>

<p align="center">
<img src="screenshots/dataAnalysis2.png" width="900">
</p>

<p align="center">
<img src="screenshots/dataAnalysis3.png" width="900">
</p>

---

## Model Performance

<p align="center">
<img src="screenshots/model-performance.png" width="900">
</p>

---

# 🔮 Future Improvements

- Deploy using Streamlit Community Cloud
- Hyperparameter Optimization
- Explainable AI using SHAP
- Docker Support
- CI/CD with GitHub Actions
- User Authentication
- Electronic Health Record (EHR) Integration

---

# 🤝 Contributing

Contributions are welcome!

1. Fork the repository.
2. Create a new feature branch.
3. Commit your changes.
4. Push the branch.
5. Open a Pull Request.

---

# 📄 License

This project is licensed under the MIT License.

---

# 👨‍💻 Author

### Puneet Garg

Computer Science Engineering Student

GitHub: https://github.com/PuneetGarg189

LinkedIn: https://linkedin.com/in/puneet-garg-a01485332/

---

⭐ If you found this project useful, consider giving it a star!