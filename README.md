# Real Estate Price Estimator

A small end-to-end machine learning project that estimates apartment/house prices, in this case is the city Bucharest, Romania in the year 2020.

<img width="1919" height="915" alt="Screenshot 2026-01-25 135511" src="https://github.com/user-attachments/assets/3e18e021-15c5-4743-abb5-417fa741fb0e" />

## What It Does

- Takes property details (rooms, surface, floor, year, etc.) and returns a price estimate in EUR
- Supports batch predictions — upload a CSV with multiple listings and download the results
- Includes a quick data exploration view with stats and charts
- Trains on your own data — swap in any compatible dataset and the model retrains from scratch

## How It Works 

The entire project is written in Python and kept intentionally simple — a few scripts handle data preprocessing and model training, while a Streamlit web app serves as the interface. Heavy lifting is done by well-known libraries, but the codebase itself stays minimal and easy to follow.

## How to run (Windows)

### 1) Create and activate a virtual environment

```bash
python -m venv venv
venv\Scripts\activate
```

### 2) Install dependencies

```bash
pip install -r requirements.txt
```

### 3) Run the web interface

```bash
python -m streamlit run 4.interface.py
```

### That's it!

### Optional: regenerate data + retrain

Run these only if you changed the dataset, preprocessing, or want to retrain the model.

```bash
python 1.preprocessing.py
python 3.training.py
```


## Thank you for your attention!
