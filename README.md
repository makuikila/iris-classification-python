# Iris Classification in Python

> Academic machine learning project for classifying Iris flower species using Python and scikit-learn.

## Project Overview

This project applies supervised classification methods to the classic Iris dataset. The notebook includes data loading, preprocessing, train/test splitting, model training, evaluation metrics, and classification reports.

## Dataset

The repository includes the Iris dataset files:

- `data/iris.data`
- `data/iris.names`
- `data/bezdekIris.data`

## Technologies

| Category | Tools |
|---|---|
| Language | Python |
| Notebook | Jupyter / Google Colab |
| Data Analysis | pandas, NumPy |
| Machine Learning | scikit-learn |
| Visualization | Matplotlib |

## Models and Evaluation

The notebook demonstrates classification with algorithms such as:

- Logistic Regression
- Random Forest
- K-Nearest Neighbors / SVM experimentation depending on the notebook cells

Evaluation includes accuracy, classification report, and confusion-matrix style analysis.

## Repository Structure

```text
iris-classification-python/
├── README.md
├── LICENSE
├── requirements.txt
├── .gitignore
├── data/
│   ├── iris.data
│   ├── iris.names
│   └── bezdekIris.data
└── notebooks/
    └── iris_classification.ipynb
```

## How to Run

```bash
pip install -r requirements.txt
jupyter notebook notebooks/iris_classification.ipynb
```

If running from the notebook folder, adjust the dataset path to `../data/iris.data` if necessary.

## Skills Demonstrated

- Supervised classification
- Data preprocessing and label encoding
- Model training with scikit-learn
- Classification metrics and model comparison

## Author

**Manassé Makuikila Lusaku**

## License

MIT License
