📌 Bike Dataset Web Scraping & Data Analysis – README
✅ Project Overview

This project focuses on scraping detailed two-wheeler data from Bikekharido.in, followed by extensive data cleaning, feature engineering, and exploratory data analysis.
The goal is to understand trends in pricing, engine performance, mileage, speed, and brand-wise market segmentation across Indian bike and scooter models.

The final dataset includes structured information from 50+ bike brands and hundreds of bike models, extracted using Python and BeautifulSoup.

✅ Technologies Used

Python

Requests (for HTTP requests)

BeautifulSoup (bs4) (for HTML parsing)

Pandas (data cleaning & manipulation)

NumPy

Matplotlib & Seaborn (visualizations)

Plotly (advanced charts)

✅ Data Scraping Process

Extracted brand URLs from a predefined list of 50+ bike brands.

Sent GET requests using requests to each brand page on Bikekharido.in.

Parsed HTML content with BeautifulSoup to extract:

Model Name

Technical Details (engine, mileage, top speed, specs)

Price

Cleaned extracted values and stored them into Pandas DataFrame columns.

Removed HTML noise, special characters, and inconsistent formatting.

✅ Data Cleaning Steps

Removed unwanted characters: ₹, ,, *, cc, kmpl, kmph.

Handled missing values using median for numeric columns and mode for categorical features.

Dropped duplicate and null rows.

Converted scraped text into numeric datatypes (Price, Engine CC, Mileage, Top Speed).

Standardized column names, units, and data formats.

✅ Feature Engineering

Created multiple new columns from raw scraped text, including:

Engine-based Features:

Engine_Low_CC

Engine_High_CC

CC_Category (Low CC / High CC / Mixed CC)

Speed & Mileage:

Top_Speed_Value

speed_category (High_speed / Low_speed)

Mileage_Value

mileage_category (Good / Average)

Price:

Price_INR (numeric cleaned value)

price_range (Low / Medium / High)

Additional Categorical Features:

Brand, Series, Fuel_Type, model

These engineered features enabled deeper insights and easier visual analysis.

✅ Exploratory Data Analysis

Performed:

Univariate Analysis

Count plots for price_range, CC_Category, speed_category, mileage_category.

Pie charts for fuel type, brand share.

Bivariate Analysis

Scatter plots (Engine CC vs Mileage, Price vs Speed)

Boxplots (Price vs CC Category)

Cross-tab heatmaps

Multivariate Analysis

Pairplots

3D scatter plots

Treemaps & Sunburst charts

Parallel coordinate plots

These visualizations revealed relationships between price, performance, and brand positioning.

✅ Business Questions Addressed

Which price segments dominate the Indian bike market?

How does engine CC relate to mileage, speed, and price?

Which brands lead in low, mid, and premium segments?

How do electric bikes compare with petrol bikes?

Which models offer the best value for money?

✅ Key Insights

Low CC bikes dominate the dataset, reflecting high commuter-focused demand.

High CC bikes generally exhibit higher top speed and price.

Mileage has an inverse correlation with engine CC and price.

Electric bikes form a small but growing segment with competitive features.

Brand distribution shows strong presence of Bajaj, Hero, Honda, TVS, and Yamaha.

✅ Challenges Faced

Inconsistent HTML structure across brand pages.

Mixed units and inconsistent formatting of engine, speed, and mileage values.

Handling missing and malformed data.

Extracting numerical values from complex text fields.

Ensuring a scalable scraping loop across 50+ brand pages.
