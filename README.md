# 🧠 MindPulse: Student Mental Health Analytics

MindPulse is a Machine Learning-powered web application that predicts a student's **Mental Health Score** based on social media usage, study habits, sleep patterns, physical activity, and stress level.

The application uses a trained **Random Forest Regression** model and is deployed using **FastAPI** with a modern and responsive web interface.

> **Disclaimer:** This project is developed for educational purposes only and is not intended to provide medical or clinical advice.

---

## 🚀 Features

- Predict Student Mental Health Score
- Responsive Web Interface
- FastAPI REST API
- Machine Learning Regression Model
- Automated Data Preprocessing Pipeline
- Input Validation using Pydantic
- Interactive API Documentation (Swagger UI)

---

## 🛠️ Tech Stack

### Backend
- FastAPI
- Uvicorn

### Machine Learning
- Scikit-learn
- Pandas
- NumPy
- Joblib

### Frontend
- HTML5
- CSS3
- JavaScript

---

## 📊 Dataset

**Dataset:** Student Social Media and Mental Health Impact

### Input Features

- Age
- Gender
- Country
- Academic Level
- Most Used Platform
- Purpose of Social Media Usage
- Average Daily Usage Hours
- Daily Phone Unlocks
- Study Hours
- Physical Activity Hours
- Sleep Hours Per Night
- Stress Level

### Output

- Mental Health Score

---

## 🤖 Machine Learning Workflow

```text
Dataset
   │
   ▼
Data Cleaning
   │
   ▼
Feature Engineering
   │
   ▼
Encoding & Scaling
   │
   ▼
Train-Test Split
   │
   ▼
Pipeline
   │
   ▼
Random Forest Regressor
   │
   ▼
Hyperparameter Tuning
   │
   ▼
Prediction
```

---

## 📂 Project Structure

```text
MindPulse/
│
├── static/
│   ├── style.css
│   └── script.js
│
├── templates/
│   └── index.html
│
├── main.py
├── Mental_Health_Model.pkl
├── requirements.txt
├── README.md
└── Student Social Media And Mental Health Impact.csv
```

---

## ⚙️ Installation

Clone the repository

```bash
git clone https://github.com/your-username/MindPulse.git
```

Navigate to the project directory

```bash
cd MindPulse
```

Install dependencies

```bash
pip install -r requirements.txt
```

Run the application

```bash
uvicorn main:app --reload
```

---

## 🌐 Usage

Open your browser and visit:

```
http://127.0.0.1:8000
```

Interactive API documentation:

```
http://127.0.0.1:8000/docs
```

---

## 📈 Model Evaluation

The model was evaluated using:

- R² Score
- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)

---

## 🎯 Learning Outcomes

- Machine Learning Regression
- Data Preprocessing
- Feature Engineering
- Model Evaluation
- Hyperparameter Tuning
- FastAPI Development
- REST API Development
- Frontend & Backend Integration
- Model Deployment

---

## 👨‍💻 Author

**Gyanendra Gupta**

GitHub: https://github.com/Gyanendra-Gupta

---

⭐ If you found this project helpful, consider giving it a **Star** on GitHub.
