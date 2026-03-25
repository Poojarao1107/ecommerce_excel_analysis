# E-Commerce Returns & Revenue Analysis (2023–2024)

## Project Overview
This project analyzes e-commerce return behavior and its impact on revenue using Microsoft Excel.

The analysis focuses on identifying:
- High-return product categories
- Customer segments with higher return behavior
- The overall impact of returns on revenue

The goal is to connect return patterns with business decisions and highlight areas of potential revenue loss.

## Dashboard Preview
![Dashboard Preview](Dashboard.png)

## Dataset
The dataset contains order-level information, including:
- Product category
- Order date and return date
- Customer age
- Payment method
- Revenue and discount details

Note: This is a synthetic dataset downloaded from kaggle for analysis practice. The patterns observed may not fully reflect real-world behavior.

## Data Cleaning & Preparation
To ensure reliable analysis:
- A **Data Validity** column was created to classify records as "OK" or "Invalid"
- Some records had return dates earlier than order dates, leading to incorrect values
- These records were flagged as invalid instead of being removed
- Invalid records were excluded from all KPIs and analysis

### Calculated Fields
- Cleaned Days to Return
- Gross Revenue
- Net Revenue
- Discount %
- Returned Flag
- Year-Month (for trend analysis)
- Customer Segments (Youth, Adult, Middle Age, Senior)

## Key Metrics
- Total Orders: 10,000
- Valid Orders: 7,487
- Net Revenue: ₹55,71,254
- Return Rate: ~34%
- Average Order Value: ₹744
- Revenue Loss due to Returns: ₹19,06,627

### Data Quality Insight
- Invalid Records: 2,513 (25% of total data)
- Revenue associated with invalid records: ₹18,12,280.94

This highlights the importance of validating data before performing analysis.

## Key Insights
### Product-Level Returns
- Clothing and Books have the highest return rates
- Electronics and Home categories show more stable performance

This suggests issues like product fit, quality, or customer expectations.

### Customer Behavior
- Youth and Adult segments show higher return rates
- Middle Age and Senior segments generate more stable revenue

This indicates differences in purchasing behavior across age groups.

### Shipping and Payment Impact
- Next-Day Shipping has higher return rates
- Credit Card and Gift Card transactions show slightly higher returns

Faster delivery options may encourage more impulsive purchases.

### Trends Over Time
- Orders and revenue show steady growth
- Return rates fluctuate and show occasional spikes

This may indicate seasonal patterns in returns.

## Business Recommendations
- Improve product descriptions and sizing for high-return categories
- Target younger customers with better purchase guidance
- Review return policies for faster shipping options
- Address data quality issues to improve future analysis

## Limitations
- The dataset is synthetic and may not fully represent real-world scenarios
- The analysis is limited to one year of data
- Invalid records, although excluded, may still influence interpretation

## Conclusion
This project demonstrates how Excel can be used to:
- Clean and validate data
- Create calculated fields
- Build dashboards using PivotTables and slicers
- Generate insights that support business decision-making

## Skills Used
- Data cleaning and validation in Excel
- Creating calculated columns for analysis
- PivotTables and dashboard creation
- Business insight generation