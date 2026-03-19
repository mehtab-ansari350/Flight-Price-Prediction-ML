# FLIGHT PRICE PREDICTION SYSTEM

---

## PROJECT OVERVIEW
This project analyzes flight booking data and predicts ticket prices using machine learning algorithms. The dataset contains approximately 300,000 records with multiple features such as airline, source city, destination, duration, and more.

The objective is to extract meaningful insights and build predictive models to help users understand price trends and make better booking decisions.

---

## DATASET INFORMATION

The dataset includes the following features:

- Airline: Name of the airline company  
- Flight: Flight code  
- Source City: Departure city  
- Departure Time: Time of departure  
- Stops: Number of stops between source and destination  
- Arrival Time: Time of arrival  
- Destination City: Destination city  
- Class: Seat class (Economy or Business)  
- Duration: Total travel time  
- Days Left: Days remaining before departure  
- Price: Ticket price (target variable)  

---

## PROJECT WORKFLOW

### 1. IMPORTING LIBRARIES
- Pandas  
- NumPy  
- Matplotlib  
- Seaborn  
- Scikit-learn  
- Statsmodels  

---

### 2. DATA LOADING AND CLEANING
- Loaded the dataset  
- Removed unnecessary columns (such as flight code)  
- Checked dataset shape and data types  
- Handled missing values  

---

### 3. EXPLORATORY DATA ANALYSIS (EDA)
Key observations:
- Ticket prices vary across airlines  
- Prices increase as the departure date approaches  
- Business class tickets are more expensive than economy class  
- Duration and number of stops influence pricing  

---

### 4. DATA VISUALIZATION
- Count plots for categorical features  
- Distribution plots for price  
- Heatmap for correlation analysis  

---

### 5. FEATURE ENGINEERING
- Applied One-Hot Encoding for categorical variables  
- Removed multicollinearity using Variance Inflation Factor (VIF)  
- Dropped the "stops" column due to high VIF  

---

### 6. FEATURE SELECTION
- Used correlation analysis  
- Applied VIF to remove highly correlated features  
- Selected relevant features  

---

## MACHINE LEARNING MODELS

### LINEAR REGRESSION
- RMSE: 7259.93  
- MAPE: 34%  

---

### DECISION TREE REGRESSOR
- RMSE: 3620  
- MAPE: 7.7%  

---

### RANDOM FOREST REGRESSOR
- RMSE: 2824  
- MAPE: 7.3%  

---

## EVALUATION METRICS
- R² Score  
- Mean Absolute Error (MAE)  
- Mean Absolute Percentage Error (MAPE)  
- Mean Squared Error (MSE)  
- Root Mean Squared Error (RMSE)  

---

## CONCLUSION
- Random Forest provided the best performance  
- Price depends on days left, duration, airline, and class  
- Model can effectively predict flight prices  

---

## FUTURE IMPROVEMENTS
- Hyperparameter tuning  
- Use advanced models like XGBoost  
- Deploy using Flask or Streamlit  
- Use real-time data  

---

## TECHNOLOGIES USED
- Python  
- Pandas and NumPy  
- Matplotlib and Seaborn  
- Scikit-learn  
- Statsmodels  

---

## AUTHOR
Mehtab Ansari