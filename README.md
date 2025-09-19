# Titanic-Survival-Prediction
A web application that predicts whether a Titanic passenger would survive, utilizing machine learning, Flask, and a responsive frontend interface.

---

## 🧠 Features

- Predictive model with **95% accuracy** using logistic regression.  
- Interactive interface powered by **AJAX** for instantaneous predictions without reloading the page.  
- Mobile-first design ensuring the UI adapts well across devices.  
- Pipeline for data preprocessing to match the input format required by the ML model.

---

## 🛠️ Technologies Used

| Component         | Technology / Library                     |
|------------------|--------------------------------------------|
| Backend          | Flask, Python                             |
| Machine Learning | scikit-learn (Logistic Regression)        |
| Frontend         | HTML, CSS, JavaScript, AJAX               |
| Model Persistence| pickle (`.pkl` file)                       |
| Deployment       | (if deployed) Heroku / AWS / etc.         |

---

## 🚀 Getting Started

### Prerequisites

Make sure you have:

- Python 3.8+  
- pip (Python package manager)  
- (Optional) Virtual environment tools (venv, virtualenv)

### Installation Steps

1. Clone the repository  
   ```bash
   git clone https://github.com/maaz-Tech/Titanic-Survival-Prediction.git
   cd Titanic-Survival-Prediction


### Directory Structure
Titanic-Survival-Prediction/
├── app.py
├── templates/
│   ├── index.html
│   └── result.html  (if applicable)
├── logistic_regression_model.pkl
├── requirements.txt
├── Procfile        # if deploying to Heroku
└── README.md

