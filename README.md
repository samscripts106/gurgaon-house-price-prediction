# 🏠 House Price Prediction using Machine Learning

An end-to-end Machine Learning pipeline that predicts house prices using a **Random Forest Regressor** and Scikit-Learn Pipelines.

## 🚀 Features

* 📊 Stratified train-test splitting
* 🧹 Missing value imputation
* ⚖️ Feature scaling
* 🏷️ Categorical feature encoding
* 🌲 Random Forest Regression
* 💾 Model & Pipeline serialization with Joblib
* 🔮 Batch inference on new data
* 📄 Prediction export to CSV

## 📂 Project Workflow

```text
housing.csv
    │
    ▼
Data Preprocessing
    │
    ▼
Train Random Forest Model
    │
    ├── model.pkl
    └── pipeline.pkl
    │
    ▼
input.csv
    │
    ▼
Predictions
    │
    ▼
output.csv
```

## 🛠 Tech Stack

* Python
* Pandas
* NumPy
* Scikit-Learn
* Joblib

## ▶️ How to Run

### Train the Model

```bash
python main.py
```

On the first run:

* Trains the model
* Saves `model.pkl`
* Saves `pipeline.pkl`

### Run Inference

```bash
python main.py
```

On subsequent runs:

* Loads the saved model
* Predicts house prices for `input.csv`
* Generates `output.csv`

## 📁 Project Structure

```text
.
├── housing.csv
├── input.csv
├── output.csv
├── main.py
├── model.pkl
├── pipeline.pkl
├── .gitignore
└── README.md
```

## 🎯 Model

**Random Forest Regressor** is used for prediction due to its strong performance on tabular housing datasets and ability to capture complex feature relationships.

## 👨‍💻 Author

**Samprit**
GitHub: https://github.com/samscripts106
