# mlproject-1 — Student Performance Prediction

An end-to-end Machine Learning project that predicts student math performance based on demographic and academic inputs, served through a Flask web application.

## Project Structure

- `application.py` — Flask entry point (`/` home page and `/predictdata` prediction form/endpoint on port `5000`)
- `src/` — Modular ML source code (`components/`, `pipeline/`, `exception.py`, `logger.py`, `utils.py`)
- `notebook/` — Exploratory Data Analysis (`EDA_Student_Performance.ipynb`) and model training (`Model_training.ipynb`) notebooks
- `artifacts/` — Saved dataset splits (`data.csv`, `train.csv`, `test.csv`) and serialized artifacts (`model.pkl`, `proprocessor.pkl`)
- `templates/` — HTML templates (`index.html`, `home.html`)
- `requirements.txt` & `setup.py` — Python dependencies and editable package setup

## Local Setup & Run

```bash
cd mlproject-1
pip install -r requirements.txt
python application.py
```

Once running, open:
- Home: `http://127.0.0.1:5000/`
- Prediction Form: `http://127.0.0.1:5000/predictdata`
