# Project Notes: Data Cleaning and Initial Exploratory Analysis

## 1. Data Loading and Inspection
- **Dataset Dimensions:** The dataset contains exactly 2,823 rows and 25 columns.
- **Initial Columns & Structure:** The columns include sales transactional data (SALES, QUANTITYORDERED, PRICEEACH), time tracking (ORDERDATE, QTR_ID, MONTH_ID, YEAR_ID), product info (PRODUCTLINE, PRODUCTCODE), and customer logistics (CUSTOMERNAME, COUNTRY, ADDRESSLINE1, ADDRESSLINE2).

## 2. Data Cleaning Steps
- **Data Type Conversion:** The `ORDERDATE` column originally loaded as a generic text string (`object`). It was successfully converted into a proper `datetime64` format to enable robust time-series filterings.
- **Missing Value Handling:** 
  - `ADDRESSLINE2` was missing approximately 71% of its values.
  - `STATE` was missing approximately 29% of its values.
  - `POSTALCODE` was missing approximately 15% of its values.
  *All missing values in these columns were systematically filled with the placeholder string `"Unknown"` to keep data complete.*
- **Duplicate Records:** A scan was performed across all rows; 0 complete duplicate rows were found in this dataset.

## 3. Summary Statistics and Descriptive Counts
- **Sales Figures (`df['SALES'].describe()`):**
  - Minimum single-order item value: $482.13
  - Maximum single-order item value: $14,082.80
  - Average (Mean) sales value: $3,553.89
  - Median sales value: $3,184.83
- **Order Status Distribution (`value_counts()`):** 
  - Over 92.7% of all recorded orders are successfully marked as `"Shipped"`. The remaining small percentage consists of Cancelled, Resolved, On Hold, In Process, or Disputed orders.
- **Yearly Volumes:** 
  - 2004 was the highest volume year with 1,345 transactions.
  - 2003 recorded 1,000 transactions.
  - 2005 recorded 478 transactions (reflecting partial year data).

## 4. Key Business Insights
1. **Strong Fulfillment Health:** With a 92.7% shipping success rate, the backend supply chain and order fulfillment pipelines are highly reliable.
2. **Product Dominance:** The core revenue and transaction driver is heavily anchored by the "Classic Cars" product line.
3. **Core Geographic Target:** The United States represents the single largest consumer market by order volume, making it the highest priority for marketing focus.
