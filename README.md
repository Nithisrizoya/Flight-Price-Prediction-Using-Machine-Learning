# Flight-Price-Prediction-Using-Machine-Learning

# **Project Description**

This project is a Machine Learning Regression application that predicts the flight ticket price based on various travel-related features such as airline, source, destination, duration, number of stops, and journey date.

The system helps users estimate flight prices before booking.

# **Problem Statement**

Flight ticket prices vary depending on multiple factors like:

- Airline company

- Route (Source → Destination)

- Total Stops

- Travel Date

- Flight Duration

The objective of this project is to build a regression model that accurately predicts flight prices using historical data.

# **Dataset Features**

**Input Features:**

- Airline

- Source

- Destination

- Total Stops

- Journey Day

- Journey Month

- Departure Time

- Arrival Time

- Duration

**Target Variable:**

- Price (Flight Ticket Cost)

# **Data Preprocessing**

- Handled missing values

- Feature engineering (Extracted Day & Month)

- Converted Duration into minutes

- One-Hot Encoding for categorical variables

- Train-Test Split (80:20)

- Feature Scaling using StandardScaler

# **Machine Learning Models Used**

- Linear Regression

- K-Nearest Neighbors (KNN)

- Decision Tree Regressor

- Random Forest Regressor

- XGBoost Regressor

# **Hyperparameter Tuning**

GridSearchCV was applied to improve model performance.

Parameters tuned:

- n_estimators

- max_depth

- min_samples_split

- min_samples_leaf

# **Evaluation Metrics:**

- R² Score

- Mean Absolute Error (MAE)

- Root Mean Squared Error (RMSE)

# **Best Performing Model**

Random Forest Regressor achieved the best performance based on evaluation metrics.

# **Model Saving**

The final trained model was saved using Joblib:

import joblib

joblib.dump(grid_search.best_estimator_, "flight_price_model.pkl")

# **Deployment**

The trained model can be deployed using:

- Streamlit Web Application

Users can input flight details and get real-time price predictions.

# **Technologies Used**

- Python

- Pandas

- NumPy

- Scikit-Learn

- XGBoost

- Matplotlib

- Seaborn

- Streamlit

# Future Enhancements

- Integration with live airline APIs

- Advanced feature engineering

- Cloud deployment

- Interactive analytics dashboard
