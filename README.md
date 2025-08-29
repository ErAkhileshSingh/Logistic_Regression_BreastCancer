# Logistic Regression on Breast Cancer Dataset

## Objective
Build a **Logistic Regression** model to classify breast cancer tumors as **malignant** or **benign**, and evaluate its performance using accuracy, precision, recall, confusion matrix, and ROC curve.

## Dataset
- **Source:** Built-in `sklearn.datasets.load_breast_cancer()`
- **Features:** 30 numeric features (mean, standard error, worst of various measurements)
- **Target:** 0 = malignant, 1 = benign
- No additional data download required.

## Steps
1. **Load Dataset:** Use `load_breast_cancer()` from `sklearn`.
2. **Split Dataset:** 80% train, 20% test.
3. **Scale Features:** Standardize features using `StandardScaler`.
4. **Train Model:** Fit `LogisticRegression` on training data.
5. **Evaluate Model:**
   - Accuracy, Precision, Recall
   - Confusion Matrix
   - ROC Curve & AUC
6. **Visualize Results:** Save plots to `images/`.

## Tools & Libraries
- Python 3.x
- Libraries: `numpy`, `pandas`, `scikit-learn`, `matplotlib`

## Deliverables
- Notebook: `notebooks/breast_cancer_lr.ipynb`
- Plots: `images/confusion_matrix.png`, `images/roc_curve.png`
- Video explanation: `videos/logistic_regression_demo.mp4`

## How to Run
1. Clone the repository.
2. Install dependencies from `requirements.txt`:
   ```bash
   pip install -r requirements.txt
