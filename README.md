# Diabetes Prediction using Machine Learning

## 📌 Project Overview
Diabetes is a chronic disease that occurs when the pancreas is no longer able to make insulin, or when the body cannot make good use of the insulin it produces. Early detection is crucial for managing the disease and preventing complications.

This project implements a Machine Learning model to predict whether a patient has diabetes based on diagnostic measures. The system analyzes physiological parameters like Glucose level, BMI, and Insulin levels to classify patients as Diabetic or Non-Diabetic.

## 📂 Dataset Description
The dataset used is the **Pima Indians Diabetes Database**. It contains medical details of female patients at least 21 years old of Pima Indian heritage.

### Key Features:
* **Pregnancies**: Number of times pregnant.
* **Glucose**: Plasma glucose concentration (2 hours in an oral glucose tolerance test).
* **BloodPressure**: Diastolic blood pressure (mm Hg).
* **SkinThickness**: Triceps skin fold thickness (mm).
* **Insulin**: 2-Hour serum insulin (mu U/ml).
* **BMI**: Body mass index (weight in kg/(height in m)^2).
* **DiabetesPedigreeFunction**: A function that scores likelihood of diabetes based on family history.
* **Age**: Age (years).
* **Outcome**: Class variable (0 = Non-Diabetic, 1 = Diabetic).

## ⚙️ Methodology
The project follows a standard Data Science pipeline:

1.  **Data Preprocessing**:
    * Handled missing values (zeros in columns like `Glucose`, `BloodPressure`, and `BMI` were treated as missing data and imputed with the mean/median).
    * **Standardization**: Used `StandardScaler` to normalize the feature range, ensuring models like SVM perform correctly.
2.  **Exploratory Data Analysis (EDA)**:
    * Analyzed the correlation between features and the target variable.
    * Visualized distributions to detect outliers.
3.  **Model Training**:
    * Trained multiple classifiers (Support Vector Machine, Logistic Regression, etc.) to find the best fit.
4.  **Evaluation**:
    * Evaluated using **Accuracy Score** to measure performance on the test set.

## 📊 Results
The model was trained and tested on the dataset, achieving a robust accuracy score.

| Model | Accuracy | Observations |
| :--- | :--- | :--- |
| **Support Vector Machine (SVM)** | **~77%** | Generally performs best on this dataset due to clear margins. |
| Logistic Regression | ~75% | Good baseline but struggles with non-linear patterns. |

*(Note: Accuracy may vary slightly based on the random state during the train-test split.)*

## 🚀 How to Run
1.  **Clone the repository:**
    ```bash
    git clone [https://github.com/TomarBondhuRashed/Diabetes-Prediction](https://github.com/TomarBondhuRashed/Diabetes-Prediction)
    ```
2.  **Install dependencies:**
    ```bash
    pip install pandas numpy scikit-learn matplotlib seaborn
    ```
3.  **Run the Notebook:**
    Open `Diabetes_Prediction.ipynb` in Jupyter Notebook or Google Colab and execute the cells.

## 🔮 Future Improvements
* **Hyperparameter Tuning**: Use GridSearch to find the optimal kernel for SVM.
* **Feature Engineering**: Create binning categories for 'Age' and 'BMI'.
* **Web Deployment**: Build a simple Streamlit app to allow users to input their own health data for prediction.

---
**Repository:** [Diabetes Prediction](https://github.com/TomarBondhuRashed/Diabetes-Prediction)
