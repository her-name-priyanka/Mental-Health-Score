# Mental-Health-Score

A machine learning web app that predicts a student's mental health score from social media use, study and lifestyle habits.

**Live demo:** https://mental-health-score-1-xqr8.onrender.com

> ⚠️ This is a learning project, not a clinical assessment.

## ✨ Features
- Predicts a mental health score from student inputs
- Web form for entering habits and viewing the result
- REST API built with FastAPI, with input validation using Pydantic

## 📊 Dataset
- File: `Student Social Media And Mental Health Impact.csv`
- 5,000 records and 13 columns
- Target: `Mental_Health_Score`

## ⚙️ Workflow
1. Exploratory data analysis
2. Data cleaning (removed duplicates, fixed negative activity hours)
3. Feature engineering (grouped 111 countries into 11 categories)
4. Preprocessing with `ColumnTransformer` and `Pipeline`
5. Model training, comparison and hyperparameter tuning
6. Deployment on Render

## 📈 Results (test set)

| Model | R² | MAE | RMSE |
|---|---|---|---|
| Linear Regression | 0.740 | 0.536 | 0.676 |
| **Random Forest (default, deployed)** | **0.878** | **0.347** | **0.464** |
| Random Forest (tuned) | 0.865 | 0.369 | 0.487 |

## 🛠️ Tech Stack
Python, pandas, NumPy, scikit-learn, Matplotlib, Seaborn, FastAPI, Pydantic, HTML, CSS, JavaScript

## 📁 Project Structure
```
├── ML_Project.ipynb          # Analysis and model training
├── Mental_Health_Model.pkl   # Saved model pipeline
├── main.py                   # FastAPI backend
├── index.html                # Frontend page
├── style.css
├── script.js
├── requirements.txt
└── Student Social Media And Mental Health Impact.csv
```

## 🚀 Run Locally
```bash
git clone https://github.com/her-name-priyanka/Mental-Health-Score.git
cd Mental-Health-Score
pip install -r requirements.txt
uvicorn main:app --port 2200 --reload
```
Then, in `script.js`, set `API_BASE` to `http://127.0.0.1:2200` and open `index.html` in your browser.

## 👩‍💻 Author
**Priyanka**
