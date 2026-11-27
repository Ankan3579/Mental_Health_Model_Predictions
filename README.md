# 📱 Signal/Check — Student Digital Wellbeing & Mental Health Prediction System

An end-to-end Machine Learning web application that analyzes student digital habits, lifestyle vitals, and academic stressors to predict a personalized **Mental Health Wellbeing Score** (0–10 scale). The system visualizes the predicted score as a dynamic battery charge level with actionable wellbeing insights.

---

## 📑 Table of Contents
1. [Project Overview](#project-overview)
2. [Key Features](#key-features)
3. [System Architecture](#system-architecture)
4. [Dataset & Features](#dataset--features)
5. [Machine Learning Pipeline](#machine-learning-pipeline)
   - [Data Cleaning & Outlier Analysis](#data-cleaning--outlier-analysis)
   - [Feature Engineering & Preprocessing](#feature-engineering--preprocessing)
   - [Model Selection & Evaluation](#model-selection--evaluation)
   - [Hyperparameter Tuning](#hyperparameter-tuning)
6. [API Specification (FastAPI)](#api-specification-fastapi)
7. [Frontend Interface (Signal/Check)](#frontend-interface-signalcheck)
8. [Project Structure](#project-structure)
9. [Installation & Setup](#installation--setup)
10. [Deployment](#deployment)

---

## 🔍 Project Overview

The objective of this project is to model the relationship between digital consumption habits (screen time, phone unlocks, primary platforms), physical health factors (sleep, physical exercise), and mental health scores among students.

The complete workflow encompasses:
- Exploratory Data Analysis (EDA) on a 5,000-student dataset.
- Feature engineering and sklearn `ColumnTransformer` pipelines.
- Model training, comparison (Linear Regression vs. Random Forest), and tuning.
- REST API deployment using **FastAPI** with Pydantic validation.
- Responsive, interactive client interface styled as a digital device battery gauge.

---

## ✨ Key Features

- **Automated Skewness & Encoding Pipelines**: Seamlessly handles non-normal numeric columns (log transform), ordinal features (stress level), and high-cardinality geographic data.
- **Trained Regressor**: Random Forest Regressor tuned via `RandomizedSearchCV` achieving an $R^2 \approx 0.876$ on unseen test data.
- **RESTful Prediction API**: High-performance FastAPI server with strict schema validation and CORS support.
- **Battery-Gauge UI**: A clean, accessible frontend that maps the predicted mental health score to a visual charge meter (Critical, Middling, Strong) with contextual lifestyle chips.

---

## 🏗️ System Architecture

```
+-------------------------------------------------------------+
|                      Client Frontend                        |
|  - index.html (Responsive Dashboard)                        |
|  - style.css (Dark Mode / Battery Indicator Styling)        |
|  - script.js (Form Handling, API Ping, Dynamic DOM Updates) |
+------------------------------+------------------------------+
                               |
                               | HTTP POST /predict (JSON)
                               v
+-------------------------------------------------------------+
|                    FastAPI Backend (main.py)                |
|  - Pydantic Validation (StudentData, PredictionResponse)    |
|  - Feature Grouping (Country -> Top 10 + 'Other')           |
+------------------------------+------------------------------+
                               |
                               | DataFrame Transformation
                               v
+-------------------------------------------------------------+
|          Scikit-Learn Pipeline (mental_health_model.pkl)    |
|  - Preprocessing: ColumnTransformer                         |
|      * Skewed numeric: log1p + StandardScaler               |
|      * Plain numeric: StandardScaler                        |
|      * Ordinal: OrdinalEncoder                              |
|      * Nominal: OneHotEncoder(handle_unknown='ignore')      |
|  - Estimator: Tuned RandomForestRegressor                   |
+-------------------------------------------------------------+
```

---

## 📊 Dataset & Features

- **Source File**: `Student Social Media And Mental Health Impact.csv`
- **Total Records**: 5,000 entries
- **Target Variable**: `Mental_Health_Score` (Continuous: 0 to 10 scale)

### Feature Attributes:
| Feature Name | Type | Description / Range |
| :--- | :--- | :--- |
| `Age` | Integer | Student age (7 to 100) |
| `Gender` | Categorical | `Male`, `Female` |
| `Country` | Categorical | High cardinality country list |
| `Academic_Level` | Categorical | `High School`, `Undergraduate`, `Graduate` |
| `Most_Used_Platform`| Categorical | Primary social media platform (12 platforms) |
| `Purpose_Of_Use` | Categorical | `Education`, `Entertainment`, `Networking`, `News` |
| `Avg_Daily_Usage_Hours`| Float | Daily screen time on social media (0–24 hrs) |
| `Daily_Unlocks` | Integer | Number of smartphone screen unlocks per day |
| `Study_Hours` | Float | Dedicated study time per day (0–24 hrs) |
| `Physical_Activity_Hours`| Float | Physical exercise time per day (0–24 hrs) |
| `Sleep_Hours_Per_Night`| Float | Nightly sleep duration (0–24 hrs) |
| `Stress_Level` | Ordinal | Self-reported stress: `Low`, `Medium`, `High`, `Very High` |

---

## ⚙️ Machine Learning Pipeline

### 1. Data Cleaning & Outlier Analysis
- Checked for null values (clean dataset, 0 missing entries).
- Outliers analyzed using Interquartile Range (IQR = $Q_3 - Q_1$).
- High right-skewness identified on `Study_Hours`.

### 2. Feature Engineering & Preprocessing
To prevent high-cardinality one-hot explosion, countries outside the top 10 frequencies are grouped into `'Other'`:
$$\text{Top Countries: } [\text{India}, \text{USA}, \text{Canada}, \text{Australia}, \text{UK}, \text{Germany}, \text{Mexico}, \text{Turkey}, \text{France}, \text{Other}]$$

Transformations combined into a unified `ColumnTransformer`:
- **Skewed Pipeline (`Study_Hours`)**: `FunctionTransformer(np.log1p)` $\rightarrow$ `StandardScaler()`
- **Numeric Pipeline (`Age`, `Avg_Daily_Usage_Hours`, `Daily_Unlocks`, `Physical_Activity_Hours`, `Sleep_Hours_Per_Night`)**: `StandardScaler()`
- **Ordinal Pipeline (`Stress_Level`)**: `OrdinalEncoder(categories=[['Low', 'Medium', 'High', 'Very High']])`
- **Categorical Pipeline (`Gender`, `Academic_Level`, `Most_Used_Platform`, `Purpose_Of_Use`, `Grouped_columns`)**: `OneHotEncoder(handle_unknown='ignore')`

### 3. Model Comparison & Metrics

| Model | Training $R^2$ | Testing $R^2$ | Observation |
| :--- | :---: | :---: | :--- |
| **Linear Regression** | `0.7256` | `0.7428` | Good baseline, slightly underfits non-linear interactions |
| **Random Forest (Default)** | `0.9827` | `0.8902` | High predictive power, evident overfitting to training set |
| **Random Forest (Tuned)** | `0.9240` | **`0.8759`** | Best generalization balance, lower variance |

### 4. Hyperparameter Tuning
Optimized using `RandomizedSearchCV` with 5-fold cross-validation:
```python
param_grid = {
    'random forest__n_estimators': [100, 200, 300],
    'random forest__max_depth': [5, 10, 15],
    'random forest__min_samples_split': [2, 5, 10],
    'random forest__min_samples_leaf': [1, 2, 4]
}
```
**Optimal Parameters Selected**:
- `n_estimators`: `300`
- `max_depth`: `15`
- `min_samples_split`: `5`
- `min_samples_leaf`: `2`

---

## 🔌 API Specification (FastAPI)

### Health Check / Root
- **Method**: `GET /`
- **Response**: `200 OK`

### Predict Endpoint
- **Method**: `POST /predict`
- **Content-Type**: `application/json`

#### Request Body Example:
```json
{
  "Age": 21,
  "Gender": "male",
  "Country": "India",
  "Academic_Level": "Undergraduate",
  "most_Used_Platform": "Instagram",
  "Purpose_Of_Use": "Entertainment",
  "Avg_Daily_Usage_Hours": 5.5,
  "Daily_Unlocks": 85,
  "Study_Hours": 4.0,
  "Physical_Activity_Hours": 1.5,
  "Sleep_Hours_Per_Night": 6.5,
  "Stress_Level": "Medium"
}
```

#### Response Body Example:
```json
{
  "predicted_mental_health_score": 6.84
}
```

---

## 💻 Frontend Interface (Signal/Check)

The frontend is built with vanilla HTML5, CSS3, and modern JavaScript:
- **Header**: Live digital clock with active backend connection polling (`model · linked`).
- **Form Intake**: Interactive inputs covering demographic vitals, digital unlock counts, and sleep habits.
- **Battery Visualization**:
  - `0% - 35%`: **Critical / Low Charge** (Red/Orange gradient) — prompts supportive intervention.
  - `36% - 65%`: **Middling Charge** (Yellow/Gold gradient) — flags habits requiring attention.
  - `66% - 100%`: **Strong / Healthy Charge** (Mint/Emerald gradient) — confirms balanced routine.
- **Contextual Chips**: Dynamic pills highlighting screen load, sleep duration, and stress status.

---

## 📁 Project Structure

```
ML_project/
├── .venv/                                   # Python virtual environment
├── index.html                               # Frontend dashboard template
├── style.css                                # Styling, typography, and battery UI
├── script.js                                # Frontend logic and API integration
├── main.py                                  # FastAPI application and prediction endpoint
├── ML_Project.ipynb                         # Exploratory analysis, training & tuning notebook
├── mental_health_model.pkl                  # Serialized Scikit-Learn pipeline
├── requirements.txt                         # Python dependencies
├── Student Social Media And Mental Health Impact.csv # Dataset (5,000 samples)
└── README.md                                # Project documentation
```

---

## 🚀 Installation & Setup

### Prerequisites
- Python 3.10 to 3.13
- Node or a local HTTP static server (e.g., Live Server or Python's `http.server`)

### 1. Clone & Set Up Virtual Environment
```bash
# Clone the repository
git clone <your-repo-url>
cd ML_project

# Create a virtual environment
python -m venv .venv

# Activate the virtual environment
# Windows (PowerShell):
.\.venv\Scripts\Activate.ps1
# Linux/macOS:
source .venv/bin/activate
```

### 2. Install Dependencies
```bash
pip install -r requirements.txt
```
> **Note**: Ensure `scikit-learn==1.6.1` is installed to match the unpickling structure of `mental_health_model.pkl`.

### 3. Run the Backend Server
```bash
uvicorn main:app --reload --host 127.0.0.1 --port 8000
```
Interactive Swagger API documentation will be available at: [http://127.0.0.1:8000/docs](http://127.0.0.1:8000/docs)

### 4. Run the Frontend Client
In `script.js`, set the `API_URL` to point to your local server:
```javascript
const API_URL = "http://127.0.0.1:8000/predict";
```
Then serve `index.html` using any local server:
```bash
python -m http.server 5500
```
Open [http://127.0.0.1:5500](http://127.0.0.1:5500) in your browser.

---

## 🌐 Deployment

- **Backend Hosting**: Hosted on **Render** at `https://mental-health-model-predictions-6.onrender.com`
- **Frontend Hosting**: Can be hosted on Vercel, Netlify, or GitHub Pages.
