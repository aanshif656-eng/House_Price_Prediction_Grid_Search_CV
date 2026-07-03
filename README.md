# House_Price_Prediction_Grid_Search_CV
# 🏠 Bangalore House Price Prediction

## 📌 Project Overview

This project predicts house prices in Bangalore using Machine Learning techniques. It involves data preprocessing, exploratory data analysis (EDA), feature engineering, model training, hyperparameter tuning, and model evaluation to identify the best-performing regression model.

The project is implemented using Python in a Jupyter Notebook.

---

## 📂 Project Structure

```
Bangalore_House_Price_Prediction/
│
├── Bangaluru_House_Price_Prediction.ipynb   # Main notebook
├── Bengaluru_House_Data.csv                 # Dataset
├── README.md                                # Project documentation
```

---

## 🎯 Objectives

- Analyze the Bangalore housing dataset.
- Clean and preprocess the data.
- Perform Exploratory Data Analysis (EDA).
- Train multiple Machine Learning regression models.
- Compare model performance.
- Improve performance using Hyperparameter Tuning.
- Predict house prices accurately.

---

## 📊 Dataset

The dataset contains information about residential properties in Bangalore.

### Features include

- Area Type
- Availability
- Location
- Size
- Total Square Feet
- Bath
- Balcony
- Price

**Target Variable**

- Price

---

## 🛠 Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Scikit-learn

---

## 📈 Project Workflow

### 1. Data Loading

- Load the dataset using Pandas.
- Inspect the dataset structure.

### 2. Data Understanding

- View dataset information.
- Check data types.
- Summary statistics.
- Missing value analysis.

### 3. Data Cleaning

- Handle missing values.
- Remove unnecessary columns.
- Clean inconsistent data.
- Convert data into suitable formats.

### 4. Exploratory Data Analysis (EDA)

- Analyze numerical features.
- Understand data distributions.
- Explore relationships between variables.

### 5. Feature Engineering

- Prepare input features.
- Encode categorical variables.
- Split features and target variable.

### 6. Train-Test Split

The dataset is divided into:

- Training Data
- Testing Data

---

## 🤖 Machine Learning Models Used

The following regression algorithms were implemented and compared:

- Decision Tree Regressor
- Random Forest Regressor
- Support Vector Regressor (SVR)
- K-Nearest Neighbors Regressor
- Gradient Boosting Regressor

---

## ⚙ Hyperparameter Tuning

To improve model performance, the following optimization techniques were used:

### Grid Search CV

Used to find the best combination of:

- Number of Estimators
- Learning Rate
- Maximum Depth

### Randomized Search CV

Optimized parameters such as:

- n_estimators
- learning_rate
- max_depth
- min_samples_split
- min_samples_leaf
- subsample

The optimized parameters were then used to train the final Gradient Boosting model.

---

## 📏 Evaluation Metrics

Model performance was evaluated using:

- R² Score
- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)

---

## ▶ How to Run

### 1. Clone the repository

```bash
git clone https://github.com/yourusername/Bangalore-House-Price-Prediction.git
```

### 2. Install dependencies

```bash
pip install pandas numpy matplotlib scikit-learn jupyter
```

### 3. Open the notebook

```bash
jupyter notebook
```

### 4. Run all cells

Execute the notebook from top to bottom.

---

## 📦 Required Libraries

```python
pandas
numpy
matplotlib
scikit-learn
```

---

## 📌 Results

- Data successfully cleaned and preprocessed.
- Multiple regression models were trained.
- Hyperparameter tuning improved model performance.
- The optimized Gradient Boosting Regressor achieved the best predictive performance among the tested models.

---

## 🚀 Future Improvements

- Deploy the model using Flask or Streamlit.
- Add interactive visualizations.
- Use XGBoost or LightGBM.
- Save the trained model using Pickle or Joblib.
- Build a web application for real-time house price prediction.

---

## 👤 Author

**Muhammed Anshif**

Roll No: **9**

Academic Year: **2025–26**

---

## 📄 License

This project is created for educational and academic purposes.
