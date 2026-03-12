
# 🩺 Diabetes Prediction Using Decision Tree Regressor

This project uses **Machine Learning** to predict diabetes risk using a **Decision Tree Regressor model**. The model is trained on medical diagnostic data and analyzes different health parameters to estimate diabetes outcomes.

The project demonstrates the complete **ML workflow** including:

* Data preprocessing
* Exploratory Data Analysis (EDA)
* Model training
* Hyperparameter tuning
* Model evaluation

---

# 📌 Project Overview

Diabetes is one of the most common chronic diseases worldwide. Early prediction can help in timely medical intervention.

This project builds a **Decision Tree Regressor model** to analyze patient medical attributes such as glucose level, BMI, age, etc., and predict diabetes outcomes.

The notebook walks through the entire pipeline of building a predictive model using **Python and Scikit-learn**.

---

# ⚙️ Technologies Used

* Python
* Jupyter Notebook
* NumPy
* Pandas
* Matplotlib
* Seaborn
* Scikit-learn

---

# 📂 Dataset

The dataset contains medical diagnostic measurements used to predict diabetes.

### Features include:

* Pregnancies
* Glucose
* Blood Pressure
* Skin Thickness
* Insulin
* BMI
* Diabetes Pedigree Function
* Age

### Target Variable

* Diabetes Outcome Prediction

---

# 🧠 Machine Learning Model

The model used in this project:

**Decision Tree Regressor**

Decision Trees work by splitting the dataset based on feature values to minimize prediction error.

Advantages:

* Easy to interpret
* Handles nonlinear relationships
* Requires little data preprocessing

---

# 🔧 Hyperparameter Tuning

To improve model performance, **hyperparameter tuning** is performed using:

* GridSearchCV

Parameters tuned include:

* max_depth
* min_samples_split
* min_samples_leaf

This helps in finding the optimal configuration for the decision tree.

---

# 📊 Model Workflow

1️⃣ Import libraries
2️⃣ Load dataset
3️⃣ Data preprocessing
4️⃣ Train-test split
5️⃣ Train Decision Tree Regressor
6️⃣ Hyperparameter tuning
7️⃣ Model evaluation

---

# 📈 Evaluation Metrics

The model performance is evaluated using:

* Mean Squared Error (MSE)
* R² Score

These metrics help determine how well the model predicts diabetes outcomes.

---

# 🚀 How to Run the Project

Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/YOUR_REPOSITORY_NAME.git
```

Navigate to project folder

```bash
cd YOUR_REPOSITORY_NAME
```

Install required libraries

```bash
pip install -r requirements.txt
```

Run the notebook

```bash
jupyter notebook
```

Open the notebook and execute the cells.

---

# 📁 Project Structure

```
Diabetes-Prediction
│
├── Diabetes Prediction Using Decision Tree Regressor.ipynb
├── README.md
└── dataset.csv
```

---

# 🎯 Future Improvements

* Implement Random Forest model
* Compare multiple ML algorithms
* Build a web app using Flask or Streamlit
* Deploy the model

---

# 👨‍💻 Author

**Kartikeya Mishra**

Machine Learning Enthusiast | AI Developer

GitHub:
[https://github.com/KartikeyaM2007](https://github.com/KartikeyaM2007)

