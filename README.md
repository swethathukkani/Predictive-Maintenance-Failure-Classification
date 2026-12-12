**[Live demo](https://predictive-maintenance-demo.onrender.com)** — enter machine readings, get the failure probability, the recommendation at both thresholds, and a per-prediction SHAP explanation. *(Render free tier — first load can take ~30–60s to wake up.)*

Predicts machine failure on a real industrial predictive-maintenance benchmark dataset, then answers the question that actually matters operationally: not "what's the most accurate model?" but "at what threshold does flagging a machine for inspection actually save money, given that a missed failure and a false alarm cost very different amounts?"

Stack: Python, pandas, scikit-learn, XGBoost, SHAP, Matplotlib.