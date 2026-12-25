<div align="center">

# Mental Health Signal

### A machine-learning powered student wellness score predictor

A lightweight web application that estimates a student's mental health score from their digital habits, academic routine, lifestyle, and perceived stress.

[![Python](https://img.shields.io/badge/Python-3.10%2B-blue?logo=python)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/API-FastAPI-009688?logo=fastapi)](https://fastapi.tiangolo.com/)
[![Scikit--learn](https://img.shields.io/badge/ML-Scikit--learn-F7931E?logo=scikitlearn)](https://scikit-learn.org/)

</div>

---

## Overview

**Mental Health Signal** is an end-to-end machine learning project that predicts a continuous mental health score using information about a student's everyday routine.

Users enter profile information and details such as average daily social media usage, phone unlock frequency, study hours, physical activity, sleep duration, and perceived stress. The frontend sends this information to a FastAPI backend, which validates the input and passes it to a pre-trained machine learning pipeline. The predicted score is then displayed in the interface.

The project is intended for **educational and informational purposes only**. It is not a medical tool, clinical assessment, or substitute for professional mental healthcare.

## Application Preview

![Mental Health Signal application screenshot](images/mental-health-signal.webp)

## Features

- **Lifestyle-based prediction:** Estimates a mental health score using digital habits, study routine, sleep, physical activity, and stress.
- **Interactive web interface:** Collects user details through a structured form.
- **Input validation:** Validates required fields and numeric ranges in the frontend and backend.
- **REST API:** Uses FastAPI to receive prediction requests and return JSON responses.
- **Pre-trained ML pipeline:** Loads the serialized Scikit-learn pipeline using Joblib.
- **Visual score feedback:** Presents the predicted score on a 0–10 scale with a gauge and explanatory label.
- **Responsive design:** Clean interface designed for desktop and smaller screens.

## How It Works

```text
User fills in the form
        |
        v
Frontend validation (HTML + JavaScript)
        |
        v
POST /predict
        |
        v
FastAPI + Pydantic input validation
        |
        v
Pre-trained Scikit-learn pipeline
        |
        v
Predicted mental health score
        |
        v
Frontend displays the result
```

## Input Features

The application collects the following information:

| Category | Inputs |
|---|---|
| Profile | Age, gender, country |
| Academic & digital habits | Academic level, most-used platform, primary purpose, average daily usage hours, daily phone unlocks |
| Lifestyle & stress | Study hours, physical activity hours, sleep hours per night, perceived stress level |

The prediction endpoint accepts the categories and numeric ranges defined by the `StudentData` Pydantic model in `main.py`.

## Machine Learning

The model development workflow is documented in [`ML_Project.ipynb`](ML_Project.ipynb).

### Dataset

The notebook uses `Student Social Media And Mental Health Impact.csv`, containing **5,000 student records**. The target variable is `Mental_Health_Score`, making this a regression task.

### Model development workflow

1. Load the dataset and inspect its structure.
2. Perform exploratory data analysis and visualize relevant patterns.
3. Prepare numerical and categorical features.
4. Build preprocessing and regression pipelines.
5. Compare Linear Regression and Random Forest models.
6. Tune Random Forest hyperparameters using `RandomizedSearchCV` with 5-fold cross-validation.
7. Evaluate the model using R², MAE, and RMSE.
8. Save the fitted preprocessing-and-model pipeline as `Mental_Health_Model.pkl`.

### Reported evaluation

The notebook reports the following test-set results:

| Model | R² | MAE | RMSE |
|---|---:|---:|---:|
| Linear Regression | 0.7398 | 0.5362 | 0.6760 |
| Random Forest (default) | 0.8780 | 0.3465 | 0.4629 |
| Random Forest (tuned) | 0.8652 | 0.3687 | 0.4865 |

These are the results recorded in the notebook; they are not a guarantee of performance on new or real-world populations.

## Tech Stack

| Area | Technologies |
|---|---|
| Programming language | Python |
| Data handling | Pandas, NumPy |
| Data visualization / EDA | Matplotlib, Seaborn |
| Machine learning | Scikit-learn |
| Model serialization | Joblib |
| Backend | FastAPI, Pydantic |
| ASGI server | Uvicorn |
| Frontend | HTML, CSS, JavaScript |

## Project Structure

```text
Mental-Health-Score/
│
├── images/
│   └── mental-health-signal.webp
│
├── ML_Project.ipynb
├── ML Project.html
├── Student Social Media And Mental Health Impact.csv
├── Mental_Health_Model.pkl
├── main.py
├── index.html
├── style.css
├── script.js
├── requirements.txt
└── README.md
```

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/SIDDHARTH279/Mental-Health-Score.git
cd Mental-Health-Score
```

### 2. Create and activate a virtual environment

```bash
python -m venv venv
```

**Windows PowerShell**
```powershell
.\venv\Scripts\Activate.ps1
```

**macOS / Linux**
```bash
source venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Start the FastAPI backend

Make sure `Mental_Health_Model.pkl` is in the project root, then run:

```bash
uvicorn main:app --reload
```

The API will be available at:

- API base URL: `http://127.0.0.1:8000`
- Interactive API documentation: `http://127.0.0.1:8000/docs`

### 5. Open the frontend

In a second terminal, from the project root, run:

```bash
python -m http.server 5500
```

Open `http://127.0.0.1:5500` in your browser.

The frontend JavaScript currently points to the deployed API URL. To use your local backend, update the `API_BASE` constant near the top of `script.js`:

```javascript
const API_BASE = "http://127.0.0.1:8000";
```

If you deploy the backend elsewhere, set `API_BASE` to that backend's base URL.

## API Reference

### `GET /`

A simple endpoint that returns a welcome response.

### `POST /predict`

Accepts student profile, digital habits, lifestyle, and stress information. Returns the predicted score.

**Example request**

```json
{
  "age": 21,
  "gender": "Male",
  "country": "India",
  "academic_level": "Undergraduate",
  "most_used_platform": "Instagram",
  "purpose_of_use": "Education",
  "avg_daily_usage_hours": 3.5,
  "daily_unlocks": 45,
  "study_hours": 4,
  "physical_activity_hours": 1,
  "sleep_hours_per_night": 7,
  "stress_level": "Medium"
}
```

**Example response**

```json
{
  "predicted_mental_health_score": 7.25
}
```

The response value above is an illustrative example, not a fixed output.

## Important Note

This application produces a model-based estimate from the patterns represented in its training dataset. A predicted score does **not** diagnose, measure, or establish a person's mental health condition. Individual experiences are complex, and the model may not generalize to every person or population. If you are struggling, consider speaking with a qualified mental health professional or someone you trust.

## Future Improvements

- Add automated tests for API validation and prediction responses.
- Add model versioning and reproducible training metadata.
- Improve monitoring and error handling for deployed API requests.
- Evaluate fairness and model performance across demographic groups.
- Add clearer explanations of the factors associated with a prediction.
- Expand accessibility and mobile usability.

## Author

**Siddharth Tyagi**

- GitHub: [@SIDDHARTH279](https://github.com/SIDDHARTH279/Mental-Health-Score)
- Live Project: [Mental Health Score](https://mental-health-score-1-qjyi.onrender.com/)

---

<div align="center">

Made as a machine learning project for educational purposes.

</div>
