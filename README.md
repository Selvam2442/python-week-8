# Sales Forecasting Project

This project implements a sales forecasting model using historical retail data. It leverages data cleaning, exploratory data analysis (EDA), and machine learning to predict future sales trends.

## Project Overview
The notebook performs an end-to-end analysis of sales data, including:
* **Data Acquisition**: Loading sales transaction records from a CSV file (e.g., `train.csv`).
* **Data Cleaning**: Formatting dates to datetime objects, handling missing values, and removing duplicate entries.
* **Exploratory Data Analysis (EDA)**: Calculating descriptive statistics (Total, Average, Max, and Min sales) and generating visualizations for sales over time and by region.
* **Modeling**: Using a **Linear Regression** model from `sklearn` to identify the relationship between time (represented as days from the start date) and sales volume.
* **Forecasting**: Predicting sales for the next 30 days based on the trained linear model.

## Technologies Used
* **Python 3**
* **Pandas**: For data manipulation, cleaning, and CSV processing.
* **NumPy**: For numerical operations and array reshaping.
* **Matplotlib**: For generating line and bar charts.
* **Scikit-learn**: For implementing and fitting the `LinearRegression` model.

## Dataset Features
The project processes various features including:
* **Order Date**: The date the transaction occurred, converted for time-series analysis.
* **Sales**: The monetary value of the transaction.
* **Region**: Geographical classification (e.g., South, West) used for categorical analysis.
* **Category/Sub-Category**: Product classifications such as Furniture, Office Supplies, and Technology.

## Key Visualizations
1.  **Sales Over Time**: A line chart showing the fluctuation of actual sales data throughout the recorded period.
2.  **Sales by Region**: A bar chart comparing total revenue across different store regions.
3.  **Sales Forecast**: A plot overlaying historical sales with a 30-day linear projection.

## How to Run
1.  Open the `Sales_Forecasting_Project.ipynb` file in **Google Colab** or a local Jupyter environment.
2.  Run the upload cell to import your dataset (typically named `train.csv`).
3.  Execute the cells sequentially to perform data cleaning, visualize trends, and generate the 30-day forecast.

## Future Improvements
* Implement more complex time-series models like **ARIMA** or **Prophet** to capture non-linear trends.
* Incorporate seasonality and holiday effects into the forecasting logic.
* Add feature engineering to analyze the impact of specific product segments on total sales.
