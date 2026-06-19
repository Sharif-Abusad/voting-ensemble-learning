# 🚀 Ensemble Learning with Voting Classifier & Voting Regressor

![Python](https://img.shields.io/badge/Python-3.x-blue?style=for-the-badge\&logo=python)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-Machine%20Learning-orange?style=for-the-badge\&logo=scikitlearn)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge\&logo=jupyter)
![Status](https://img.shields.io/badge/Status-Completed-success?style=for-the-badge)

---

# 📚 Voting Classifier & Voting Regressor

This project demonstrates the implementation of **Ensemble Learning** using:

* Voting Classifier
* Voting Regressor
* Hard Voting
* Soft Voting
* Model Comparison
* Classification Ensembles
* Regression Ensembles

The objective is to combine multiple machine learning models to improve predictive performance, robustness, and generalization.

---

## 🌟 Project Highlights

✔ Implemented Voting Classifier

✔ Implemented Voting Regressor

✔ Compared Individual Models vs Ensemble Models

✔ Demonstrated Hard Voting

✔ Demonstrated Soft Voting

✔ Improved Prediction Stability

✔ Reduced Model Variance

✔ Applied Ensemble Learning Techniques

✔ Evaluated Classification and Regression Performance

---

## 🛠️ Technologies Used

| Technology       | Purpose                 |
| ---------------- | ----------------------- |
| Python           | Programming Language    |
| NumPy            | Numerical Computation   |
| Pandas           | Data Analysis           |
| Matplotlib       | Visualization           |
| Scikit-Learn     | Machine Learning        |
| Jupyter Notebook | Development Environment |

---

## 📂 Project Files

### 📘 VotingClassifier.ipynb

Covers:

* Classification Ensemble Learning
* Hard Voting
* Soft Voting
* Multiple Base Classifiers
* Model Performance Comparison
* Accuracy Evaluation

---

### 📘 VotingRegressor.ipynb

Covers:

* Regression Ensemble Learning
* Voting Regressor
* Multiple Base Regressors
* Prediction Averaging
* Error Reduction
* Regression Evaluation Metrics

---

## 📖 Concepts Covered

### 🔹 Ensemble Learning

Ensemble Learning combines predictions from multiple machine learning models to produce a stronger and more robust model.

Benefits:

* Better Generalization
* Higher Accuracy
* Reduced Overfitting
* Improved Stability

---

### 🔹 Voting Classifier

A Voting Classifier combines predictions from multiple classifiers.

Common base models:

* Logistic Regression
* Decision Tree
* K-Nearest Neighbors
* Support Vector Machine
* Random Forest

---

### 🔹 Hard Voting

In Hard Voting:

* Each model casts a vote
* Majority vote determines the final prediction

Example:

```python id="8qjz98"
VotingClassifier(
    estimators=models,
    voting='hard'
)
```

---

### 🔹 Soft Voting

In Soft Voting:

* Predicted probabilities are averaged
* Class with highest average probability is selected

Example:

```python id="0rtwxf"
VotingClassifier(
    estimators=models,
    voting='soft'
)
```

Soft Voting generally performs better when classifiers provide reliable probability estimates.

---

### 🔹 Voting Regressor

Voting Regressor combines predictions from multiple regression models by averaging their outputs.

Example:

```python id="ggv1dv"
VotingRegressor(
    estimators=models
)
```

Benefits:

* Reduced Variance
* Better Generalization
* More Stable Predictions

---

## ⚙️ Models Used

### Classification Models

Examples include:

* Logistic Regression
* KNN Classifier
* Decision Tree Classifier
* Random Forest Classifier
* Support Vector Machine

---

### Regression Models

Examples include:

* Linear Regression
* Decision Tree Regressor
* Random Forest Regressor
* KNN Regressor

---

## 📈 Evaluation Metrics

### Classification Metrics

* Accuracy Score
* Precision
* Recall
* F1 Score
* Confusion Matrix

---

### Regression Metrics

* Mean Absolute Error (MAE)
* Mean Squared Error (MSE)
* Root Mean Squared Error (RMSE)
* R² Score

---

## 🎯 Learning Outcomes

After completing this project, you will understand:

* Ensemble Learning
* Voting Classifier
* Voting Regressor
* Hard Voting
* Soft Voting
* Classification Ensembles
* Regression Ensembles
* Model Averaging
* Performance Improvement Techniques
* Model Evaluation

---

## 📁 Repository Structure

```text
voting-ensemble-learning/
│
├── VotingClassifier.ipynb
├── VotingRegressor.ipynb
├── requirements.txt
└── README.md
```

---

## 🚀 Installation

Clone the repository:

```bash
git clone https://github.com/Sharif-Abusad/voting-ensemble-learning.git
```

Navigate to project directory:

```bash
cd voting-ensemble-learning
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

---

## 👨‍💻 Author

### Abu Sharif

Machine Learning & AI Enthusiast

🔗 GitHub: https://github.com/Sharif-Abusad

🔗 LinkedIn: https://linkedin.com/in/abu-sharif

---

## ⭐ Support

If you found this project useful, please consider giving it a ⭐ on GitHub.

---

## 📜 License

This project is intended for educational and learning purposes.

---

<p align="center">
Made with ❤️ using Python and Scikit-Learn
</p>
