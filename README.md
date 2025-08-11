# 🌟 Star Surface Temperature Prediction
You’ve received a task from the observatory “Sky in Your Palm”: develop a neural network to predict the surface temperature of newly discovered stars. Traditionally, scientists estimate temperature using:
- Wien’s Displacement Law
- Stefan–Boltzmann Law
- Spectral Analysis

Each method has its pros and cons. The observatory wants to implement machine learning to predict star temperatures, hoping it will be more accurate and convenient.

## 📊 Dataset Overview
The observatory’s database contains data on 240 studied stars, with the following features:
- Relative Luminosity (L/Lo) — luminosity compared to the Sun
- Relative Radius (R/Ro) — radius compared to the Sun
- Absolute Magnitude (Mv) — brightness of the star
- Star Color — e.g., white, red, blue, yellow, yellow-orange, etc.
- Star Type — encoded as:
- Absolute Temperature (T(K)) — surface temperature in Kelvin

## 🔧 Project Workflow
### Step 1: Load the Data
- Load the dataset from /datasets/6_class.csv.

### Step 2: Exploratory Data Analysis
- Analyze both numerical and categorical features.
- Use visualizations and summarize your findings.

### Step 3: Data Preparation
- Apply necessary corrections based on your analysis.
- Encode categorical variables if needed.
- Split the data into training and test sets.
- Scale numerical features.

### Step 4: Build a Baseline Neural Network
- Create a class to define your neural network architecture.
- Choose:

  - Number of hidden layers

  - Number of neurons per layer

  - Activation functions for hidden and output layers

- Train the model and visualize:

  - A “True vs Predicted” plot with star indices on the x-axis and temperature on the y-axis.

- Summarize your results.

### Step 5: Improve the Model
- Use hyperparameter tuning:
  - Include at least dropout and batch size
  - Keep the architecture same as baseline for comparison

- Train the model again.
- Report:
  - RMSE (should be ≤ 4500)
  - Updated “True vs Predicted” plot

- Summarize results in a table or chart.

Step 6: Final Conclusions
- Briefly describe the performance of each model.
- Compare the baseline and improved models.
