# Crop Recommendation (Machine Learning)

Jupyter notebooks that recommend a crop from soil and climate conditions. Seven classifiers are compared, and Random Forest is selected as the final model.

## Data

`data/Crop_recommendation.csv` has 2,200 rows, 22 crop labels, and 7 features: nitrogen (N), phosphorus (P), potassium (K), temperature, humidity, soil pH, and rainfall.

## Notebooks

| Notebook | Contents |
|---|---|
| `notebooks/01_eda.ipynb` | Data checks, distributions, correlation heatmap |
| `notebooks/02_feature_engineering.ipynb` | Label encoding, train/test split, scaling |
| `notebooks/03_model_comparison.ipynb` | Model comparison and final evaluation |

## Results

Mean macro F1 from 5-fold cross-validation on the training split:

| Model | Macro F1 |
|---|---|
| Random Forest | 0.994 |
| Naive Bayes | 0.994 |
| Decision Tree | 0.983 |
| Linear SVM | 0.982 |
| KNN | 0.979 |
| Kernel SVM | 0.973 |
| Logistic Regression | 0.964 |

The final Random Forest (200 trees) scores 0.998 accuracy and 0.997 macro F1 on the 20% held-out test set.

## Run

```bash
git clone https://github.com/rpm2806/crop-recommendation-ml.git
cd crop-recommendation-ml
pip install -r requirements.txt
jupyter notebook
```

## Author

[Rupam Kumar](https://github.com/rpm2806)
