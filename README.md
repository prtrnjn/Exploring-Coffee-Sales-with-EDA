# What Drives Coffee Sales? An Exploratory and Predictive Analysis

## 1. Project Overview

This project explores coffee sales data end‑to‑end: cleaning raw transactional data, performing exploratory data analysis (EDA), and building a baseline linear regression model to understand what drives sales performance.

The notebook is written as a narrative analysis, mixing business questions, visual exploration, and statistical reasoning. The goal is not just prediction, but insight.

## 2. Dataset

Source: Coffee_sales.csv

The dataset contains transactional‑level coffee sales data with variables covering:
- Order and transaction information
- Product‑level attributes
- Pricing and quantity
- Time‑based features (dates, months, trends)

## 3. Tools & Libraries
- Python
- Pandas & NumPy (data manipulation)
- Matplotlib & Seaborn (visualization)
- Scikit‑learn (linear regression modeling)

## 4. Analysis Workflow

### 4.1. Introduction & Problem Framing

The notebook starts with a clear framing of the business problem: understanding historical coffee sales patterns and identifying factors that influence revenue.

### 4.2 Data Loading & Sanity Checks
Key steps:
- Load the dataset
- Inspect shape, data types, and head of the table
- Check for missing values and obvious inconsistencies

This step ensures the analysis is built on reliable data.

### 4.3 Exploratory Data Analysis (EDA)

The EDA focuses on understanding what sells, when it sells, and how revenue is generated. Each visualization here is used to answer a specific business question rather than plotting for its own sake.

**(a) Product Popularity & Sales Mix**

The coffee popularity bar chart highlights a clear hierarchy in customer preferences. Milk‑based drinks dominate overall demand.

![Coffee_popularity](/Visualization/EDA/01_best_selling_coffees.png)

**Key observations:**

- Americano with Milk and Latte are the top‑selling items by a wide margin.
- Classic drinks like Espresso and Cortado have significantly lower order volumes, indicating a niche audience.


**(b) How much do customers usually spend per transaction?**

This chart shows the distribution of transaction values, with the median transaction amount highlighted to understand typical customer spending behavior.

![Transaction Amount Distribution](/Visualization/EDA/02_transaction_amount_distribution.png)

**Key observations:**
- Most transactions cluster between $25–$35, indicating a strong mid-range spend.
- The median transaction value (~$33) suggests customers usually buy more than just a basic coffee.
- Very low and very high transaction amounts are rare

**(c) Distribution of Transactions across the day**

This pie chart shows how customer transactions are split between morning, afternoon, and night.

![Distribution of Transactions Across the Day](/Visualization/EDA/03_transactions_by_time_of_day.png)


**Key observations:**
- Transactions are evenly distributed across the day.
- The afternoon has a slight edge, but no single time dominates.
- Revenue stability is not dependent on just morning rush hours.

**(d) Weekly Order Pattern**

Chart highlights how order volume varies across different days of the week.

![Orders by day of week](/Visualization/EDA/04_no_of_orders_for_each_day.png)

**Key observations:**
- Weekdays consistently outperform weekends.
- Tuesday and Friday show particularly strong demand.
- Sunday has the lowest order volume, suggesting reduced footfall or operating hours

**(e) Coffee preference by time of day**

Visualization breaks down which coffee types are most popular during morning, afternoon, and night.

![Coffee Preferences by Time of Day](/Visualization/EDA/05_coffee_popularity_during_time_of_day.png)

**Key observations:**
- Americano with Milk is most popular in the morning.
- Latte performs strongly in the afternoon and night.
- Customer preferences shift from stronger coffees earlier in the day to milk-based drinks later.

**(f) Revenue by Coffee Type**

This chart shows how total revenue is distributed across different coffee products.

![Revenue Contribution by Cofee Type](/Visualization/EDA/06_revenue_from_coffee_type.png)

**Key observations:**

- Latte and Americano with Milk together contribute nearly half of total revenue.
- High popularity directly translates into high revenue for these products.
- Niche drinks contribute smaller but stable revenue shares.

**(g) Average Coffee Prices**

This chart compares the average selling price of each coffee type.

![Average Price by Coffee Type](/Visualization/EDA/07_average_price_by_coffee_type.png)

**Key observations:**

- Espresso and Cortado are the lowest-priced items.
- Milk-based and specialty drinks command higher prices.

**(h) Hourly Customer Traffic**

This chart shows how order volume changes hour-by-hour throughout the day.

![Hourly Customer Traffic Patterns](/Visualization/EDA/08_hourly_customer_traffic.png)


**Key observations:**
- Traffic peaks during morning hours (8–11 AM).
- Afternoon demand remains steady.
- Night traffic declines but does not disappear, indicating extended demand

**(i) Long-Term Sales Trend**

This time-series plot shows daily order volume across the full time period.

![Long-Term Sales Trend Over Time](/Visualization/EDA/09_sales_trend.png)

**Key observations:**
- Overall upward trend, indicating growth.
- Increased volatility over time suggests scaling demand.
- No prolonged downturns, pointing to stable customer retention.

**(j) Monthly Sales Trend for 2024**

This chart aggregates order volume by month to reveal seasonality.

![Monthly Sales Trend for 2024](/Visualization/EDA/10_monthly_sales_trend.png)

**Key observations:**
- Sales steadily increase from spring to fall.
- October records the highest sales volume.
- A dip toward year-end suggests possible seasonal or holiday effects

**(k) Quartely Revenue**

This chart summarizes total revenue generated in each quarter of 2024.

![Quarterly Revenue Growth in 2024](/Visualization/EDA/11_quarterly_revenue_2024.png)

**Key observations:**
- Strong quarter-over-quarter growth.
- Q4 significantly outperforms earlier quarters.
- Indicates either seasonal demand, business expansion, or both.

### 4.4 Predictive Models

The modeling section focuses on building simple, interpretable baseline models rather than optimizing for prediction accuracy. The intent is to test whether time of day alone meaningfully explains sales behavior.

**(a) Feature Engineering**

For this analysis, feature engineering was deliberately kept minimal to preserve interpretability.

Key steps:

- Extracted hour of day from transaction timestamps.

- Aggregated sales amount at the hourly level.

- Ensured numerical consistency and removed non-informative fields.

No categorical encoding or interaction terms were introduced at this stage, as the goal was to isolate the effect of time.

**(b) Modeling Approach**

Two models were built and compared.

 **Baseline Linear Regression:** A simple linear regression model was trained using hour of day as the sole predictor and sales amount as the target.

Purpose:

- Establish a baseline relationship between time of day and sales.

- Serve as a reference point for more flexible models.

Model outputs:

- R² score: 0.021

- Mean Squared Error (MSE): 22.39

- Actual vs predicted sales plot

**Polynomial Regression:** To account for potential non-linear patterns in customer behavior, a polynomial regression model was trained using transformed hour features.

Purpose:

- Capture curved or peak-based demand patterns across the day.

- Evaluate whether non-linearity improves explanatory power.

Model outputs:

- R² score: 0.028765
- Mean Squared Error (MSE) : 22.218

- Fitted polynomial curve over hourly sales

**(c) Model Interpretation**

The results from both models point to the same conclusion.

Key findings:

- Both models show very low R² values, explaining less than 3% of the variance in sales.

- The polynomial model performs only marginally better than the linear model.

- Even with added flexibility, time of day alone fails to explain sales behavior.

Interpretation:

- Hour of day is not a strong standalone predictor of sales amount.

- Sales are likely driven by a combination of factors such as coffee type, order composition, weekday vs weekend, customer preferences.

### 5. What I Learned

Working through this project strengthened both my technical and analytical skills across the data analytics workflow.

**Data Analysis & Exploration**
 - Learned to clean, inspect, and summarize real-world transactional data using pandas.
 - Practiced handling datetime features creating engineered variables like is_weekend and coffee_time_combo.
 - Explored univariate and bivariate relationships through visualizations with matplotlib and seaborn.

**Exploratory Data Analysis (EDA)**
 - Identified patterns in customer behavior  and spendings.
 - Compared numerical and categorical variables effectively using grouping,aggregation and visual summaries.

**Predictive Modeling**
 - Built and evaluated Linear Regression and Polynomial Regression models using scikit-learn.
 - Discovered that feature selection is crucial i.e using just one feature (hour_of_day) may not provide predictive value.

**Data Interpretation & Communication**
 - Interpreted statistical results in plain language.
 - Practiced turning quantitative analysis into actionable insights.
 - Structured findings clearly using markdown for storytelling turning analytics into a narrative.

**Future Development Goals**
 - Build a multiple linear Regression model.
 - Explore Random Forest Regressor and Decision Tree Regressor for non-linear and interaction effects.
 - Create aggregated sales analysis (hourly/daily) for trend-based forecasting.
 - Develop interactive visual dashboards (using Power BI, Tableau, or Streamlit) to present results dynamically.

 ### 6. Conclusion

With this project, I  took raw transactional data and turned it into insights through EDA and predictive modeling.
By applying Python, pandas, and scikit-learn, I built regression models, learned to interpret statistical outcomes, and understood the limitations of single-feature prediction.
The project  has taught be how to think like a data anlyst and beyond by showcasing end-to-end data analysis skills from data preparation to modeling, visualization, and insight communication.












































































