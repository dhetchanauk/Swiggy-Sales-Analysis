# Swiggy Sales Analysis & Revenue Prediction

## 📌 Project Overview

This project focuses on analyzing Swiggy sales data to uncover sales patterns, understand restaurant and customer trends, and generate business insights using Python.

The project involves data preprocessing, Exploratory Data Analysis (EDA), data visualization, and revenue trend analysis. Additionally, a **Linear Regression model** is implemented to forecast revenue for the next three months based on historical monthly revenue data.

## 🎯 Objectives

- Analyze historical Swiggy sales data.
- Clean and preprocess the dataset.
- Perform Exploratory Data Analysis (EDA).
- Identify restaurant-wise, category-wise, and location-wise sales patterns.
- Analyze monthly, weekly, and daily revenue trends.
- Visualize sales performance and business patterns.
- Apply Linear Regression for revenue forecasting.
- Predict revenue for the next three months.

## 🛠️ Technologies Used

- **Python:** Programming and data analysis
- **Google Colab:** Notebook execution and Google Drive integration
- **Pandas:** Data manipulation and analysis
- **NumPy:** Numerical computations
- **Matplotlib:** Data visualization
- **Seaborn:** Statistical data visualization
- **Scikit-learn:** Machine Learning and Linear Regression

## 📂 Dataset

The project uses an Excel dataset containing Swiggy sales and order-related information, including:

- Restaurant names
- Food categories and items
- Order dates
- Order values and revenue
- Quantity
- Customer ratings
- Locations
- Delivery information

## 📊 Project Workflow

### 1. Environment Setup
- Mounted Google Drive in Google Colab.
- Imported the required Python libraries.

### 2. Dataset Loading
- Loaded the Swiggy sales dataset into a Pandas DataFrame.
- Inspected the dataset structure and available columns.

### 3. Data Exploration
- Examined the first and last records.
- Checked dataset dimensions, column names, and data types.
- Generated summary statistics.
- Identified missing values.

### 4. Data Cleaning and Preprocessing
- Checked and handled missing values.
- Removed duplicate records.
- Corrected column formats.
- Converted date columns into appropriate date formats.
- Created additional columns derived from existing data.

### 5. Exploratory Data Analysis (EDA)
Analyzed sales and revenue patterns across different dimensions:

- Restaurant-wise revenue
- Category-wise sales
- Location-wise performance
- Top-selling food items
- Customer ratings
- Order quantity trends
- Monthly, weekly, and daily sales patterns

### 6. Data Visualization
Created visualizations using Matplotlib and Seaborn to interpret sales performance and trends.

Visualizations include:
- Bar charts
- Line charts
- Pie charts
- Histograms
- Box plots
- Heatmaps
- Sales and revenue trend charts

### 7. Feature Preparation
- Prepared relevant numerical features for Machine Learning.
- Converted date information into numerical month values or time indexes for forecasting.

### 8. Revenue Trend Analysis
- Aggregated sales data to calculate monthly revenue.
- Analyzed historical revenue trends.
- Examined revenue growth and decline patterns over time.

### 9. Machine Learning – Linear Regression
Implemented a Linear Regression model to learn the relationship between time and historical monthly revenue.

- **Input Feature:** Month or numerical time index
- **Target Variable:** Monthly revenue

### 10. Revenue Prediction
- Trained the Linear Regression model using historical monthly revenue.
- Generated predictions for the next three months.
- Used future time indexes as model inputs to estimate upcoming revenue.

### 11. Forecast Visualization
Created visualizations comparing historical revenue with predicted revenue to understand expected future revenue trends.

### 12. Business Insights
The analysis provides insights into:

- Revenue growth and decline patterns.
- High-performing restaurants and food categories.
- Peak sales periods.
- Popular food items.
- Location-wise sales performance.
- Customer rating patterns.
- Expected future revenue trends.

## 🤖 Revenue Forecasting

Linear Regression is used to forecast revenue based on historical monthly revenue trends.

The forecasting process involves:

1. Aggregating historical sales into monthly revenue.
2. Converting months into numerical time indexes.
3. Preparing the data for model training.
4. Training the Linear Regression model.
5. Generating predictions for the next three months.
6. Visualizing actual and predicted revenue.

## 📈 Key Outcomes

- Cleaned and processed the Swiggy sales dataset.
- Performed exploratory data analysis to identify business patterns.
- Analyzed restaurant, category, location, and time-based sales trends.
- Created visualizations to communicate findings.
- Implemented a Linear Regression model for revenue forecasting.
- Generated revenue predictions for the next three months.

## 🚀 Future Improvements

- Compare Linear Regression with other forecasting algorithms.
- Explore seasonal patterns in revenue.
- Evaluate forecasting performance using RMSE and R-squared.
- Implement advanced time-series forecasting models.
- Develop an interactive sales and revenue dashboard.
- Explore restaurant-wise and category-wise revenue prediction.

## 👤 Author

**Dhetchana Uma Gowri Krishna**
