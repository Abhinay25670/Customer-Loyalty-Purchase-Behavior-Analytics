# Customer Shopping Behavior Analysis

## Overview

This project analyzes customer shopping behavior using transactional data from 3,900 purchases across various product categories. The analysis uncovers insights into spending patterns, customer segments, product preferences, and subscription behavior to guide strategic business decisions.

## Dataset

**Size:** 3,900 rows × 18 columns

**Key Features:**
- **Customer Demographics:** Age, Gender, Location, Subscription Status
- **Purchase Details:** Item Purchased, Category, Purchase Amount, Season, Size, Color
- **Shopping Behavior:** Discount Applied, Promo Code Used, Previous Purchases, Frequency of Purchases, Review Rating, Shipping Type

**Data Quality:** 37 missing values in Review Rating column (handled during preprocessing)

## Project Structure

The analysis follows a three-stage workflow:

### 1. Data Preparation & Cleaning (Python)

We used Python and pandas for initial data processing:
- Loaded and explored the dataset structure and summary statistics
- Imputed missing Review Rating values using median ratings per product category
- Standardized column names to snake_case for consistency
- Engineered new features including age groups and purchase frequency metrics
- Verified data consistency and removed redundant columns
- Exported cleaned data to PostgreSQL for SQL analysis

### 2. Business Analysis (SQL)

Performed structured analysis in PostgreSQL to answer key business questions:
1. Revenue comparison by gender
2. High-spending customers who use discounts
3. Top 5 products by customer rating
4. Shipping type analysis (Standard vs. Express)
5. Subscriber vs. non-subscriber spending patterns
6. Products most dependent on discounts
7. Customer segmentation (New, Returning, Loyal)
8. Top 3 products per category
9. Relationship between repeat purchases and subscriptions
10. Revenue contribution by age group

### 3. Visualization (Power BI)

Built an interactive dashboard in Power BI to present insights visually and enable dynamic exploration of the data.

## Key Technologies

- **Python:** pandas for data manipulation and preprocessing
- **PostgreSQL:** Structured querying and business analysis
- **Power BI:** Interactive dashboard and data visualization

## Business Recommendations

Based on the analysis, we recommend the following strategic actions:

1. **Boost Subscriptions:** Promote exclusive benefits and perks for subscribers to increase conversion rates
2. **Customer Loyalty Programs:** Implement rewards for repeat buyers to move them into the "Loyal" segment
3. **Review Discount Policy:** Balance promotional sales boosts with margin control to optimize profitability
4. **Product Positioning:** Highlight top-rated and best-selling products in marketing campaigns
5. **Targeted Marketing:** Focus marketing efforts on high-revenue age groups and customers who prefer express shipping

## Getting Started

### Prerequisites
- Python 3.x
- PostgreSQL
- Power BI Desktop
- Required Python libraries: pandas, SQLAlchemy, psycopg2 (for PostgreSQL connection)

### Installation

1. Clone this repository
2. Install required Python packages:
   ```bash
   pip install pandas sqlalchemy psycopg2-binary
   ```
3. Set up the PostgreSQL database and configure the password as described below.
4. Run the Python preprocessing script
5. Execute SQL queries in PostgreSQL
6. Open the Power BI dashboard file

### PostgreSQL password

Set `POSTGRES_PASSWORD` in the terminal before launching Jupyter.
Replace the placeholder with your local PostgreSQL password.

- Bash or Zsh: `export POSTGRES_PASSWORD='your-local-password'`
- PowerShell: `$env:POSTGRES_PASSWORD = 'your-local-password'`

## Future Enhancements

- Time series analysis to identify seasonal trends
- Predictive modeling for customer churn
- Market basket analysis for product recommendations
- A/B testing framework for discount strategies
