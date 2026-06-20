# Diabetes Prediction Project

This project focuses on building a Machine Learning model to predict whether a patient has diabetes based on diagnostic measurements. It utilizes the Support Vector Machine (SVM) algorithm to classify patients as either diabetic or non-diabetic.

## 📊 Dataset Overview

The dataset used in this project is the **PIMA Indians Diabetes Database** (`diabetes.csv`). It originates from the National Institute of Diabetes and Digestive and Kidney Diseases.

*   **Size**: 768 entries (patients)
*   **Target**: `Outcome` (0: Non-Diabetic, 1: Diabetic)

### Features
Every data point consists of 8 medical predictor variables:
1.  **Pregnancies**: Number of times pregnant.
2.  **Glucose**: Plasma glucose concentration (2 hours in an oral glucose tolerance test).
3.  **BloodPressure**: Diastolic blood pressure (mm Hg).
4.  **SkinThickness**: Triceps skin fold thickness (mm).
5.  **Insulin**: 2-Hour serum insulin (mu U/ml).
6.  **BMI**: Body Mass Index (weight in kg / (height in m)^2).
7.  **DiabetesPedigreeFunction**: Diabetes pedigree function (genetic score).
8.  **Age**: Age in years.

## 🛠️ Project Structure

*   **`project_3_diabetes_prediction.py`**: The main Python script containing the entire ML pipeline. It handles data loading, preprocessing, model training, evaluation, and demonstrates a prediction on new data.
*   **`diabetes.csv`**: The dataset file.

## 🚀 Technologies Used

*   **Python 3**: Core programming language.
*   **Pandas**: For data manipulation and analysis.
*   **NumPy**: For numerical computations and array handling.
*   **Scikit-Learn (sklearn)**: For machine learning model (SVM), data splitting, standardization, and evaluation metrics.

## 💻 Installation & Usage

1.  **Clone the repository** (if applicable) or navigate to the project directory.

2.  **Install Dependencies**:
    Ensure you have Python installed. Install the required libraries using `pip`. You can use the provided `requirements.txt` file in the parent directory:
    ```bash
    pip install -r ../requirements.txt
    ```
    *Alternatively, install specific packages directly:*
    ```bash
    pip install numpy pandas scikit-learn
    ```

3.  **Run the Project**:
    Execute the Python script to train the model and see the output:
    ```bash
    python project_3_diabetes_prediction.py
    ```

## 📈 Methodology

The project follows a standard Data Science pipeline:

1.  **Data Collection & Analysis**:
    *   Loading the CSV data.
    *   Statistical analysis (mean, std, min, max) to understand data distribution.
    *   Analyzing the balance of the target variable (`Outcome`).

2.  **Data Preprocessing**:
    *   **Standardization**: Uses `StandardScaler` to scale all features to a similar range. This is critical for SVM performance as it prevents features with larger magnitudes (like Insulin) from dominating those with smaller magnitudes (like DiabetesPedigreeFunction).

3.  **Model Training**:
    *   **Algorithm**: Support Vector Machine Classifier (`svm.SVC`) with a linear kernel.
    *   **Training/Test Split**: Data is split into 80% training and 20% testing to ensure the model generalizes well to unseen data.

4.  **Model Evaluation**:
    *   The model's performance is measured using **Accuracy Score** on both training and test datasets to check for overfitting or underfitting.

5.  **Prediction System**:
    *   The script includes a demonstration where it takes a raw input sample (a patient's medical data), preprocesses it using the trained scaler, and predicts the diabetic status.

## 🏥 Significance

Diabetes is a growing health concern worldwide. Early detection is crucial for managing the disease and preventing complications. Machine Learning models like this can serve as assistive tools for healthcare professionals, enabling quicker and more data-driven diagnostic decisions based on standard medical records.
