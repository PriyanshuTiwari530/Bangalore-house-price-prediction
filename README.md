# Bangalore House Price Prediction

A machine learning web application that predicts residential property prices in Bangalore using advanced regression techniques and a responsive web interface.

## Overview

This project uses **Lasso Regression** to predict house prices in Bangalore based on property features like location, size, amenities, and age. The model achieves an **R² score of 0.74** on the test set, making reliable predictions for property valuation.

## Features

✅ **Accurate ML Model** — Lasso Regression with L1 regularization for feature selection  
✅ **Data Preprocessing** — Handles missing values, outliers, and categorical encoding  
✅ **Web Interface** — Clean, responsive Flask app with Bootstrap styling  
✅ **User-Friendly** — Enter property details and get instant price predictions  
✅ **Production-Ready** — Deployable on Heroku, PythonAnywhere, or cloud platforms  

## Tech Stack

- **Backend:** Python, Flask
- **ML Libraries:** Scikit-learn, Pandas, NumPy
- **Frontend:** HTML, CSS (Bootstrap), Responsive Design
- **Database:** Pickle (model serialization)
- **Deployment:** Flask development server

## Dataset

- **Source:** Bengaluru real estate data
- **Features:** Location, property size (sqft), bedrooms, bathrooms
- **Size:** ~10,000 listings
- **Target:** Price (in lakhs)

## Installation

### Prerequisites
- Python 3.7+
- pip (Python package manager)

### Steps

1. **Clone the repository:**
```bash
   git clone https://github.com/yourusername/bangalore-house-price-prediction.git
   cd bangalore-house-price-prediction
```

2. **Create a virtual environment (optional but recommended):**
```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
```
```

## Usage

### Training the Model

```bash
python train.py
```
This trains the Lasso Regression model on the dataset and saves it as `model.pkl`.

### Running the Web App

```bash
python main.py
```

Then open your browser and go to:
