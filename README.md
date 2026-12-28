# aiml-lab

Hands-on AI & Machine Learning projects, supervised learning exercises, and regression models. This repository brings together full-stack ML web applications, an end-to-end modular ML pipeline, and algorithm practice notebooks.

---

## Tech Stack

- **Languages & Notebooks:** Python, JavaScript (React), Jupyter Notebook
- **ML & Data:** `scikit-learn`, `XGBoost`, `CatBoost`, `pandas`, `numpy`, `matplotlib`, `joblib`, `dill`
- **Backend & Web:** `Flask`, `Flask-CORS`, `Gunicorn`
- **Frontend:** `React` (Vite), `Axios`, `Lucide React`, Vanilla CSS
- **Testing:** `pytest`

---

## Repository Structure

```text
aiml-lab/
├── liner regestion/        # Height-to-Weight Prediction full-stack app (Flask + React/Vite)
├── mlproject-1/            # End-to-End Student Performance Prediction ML pipeline & Flask UI
├── Supervised Learning/    # Jupyter notebooks for ML algorithms, clustering & visualization
└── README.md
```

---

## 1. Height-to-Weight Prediction App (`liner regestion/`)

A full-stack Machine Learning web application that predicts **weight (kg)** from **height (cm)** using a trained `scikit-learn` Linear Regression model (`height_weight_model.pk`).

### Architecture Flow

```text
User (React + Vite Frontend)
  ↓  Input: Height (cm)
POST /api/predict
  ↓
Flask REST API (backend/app.py)
  ↓  Loads height_weight_model.pk & runs model.predict([[height]])
JSON Response (Predicted Weight in kg)
  ↓
React Dashboard Display
```

### Key Files
- `liner regestion/generate_model.py` — Script to generate/train the regression model
- `liner regestion/backend/app.py` — Flask REST API server
- `liner regestion/backend/model/height_weight_model.pk` — Serialized Linear Regression model
- `liner regestion/backend/tests/test_api.py` — `pytest` API test suite
- `liner regestion/frontend/src/` — React components (`Header.jsx`, `PredictionForm.jsx`, `PredictionResult.jsx`), `services/api.js`, and `App.jsx`

### How to Run
1. **Start the Backend:**
   ```bash
   cd "liner regestion/backend"
   python -m venv venv
   venv\Scripts\activate        # Windows (use `source venv/bin/activate` on Linux/macOS)
   pip install -r requirements.txt
   python app.py                # Runs at http://localhost:5000
   ```
2. **Start the Frontend** (see [`liner regestion/frontend/README.md`](./liner%20regestion/frontend/README.md) for full frontend scripts):
   ```bash
   cd "liner regestion/frontend"
   npm install
   npm run dev
   ```

More details: [`liner regestion/README.md`](./liner%20regestion/README.md)

---

## 2. Student Performance Prediction (`mlproject-1/`)

An end-to-end Machine Learning project that predicts student math scores from demographic and academic features (`gender`, `race_ethnicity`, `parental_level_of_education`, `lunch`, `test_preparation_course`, `reading_score`, `writing_score`) through a Flask web interface.

### Key Files & Modules
- `mlproject-1/application.py` — Flask server exposing:
  - `GET /` → `templates/index.html`
  - `GET, POST /predictdata` → `templates/home.html` (collects inputs and runs `PredictPipeline`)
- `mlproject-1/src/components/` — Modular pipeline stages:
  - `data_ingestion.py`
  - `data_transformation.py`
  - `model_trainer.py` / `model_training.py`
- `mlproject-1/src/pipeline/` — Orchestration pipelines:
  - `train_pipeline.py`
  - `predict_pipeline.py` (`CustomData`, `PredictPipeline`)
- `mlproject-1/src/` — Shared utilities: `exception.py`, `logger.py`, `utils.py`
- `mlproject-1/notebook/` — `EDA_Student_Performance.ipynb` and `Model_training.ipynb`
- `mlproject-1/artifacts/` — Dataset splits (`data.csv`, `train.csv`, `test.csv`) and serialized artifacts (`model.pkl`, `proprocessor.pkl`)

### How to Run
```bash
cd mlproject-1
pip install -r requirements.txt
python application.py
```
Open in your browser:
- Home: `http://127.0.0.1:5000/`
- Prediction Form: `http://127.0.0.1:5000/predictdata`

More details: [`mlproject-1/README.md`](./mlproject-1/README.md)

---

## 3. Supervised & Unsupervised Learning Notebooks (`Supervised Learning/`)

A collection of Jupyter notebooks practicing core Machine Learning algorithms, clustering, anomaly detection, and plotting using `data.csv`.

### Included Topics
- **Regression & Classification:**
  - `Linear_regresion (1).ipynb`
  - `Decision_Tree.ipynb`
  - `Random_Forest.ipynb`
  - `Support_Vector_Machines.ipynb`
  - `K_Nearest_Neighbour.ipynb`
  - `Naive_Bayes.ipynb` & `Naive_Bayes (1).ipynb`
  - `XGboost.ipynb` & `XGboost (1).ipynb`
- **Clustering, Anomaly Detection & Visualization:**
  - `K_Means_Clustering.ipynb`
  - `Isolation_Forest.ipynb`
  - `matplotlib.ipynb` & `Matplotlib (1).ipynb`
- **Practice Subfolders:**
  - `Supervised learning/` — Additional algorithm practice notebooks and exercises
  - `28 aug 26/` — Session practice notebook (`Untitled11.ipynb`)

More details: [`Supervised Learning/README.md`](./Supervised%20Learning/README.md)

---

## Getting Started

1. Clone the repository:
   ```bash
   git clone https://github.com/Sanjaygl302006/aiml-lab.git
   cd aiml-lab
   ```
2. Ensure Python 3.x (and Node.js for the React frontend in `liner regestion/`) is installed.
3. Navigate into any project folder above and follow its setup instructions.
