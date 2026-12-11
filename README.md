# Autonomous Driving Perception

## Overview
Uses simulated sensor readings, not camera or LiDAR data. Not for real vehicles.

The project generates 2,000 synthetic records and predicts `brake_required` (classification). Scores show how well models recover simulated patterns, not real-world performance.

## Features
- Inputs: obstacle_distance_m, speed_kmh, closing_speed, visibility_m
- Engineered features: `time_to_collision = obstacle_distance_m/(closing_speed+1)`, `speed_per_visibility = speed_kmh/visibility_m`
- Compares Logistic Regression, Random Forest, Extra Trees and Gradient Boosting
- Picks the best model by 3-fold cross-validated ROC-AUC, then reports held-out test scores
- Saves a leaderboard, results CSV, charts and the best model to `outputs/`
- Streamlit dashboard with prediction form, analytics and CSV download

## Project structure
```
Autonomous-Driving-Perception/
├── README.md
├── app.py
├── main.py
├── requirements.txt
├── LICENSE
├── .gitignore
├── outputs/.gitkeep
└── src/
    ├── __init__.py
    ├── generate_data.py
    ├── data_loader.py
    └── model.py
```

## Run
Requires Python 3.10 or newer.
```bash
python -m venv .venv
source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python -m src.generate_data
python main.py
streamlit run app.py
```

## Tech stack
Python, pandas, NumPy, scikit-learn, Matplotlib, Streamlit, joblib

## Author
Divytosh Upadhyay, [GitHub](https://github.com/Divya-techie-cmd)
