# Crop Recommendation System using Machine Learning
A Machine Learning–based system that recommends the most suitable crop to grow based on soil and environmental parameters. This project helps farmers and agricultural planners make data-driven decisions to improve yield and sustainability.

---

## 🚀 Features
- Predicts the best crop using **7 input parameters**
- Uses **classical ML algorithms** (high accuracy, low complexity)
- Handles multiclass classification
- Easy to deploy as a web application
- Interpretable model with feature importance

---

## 🧠 Machine Learning Approach
- Problem Type: **Multiclass Classification**
- Algorithm Used: **Random Forest Classifier**
- Evaluation Metrics:
  - Accuracy
  - Confusion Matrix
  - Classification Report
  - Cross Validation

---

## 📊 Input Parameters
The model takes the following inputs:

1. Nitrogen (N)
2. Phosphorus (P)
3. Potassium (K)
4. Temperature
5. Humidity
6. pH value of soil
7. Rainfall

---

## 📁 Project Structure
Crop-Recommendation-System/
│
├── data/
│ └── crop_data.csv
│
├── notebooks/
│ └── eda_and_training.ipynb
│
├── model/
│ └── crop_model.pkl
│
├── app.py # Streamlit web app (optional)
├── train.py # Model training script
├── requirements.txt
└── README.md

yaml
Copy code

---

## ⚙️ Installation

### 1️⃣ Clone the repository
```bash
git clone https://github.com/your-username/crop-recommendation-system.git
cd crop-recommendation-system
2️⃣ Create a virtual environment (recommended)
bash
Copy code
python -m venv venv
source venv/bin/activate   # On Windows: venv\Scripts\activate
3️⃣ Install dependencies
bash
Copy code
pip install numpy pandas scikit-learn matplotlib seaborn xgboost imbalanced-learn streamlit joblib
▶️ How to Run
Train the model
bash
Copy code
python train.py
Run the web application (optional)
bash
Copy code
streamlit run app.py
📈 Results
Achieved high accuracy using Random Forest

Model generalizes well on unseen data

Feature importance shows soil nutrients and rainfall as key factors

🛠️ Tools & Technologies
Python

NumPy

Pandas

Scikit-learn

Matplotlib & Seaborn

Streamlit

Git & GitHub

🎯 Future Improvements
Integrate real-time weather API

Add fertilizer recommendation

Mobile application support

Deep learning comparison

👤 Author
Rupam Kumar
Mechanical Engineering | Machine Learning | NLP | AI Projects
