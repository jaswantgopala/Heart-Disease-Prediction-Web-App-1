# Heart Disease Risk Predictor 🫀

A machine learning web app that predicts the risk of heart disease based on patient health metrics, built using a K-Nearest Neighbors (KNN) classifier and deployed with Streamlit.

## 🔍 Overview
This project takes in key clinical parameters (age, chest pain type, cholesterol, resting ECG, etc.) and predicts whether a patient is at high or low risk of heart disease.

## 🛠️ Tech Stack
- Python
- scikit-learn (KNN Classifier)
- pandas
- Streamlit (for the web app)
- joblib (for model serialization)

## 📊 Features Used
- Age, Sex, Resting Blood Pressure, Cholesterol
- Fasting Blood Sugar, Resting ECG
- Max Heart Rate, Exercise-Induced Angina
- Oldpeak (ST Depression), ST Slope, Chest Pain Type

## 🚀 How to Run Locally

1. Clone this repository
```bash
git clone https://github.com/your-username/heart-disease-knn-classifier.git
cd heart-disease-knn-classifier
```

2. Install dependencies
```bash
pip install streamlit pandas scikit-learn joblib
```

3. Run the app
```bash
python -m streamlit run app.py
```

## 📁 Files
- `HeartdiseaseFinal.ipynb` — Data exploration, preprocessing, and model training
- `app.py` — Streamlit web application
- `knn_heart_model.pkl` — Trained KNN model
- `heart_scaler.pkl` — Fitted scaler for input normalization
- `heart_columns.pkl` — Expected feature columns for prediction

## 📈 Future Improvements
- Add model performance metrics (accuracy, precision, recall)
- Try other classifiers (Random Forest, XGBoost) for comparison
- Deploy on Streamlit Community Cloud for live demo
