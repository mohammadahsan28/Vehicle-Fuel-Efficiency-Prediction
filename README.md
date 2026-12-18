# 🚗 Vehicle Fuel Efficiency Prediction

### Machine Learning | Python | Scikit-learn | Streamlit

## 📌 Project Overview

The Vehicle Fuel Efficiency Prediction project uses Machine Learning
to estimate the fuel efficiency of vehicles based on their specifications.

The project involves data preprocessing, exploratory data analysis,
model training, and prediction using a machine learning model.

An interactive Streamlit application allows users to enter vehicle
details and obtain fuel efficiency predictions.

## 🎯 Project Objectives

- Analyse vehicle specifications and fuel efficiency.
- Perform data cleaning and preprocessing.
- Explore relationships between vehicle features.
- Build a Machine Learning model for fuel efficiency prediction.
- Develop an interactive web application using Streamlit.

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Streamlit
- Jupyter Notebook

## 📊 Dataset Information

The project uses a vehicle fuel efficiency dataset containing information about different vehicle specifications.

**Dataset Details:**
- Total Records: 398
- Total Columns: 9
- Target Variable: MPG (Miles Per Gallon)
- Missing Values: Horsepower contains 6 missing values.

The dataset is used to understand how vehicle characteristics influence fuel efficiency.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming language |
| Pandas | Data manipulation and cleaning |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Scikit-learn | Machine Learning model |
| Streamlit | Web application development |
| Pickle | Saving and loading trained models |

## ⚙️ Project Workflow

1. Data Collection
2. Data Cleaning and Preprocessing
3. Exploratory Data Analysis (EDA)
4. Feature Selection
5. Model Training
6. Model Evaluation
7. Model Deployment using Streamlit
8. Fuel Efficiency Prediction

## Machine Learning Models

The project uses three classification algorithms to predict vehicle fuel-efficiency categories based on the vehicle's specifications.

### MPG Categories

The numerical MPG values are converted into four fuel-efficiency categories using `pandas.cut()`.

| MPG Range | Category |
|---|---|
| 0–20 MPG | Low MPG |
| 20–30 MPG | Medium MPG |
| 30–40 MPG | High MPG |
| 40–100 MPG | Very High MPG |

### Models Implemented

Three machine learning classification algorithms were trained and evaluated:

1. **Decision Tree Classifier**
2. **Logistic Regression**
3. **Random Forest Classifier**

### Model Accuracy Comparison

| Model | Accuracy |
|---|---:|
| Decision Tree Classifier | 74.68% |
| Logistic Regression | 78.48% |
| Random Forest Classifier | **87.34%** |

### Final Model Selection

The Random Forest Classifier achieved the highest accuracy of **87.34%** among the three models.

Therefore, the Random Forest model was selected as the final model and saved using Joblib for integration with the Streamlit application.

## Installation & Usage

Follow these steps to run the project locally.

### 1. Clone the Repository

```bash
git clone https://github.com/mohammadahsan28/Vehicle-Fuel-Efficiency-Prediction.git
```

### 2. Navigate to the Project Folder

```bash
cd Vehicle-Fuel-Efficiency-Prediction
```

### 3. Install Required Libraries

```bash
pip install -r requirements.txt
```

### 4. Run the Streamlit Application

```bash
streamlit run vehicle_fuel_efficiency_deployment.py
```

### 5. Access the Application

After running the command, Streamlit will provide a local URL. Open it in your web browser to use the application.
