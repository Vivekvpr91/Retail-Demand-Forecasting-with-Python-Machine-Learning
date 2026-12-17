# Retail-Demand-Forecasting-with-Python-Machine-Learning
An end-to-end data science portfolio project that predicts retail product demand using exploratory data analysis (EDA), feature engineering, an XGBoost regression model, and an interactive Streamlit web application.
Project Overview
Accurately forecasting retail demand helps optimize inventory levels, pricing strategies, and promotional campaigns. This project explores historical sales data, trains a tuned XGBRegressor model, and deploys the model into a user-friendly web interface for real-time demand prediction.
****************************************************
Workflow
1.Exploratory Data Analysis (EDA): Inspect distributions, handle data types, and identify key demand drivers across categories, seasons, and promotions.
2. Feature Engineering: Extract date components, compute discounted pricing and sell-through rates, and encode categorical features.
3.Model Training & Tuning: Train an XGBRegressor using RandomizedSearchCV optimized for Mean Absolute Error (MAE).
4.Model Serialization: Save the trained model and label encoders using pickle.
5.Deployment: Serve predictions via an interactive Streamlit web app.
****************************************************
Dataset Summary
File: demand_forecasting.csv
Rows: 76,000
Original Columns: 16 (no missing values)
Date Range: 2022-01-01 to 2024-01-30
Scope: 5 stores, 20 products, 5 categories, 4 regions, 4 weather conditions, and 4 seasons.
****************************************************
Key Features Used in Modeling
Price- Base price of the product

Discount- Discount percentage applied

Inventory Level- Available stock on hand

Promotion- Binary indicator (1 = active promotion, 0 = none)

Competitor Pricing- Competitor's price for the same/similar product

Category- Product category (Groceries, Clothing, Furniture, Toys, Electronics)

Target: Demand Actual product demand
************************************************
Key Insights from EDA
Top Categories: Groceries drives the highest total demand
Sell-Through Rate: Averages ~0.438 across valid rows, highest in Clothing (~0.516) and lowest in Furniture (~0.366)
Promotional Lift: Mean demand increases significantly when Promotion == 1 (~123.27) compared to Promotion == 0 (~95.03).
Seasonality: Summer exhibits higher average demand across all four regions compared to other seasons.
Data Edge Case: There are 406 rows where Inventory Level == 0, which produce NaN/infinite values when calculating sell_through_rate.
************************************************
Clone the Repository
Install Dependencies
pip install -r requirements.txt
(Core packages: pandas, numpy, matplotlib, seaborn, scikit-learn, xgboost, streamlit)
Run the Jupyter Notebook
Open and run the notebook to reproduce the EDA, feature engineering, and model training:
Launch the Streamlit Web App
streamlit run app.py
************************************************

Acknowledgements

Inspired by the tutorial Build a Demand Forecasting Model with Python & Machine Learning | Data Science Portfolio Project by Onur Baltaci.

License

This project is open source and available under the MIT License.
