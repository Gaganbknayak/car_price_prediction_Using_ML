# Car Price Prediction

An interactive Streamlit application that uses a bundled, pre-trained machine-learning model to estimate a car's selling price from selected vehicle details.

## What it does

- Loads the bundled `model.pkl` model and `Cardetails.csv` dataset.
- Lets you select vehicle attributes such as brand, year, distance driven, fuel, transmission, mileage, engine, power, and seats.
- Sends the selected values to the model and displays its estimated price.
- Includes `car.ipynb` for exploring the project in a notebook.

## Run locally

Use Python 3.9 or later. From the repository root:

```bash
python -m venv .venv
```

Activate the virtual environment, then install the application dependencies:

```bash
python -m pip install streamlit numpy pandas matplotlib scikit-learn
```

Start the app:

```bash
streamlit run app.py
```

The app expects `app.py`, `model.pkl`, and `Cardetails.csv` to remain together in the repository root. Because the model is serialized, a scikit-learn version different from the one used to create `model.pkl` may require retraining or a compatible environment.

## Project files

| File | Purpose |
|---|---|
| `app.py` | Streamlit interface and model inference |
| `model.pkl` | Pre-trained model artifact loaded by the app |
| `Cardetails.csv` | Vehicle data used to populate the interface |
| `car.ipynb` | Notebook exploration |

This is an educational prediction demo. Predictions depend on the bundled model and the inputs supplied; they should not be treated as a guaranteed market valuation.
