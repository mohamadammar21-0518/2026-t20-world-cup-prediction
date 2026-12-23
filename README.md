# 2026 T20 World Cup Predictor

A Python and Streamlit dashboard for estimating match outcomes and simulating the 2026 T20 World Cup. Choose two supported teams and a venue for a single-match estimate, or run the tournament simulation from the bundled fixture CSV.

[Open the Streamlit demo](https://t20-worldcup-predictor.streamlit.app)

## Run locally

From a Python environment, run these commands.

```bash
git clone https://github.com/mohamadammar21-0518/2026-t20-world-cup-prediction.git
cd 2026-t20-world-cup-prediction
python -m pip install -r requirements.txt
python -m streamlit run app.py
```

Run the app from the repository directory so it can resolve the fixture CSV and saved model files.

## How predictions work

[app.py](app.py) loads the saved classifier, venue encoder, team strength and ICC rating lookups, and feature-column list. It builds a feature row for the selected match and calls the classifier’s `predict_proba` method. The app supplies fixed values for the head-to-head and venue-average features.

When the teams are at least two tiers apart, a hand-coded rule moves the displayed estimate by up to 35 percentage points toward the higher-tier side. The tournament simulation selects the winner using a 50% threshold and uses those selections to build standings and advance teams. Treat the displayed percentages as scenario estimates. Their calibration is unverified.

## Repository files

| File | Purpose |
| --- | --- |
| [app.py](app.py) | Streamlit UI, match inference, and tournament simulation. |
| `t20_model.joblib` and companion Joblib files | Saved model and inputs used by the dashboard. |
| [wc_2026_schedule.csv](wc_2026_schedule.csv) | Fixtures used by the simulation. |
| [create_schedule.py](create_schedule.py) | Script for generating the schedule CSV. |
| [predictor_model.py](predictor_model.py) | Separate random forest experiment that expects `world_cup_summary.csv`. The dashboard uses its bundled model artifacts. |
