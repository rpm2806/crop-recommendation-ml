# Crop Recommendation System (Machine Learning)

A lightweight machine-learning system that recommends the most suitable crop to grow based on soil and environmental parameters. The project provides training code, a trained model, and a simple Streamlit app to interactively predict best-fit crops from 7 inputs.

---

## Features

- Predicts the best crop using 7 input parameters
- Uses classical ML algorithms (Random Forest) for high accuracy and low complexity
- Multiclass classification with interpretable feature importance
- Easy to run locally and deploy as a Streamlit web app

---

## Machine Learning Approach

- Problem type: Multiclass classification
- Primary algorithm: Random Forest Classifier
- Evaluation: Accuracy, confusion matrix, classification report, cross-validation

---

## Input Parameters

The model takes the following 7 input features:

1. Nitrogen (N)
2. Phosphorus (P)
3. Potassium (K)
4. Temperature (°C)
5. Humidity (% RH)
6. Soil pH
7. Rainfall (mm)

---

## Repository Structure

Crop-Recommendation-System/

├── data/
│   └── crop_data.csv       # dataset used for training
├── notebooks/
│   └── eda_and_training.ipynb
├── model/
│   └── crop_model.pkl      # trained model (pickle)
├── app.py                  # Streamlit web app (optional)
├── train.py                # Model training script
├── requirements.txt        # Python dependencies
└── README.md

---

## Installation

1. Clone the repository

```bash
git clone https://github.com/rpm2806/crop-recommendation-ml.git
cd crop-recommendation-ml
