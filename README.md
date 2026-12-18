# 🏨 Hotel Booking Cancellation Analysis | Python Data Analysis

## 📌 Project Overview

This project focuses on analyzing hotel booking data to identify the key factors influencing reservation cancellations.

The objective is to understand customer booking behavior, explore cancellation patterns, analyze the relationship between room prices and cancellations, and provide actionable business recommendations to help hotels improve revenue and pricing strategies.

The analysis is performed using Python, with Exploratory Data Analysis (EDA) and data visualizations to uncover meaningful business insights.

## 🎯 Research Questions

1. What are the key variables that influence hotel reservation cancellations?
2. How can hotels reduce reservation cancellation rates?
3. How can hotels use booking data to improve pricing and promotional decisions?

## 💡 Hypotheses

1. Higher hotel room prices are associated with increased reservation cancellations.
2. Customers with longer waiting periods tend to cancel reservations more frequently.
3. A significant proportion of hotel reservations come through offline travel agents.

## 🛠️ Technologies & Libraries Used

- **Python** – Data analysis and processing.
- **Pandas** – Data cleaning, manipulation, and analysis.
- **Matplotlib** – Data visualization.
- **Seaborn** – Statistical data visualization.
- **Google Colab / Jupyter Notebook** – Development environment.

## 📂 Project Structure

```text
Hotel-Booking-Analysis/
│
├── Hotel Booking Analysis.ipynb
├── hotel_booking.csv
└── README.md
```

## 🔍 Project Workflow

### 1. Data Loading
- Imported the hotel booking dataset using Pandas.
- Explored the dataset structure, rows, columns, and data types.

### 2. Data Cleaning
- Converted reservation status dates into datetime format.
- Identified and handled missing values.
- Removed unnecessary columns such as company, agent, name, email, credit card, and phone number.
- Removed records containing missing values.
- Filtered out extreme ADR values above 5000.

### 3. Exploratory Data Analysis (EDA)

Performed analysis on the following areas:

- Overall hotel reservation cancellation percentage.
- Cancellation comparison between City Hotels and Resort Hotels.
- Average Daily Rate (ADR) analysis.
- Monthly booking and cancellation trends.
- Countries with the highest number of cancellations.
- Customer booking channels and market segments.
- Relationship between room prices and cancellation rates.

### 4. Data Visualization

Created visualizations using Matplotlib and Seaborn:

- Reservation status distribution.
- Hotel-wise cancellation comparison.
- Average Daily Rate trends for City and Resort Hotels.
- Monthly reservation and cancellation analysis.
- Monthly ADR analysis.
- Top 10 countries with the highest cancellations.
- Booking market segment distribution.
- Comparison of ADR between canceled and non-canceled reservations.

## 📊 Key Business Insights

- Approximately **37% of reservations were canceled** in the analyzed dataset after data cleaning.
- City Hotels received more bookings compared to Resort Hotels.
- August recorded high booking and cancellation activity.
- Portugal was identified as the country with the highest number of canceled reservations.
- Online Travel Agencies represented a significant booking channel.
- Higher Average Daily Rates were associated with increased cancellation activity in the analysis.

## 📈 Business Recommendations

1. **Improve Pricing Strategies:** Hotels should review pricing strategies and offer targeted discounts to reduce cancellations during high-price periods.

2. **Seasonal Promotions:** Resort Hotels can introduce special weekend and holiday discounts to attract customers and improve booking conversions.

3. **January Marketing Campaigns:** Hotels can introduce promotional campaigns and competitive pricing during January to encourage bookings.

4. **Improve Customer Experience:** Hotels should focus on improving service quality, particularly in locations with higher cancellation activity.

5. **Optimize Booking Channels:** Hotels should evaluate the performance of different market segments and booking channels to improve reservation conversion rates.

## 🎓 Skills Demonstrated

- Data Cleaning and Preprocessing
- Exploratory Data Analysis (EDA)
- Data Manipulation using Pandas
- Data Visualization
- Statistical Analysis
- Business Insight Generation
- Data-Driven Decision Making
- Python Programming

## 🔮 Future Improvements

- Build a machine learning model to predict hotel booking cancellations.
- Perform correlation and feature importance analysis.
- Develop an interactive Power BI dashboard.
- Analyze customer waiting periods and their relationship with cancellations.
- Create a revenue impact analysis based on cancellation patterns.
