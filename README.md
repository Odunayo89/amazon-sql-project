# Amazon Product Insights and SQL Analysis Using PostgreSQL

## Project Overview

This project explores Amazon India electronics product data using PostgreSQL to uncover insights related to product ratings, pricing, customer reviews, brand performance, inventory availability, and product value.

The project demonstrates an end-to-end SQL analytical workflow, including data cleaning, exploratory data analysis, aggregations, joins, subqueries, Common Table Expressions (CTEs), window functions, ranking, and query performance analysis.

The objective was to transform raw e-commerce product data into meaningful insights that could support product comparison, pricing analysis, brand evaluation, and purchasing decisions.

---

## Business Objectives

The analysis addresses the following business questions:

- Which products have the highest customer ratings?
- Which products are currently available for purchase?
- Which brands have the highest average ratings?
- How are products distributed across price categories?
- Which brands have the most products and customer reviews?
- How do individual products perform relative to their brand averages?
- Which products provide the best value relative to their price?
- How can products be ranked by ratings and customer engagement?

---

## Dataset Description

The dataset contains approximately **9,300 Amazon electronics product records**.

### Key Variables

| Column | Description |
|---|---|
| `Product_Name` | Product title containing brand and product information |
| `Price` | Listed selling price |
| `Rating` | Average customer rating on a 1–5 scale |
| `Review_Count` | Number of customer reviews |
| `ASIN` | Unique Amazon product identifier |
| `Product_URL` | Product listing URL |
| `Availability` | Product availability status |

---

## Tools & Technologies

- **PostgreSQL** – SQL querying and analytical processing
- **SQL** – Data cleaning, transformation, analysis, and aggregation
- **GitHub** – Version control and project documentation

---

## SQL Skills Demonstrated

### Data Cleaning
- `TRIM()`
- `NULLIF()`
- `COALESCE()`
- Type casting
- Handling missing and invalid values

### Data Analysis
- `COUNT()`
- `SUM()`
- `AVG()`
- `GROUP BY`
- `HAVING`
- `ORDER BY`
- Conditional logic using `CASE`

### Advanced SQL
- Common Table Expressions (CTEs)
- Subqueries
- Correlated subqueries
- `INNER JOIN`
- `FULL JOIN`
- Window functions
- `RANK()`
- `PARTITION BY`

### Data Transformation
- String parsing with `split_part()`
- Brand extraction from product names
- Price categorization
- Product ranking
- Analytical table creation

### Query Performance
- Query execution plan analysis using `EXPLAIN`

---

## Project Analysis

### 1. Product Rating Analysis

Identified the highest-rated products by sorting products based on customer ratings.

**SQL techniques:**
- Sorting
- `LIMIT`
- Data cleaning
- Numeric conversion

### 2. Inventory Availability Analysis

Filtered products currently listed as in stock to examine product availability.

**SQL techniques:**
- `WHERE`
- Filtering categorical data

### 3. Brand Extraction

Extracted brand names from product titles using string functions and identified unique brands represented in the dataset.

**SQL techniques:**
- `DISTINCT`
- `split_part()`
- String manipulation

### 4. Product Pricing Analysis

Identified products priced between $50 and $200 and examined product pricing distributions.

**SQL techniques:**
- `BETWEEN`
- Sorting
- Filtering

### 5. Overall Dataset Metrics

Calculated the total number of products and the average customer rating across the dataset.

**SQL techniques:**
- `COUNT()`
- `AVG()`

### 6. Brand Performance Analysis

Compared brands based on average customer ratings and identified brands with average ratings of at least 4.2.

**SQL techniques:**
- `GROUP BY`
- `AVG()`
- `HAVING`

### 7. Brand-Level Summary

Created a brand-level summary containing:

- Number of products
- Average product price
- Average customer rating
- Total customer reviews

This analysis provides a structured comparison of brand performance and customer engagement.

### 8. Product-to-Brand Comparison

Compared individual product ratings against their respective brand averages to identify products performing above their brand-level rating benchmarks.

**SQL techniques:**
- Correlated subqueries
- Aggregation
- String-based brand matching

### 9. Price Segmentation

Categorized products into three pricing groups:

| Category | Price Range |
|---|---|
| Budget | Below $50 |
| Standard | $50–$200 |
| Premium | Above $200 |

Analyzed the distribution of products across price categories.

**SQL techniques:**
- `CASE`
- `GROUP BY`
- Aggregation

### 10. Product Ranking

Created product rankings based on customer ratings and review counts.

Analyses included:

- Ranking products within each brand by rating
- Ranking products overall by review count
- Identifying top-rated products
- Creating a reusable top-products table

**SQL techniques:**
- `RANK()`
- `OVER()`
- `PARTITION BY`
- Window functions

### 11. Advanced SQL Analysis

Used advanced SQL techniques to explore product and brand relationships.

Analyses included:

- Products priced above the overall average price
- Products rated above their brand's average rating
- Brand-level average price and rating using CTEs
- Top brands ranked by average rating
- Product-brand relationships using joins
- Brand lookup table creation

**SQL techniques:**
- Subqueries
- Correlated subqueries
- CTEs
- `INNER JOIN`
- `FULL JOIN`

### 12. Product Value Analysis

Developed a simple product value score based on customer rating relative to product price.

\[
\text{Best Value Score} = \frac{\text{Rating}}{\text{Price}}
\]

Products were ranked by this score to identify highly rated products relative to their listed prices.

**SQL techniques:**
- Calculated columns
- `NULLIF()`
- Sorting
- Filtering

---

## Key Analytical Questions

The project explored the following questions:

1. What are the 20 highest-rated products?
2. Which products are currently in stock?
3. What unique brands are represented in the dataset?
4. Which products fall within the $50–$200 price range?
5. What is the average rating across all products?
6. How many products are in the dataset?
7. Which brands have the highest average ratings?
8. Which brands have an average rating of at least 4.2?
9. Which brands have the most products, highest average prices, and most customer reviews?
10. How do product ratings compare with their respective brand averages?
11. How are products distributed across Budget, Standard, and Premium price categories?
12. Which products rank highest based on rating and review count?
13. Which products are priced above the overall average?
14. Which brands have the highest average product ratings?
15. How do products rank within individual brands?
16. Which products have the highest customer review counts?
17. How can product names be standardized and analyzed using string functions?
18. Which product names begin with numeric characters?
19. How can query execution plans be evaluated using `EXPLAIN`?
20. Which products have the highest rating-to-price value scores?

---

## Business Insights & Applications

The analysis framework can support several business applications:

### Product Selection
Identify highly rated products for potential purchasing or product recommendation strategies.

### Brand Evaluation
Compare brands based on product ratings, pricing, product volume, and customer engagement.

### Pricing Analysis
Understand the distribution of products across budget, standard, and premium price ranges.

### Customer Engagement
Use review counts as an indicator of customer engagement and product popularity.

### Competitive Analysis
Evaluate products relative to competing products within the same brand and across the broader marketplace.

### Value-Based Purchasing
Compare ratings relative to price to identify products that may offer attractive value.

---

## Repository Structure

```text
Amazon-Product-Insights-SQL/
│
├── README.md
├── dataset/
│   └── electronics_data.csv
│
├── sql/
│   ├── data_cleaning.sql
│   ├── exploratory_analysis.sql
│   ├── brand_analysis.sql
│   ├── product_ranking.sql
│   ├── price_segmentation.sql
│   └── advanced_sql_analysis.sql
│
└── insights/
    └── business_insights.md
```

*Adjust this structure to match the actual files in your repository.*

---

## Conclusion

This project demonstrates the application of PostgreSQL SQL to real-world e-commerce data, progressing from data cleaning and exploratory analysis to advanced analytical techniques.

By combining aggregations, joins, subqueries, CTEs, window functions, ranking logic, and calculated metrics, the project transforms raw product listings into a structured analytical dataset for evaluating product quality, pricing, brand performance, customer engagement, and product value.

The project highlights practical SQL skills relevant to Data Analyst, Business Intelligence Analyst, and Data Analytics roles.

---

## Author

**Adekunle Ajiboye**

GitHub: [Odunayo89](https://github.com/Odunayo89)
