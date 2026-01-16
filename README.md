# Crop Recommendation System (Machine Learning)

This project leverages machine learning to recommend the optimal crop to plant based on soil and environmental conditions. The system includes code for training, a pre-trained model, and a web interface built with Streamlit.

---

## Features

- Predicts the most suitable crop using 7 key environmental and soil parameters
- Built with classical ML algorithms (Random Forest) for high accuracy and efficiency
- Multiclass classification with interpretable feature importance
- Easy to run locally and deploy via Streamlit web app
- Well-organized codebase for easy customization or extension

---

## Machine Learning Approach

- **Problem type:** Multiclass classification
- **Primary algorithm:** Random Forest Classifier
- **Evaluation metrics:** Accuracy, confusion matrix, classification report, cross-validation

---

## Input Parameters

The model uses the following 7 features as input:

1. Nitrogen (N)
2. Phosphorus (P)
3. Potassium (K)
4. Temperature (°C)
5. Humidity (% RH)
6. Soil pH
7. Rainfall (mm)

---

## Repository Structure

```
crop-recommendation-ml/
├── data/
│   └── crop_data.csv          # Dataset for training
├── notebooks/
│   └── eda_and_training.ipynb # Exploratory data analysis & training notebook
├── model/
│   └── crop_model.pkl         # Trained model (pickle)
├── app.py                     # Streamlit web application
├── train.py                   # Model training script
├── requirements.txt           # Python dependencies
└── README.md                  # Project readme
```

---

## Installation

1. Clone the repository:

    ```bash
    git clone https://github.com/rpm2806/crop-recommendation-ml.git
    cd crop-recommendation-ml
    ```

2. Create a virtual environment (recommended):

    ```bash
    python3 -m venv venv
    source venv/bin/activate  # On Windows use `venv\Scripts\activate`
    ```

3. Install dependencies:

    ```bash
    pip install -r requirements.txt
    ```

---

## Training the Model

To train the model from scratch, run:

```bash
python train.py
```

The trained model will be saved in `model/crop_model.pkl`.

---

## Running the Web App

To launch the Streamlit app (recommended for easy user input):

```bash
streamlit run app.py
```

Enter the values for each parameter and receive crop recommendations instantly.

---

## Data

- The dataset (`crop_data.csv`) contains historical soil and climate parameters with labeled crops.
- Features: N, P, K, temperature, humidity, pH, rainfall.

---

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.

---

## Contributing

Pull requests and suggestions are welcome! For major changes, please open an issue first to discuss what you would like to change.

---

## Contact

Created by [Rupam Mondal](https://github.com/rpm2806).

For questions, open an issue or contact via GitHub.
