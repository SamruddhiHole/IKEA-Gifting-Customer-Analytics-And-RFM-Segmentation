# IKEA-Gifting-Customer-Analytics-RFM-Segmentation

## 🛍️ IKEA Gifting: Customer Analytics & RFM Segmentation Dashboard

An interactive customer analytics and business intelligence project built to understand customer purchasing behaviour, identify high-value customers, analyse retention patterns, and identify potential churn risks using SQL, Python, and Power BI.

---

## 1. Project Overview / Purpose

The IKEA Gifting Customer Analytics Dashboard is an end-to-end data analytics project designed to analyse historical retail transaction data and uncover meaningful customer insights.

Using the Online Retail II dataset, which contains approximately 1.07 million transaction records across two years (December 2009 – December 2011), this project applies RFM (Recency, Frequency, Monetary) analysis to classify customers based on their purchasing behaviour and business value.

The primary objective is to help businesses move away from generic marketing strategies and adopt data-driven customer segmentation, targeted retention strategies, and more effective marketing decisions.

## 2. Tech Stack

The project was developed using the following tools and technologies:

- 🗄️ **SQL:** Used for data extraction, cleaning, deduplication, and transformation.
- 🐍 **Python:** Used for data processing, RFM calculations, customer segmentation, and churn identification.
- 📊 **Power BI Desktop:** Main business intelligence and data visualization platform used to develop the interactive dashboard.
- 🧮 **DAX:** Used for calculated measures, KPIs, and analytical calculations in Power BI.
- 🔄 **Power Query:** Used for data transformation and preparation within Power BI.
- 📁 **File Formats:** SQL, Python (.py), Power BI (.pbix), CSV, and project documentation.

## 3. Data Source

**Source:** Online Retail II Dataset – UCI Machine Learning Repository.

The dataset contains approximately 1,067,371 transaction records from a UK-based online retailer specializing in giftware and home decor.

The dataset includes information such as:

- Invoice Number
- Product Description
- Quantity Purchased
- Unit Price
- Customer ID
- Country
- Transaction Details

The dataset covers two years of historical retail activity, from December 2009 to December 2011.

This transaction-level data provides the foundation for analysing customer purchasing patterns, revenue contribution, customer value, and retention behaviour.

## 4. Features / Highlights

### • Business Problem

The business lacked a structured, data-driven understanding of its customer base.

Without proper customer segmentation, it was difficult to identify high-value customers, recognize customers showing signs of disengagement, and prioritize marketing and retention efforts.

Applying the same marketing strategy to every customer can lead to inefficient spending and missed opportunities to retain valuable customers.

Key business questions addressed:

- Who are the most valuable customers, and how much revenue do they contribute?
- Which customers have become inactive and may be at risk of churning?
- How does customer value and retention change over time?
- How do customer purchasing patterns differ across geographical markets?
- What marketing and retention actions should be taken for different customer segments?

### • Goal of the Dashboard

To develop an interactive customer analytics solution that:

- Identifies high-value customers through RFM segmentation.
- Analyses customer purchasing frequency and monetary contribution.
- Identifies potential churn risks using a 90-day inactivity threshold.
- Tracks customer value and retention trends.
- Supports targeted marketing and customer retention strategies.
- Converts raw transaction data into actionable business insights.

### • Walkthrough of Key Dashboard Pages

**1. Home & Navigation Page**

- Provides an entry point to the Power BI report.
- Offers navigation between the Business Overview and RFM Analysis pages.
- Creates a user-friendly dashboard experience.

**2. Business Overview Page**

- Presents an overall view of business performance and customer activity.
- Highlights important customer and revenue KPIs.
- Provides insights into customer value and purchasing trends.
- Supports geographical analysis of customer behaviour.

**3. RFM Analysis Page**

- Presents customer segmentation based on Recency, Frequency, and Monetary values.
- Classifies customers into six business segments.
- Helps identify valuable customers and customers requiring retention attention.
- Provides insights into customer engagement and potential churn risk.

### • Customer Segmentation

The project classifies customers into six segments using RFM analysis:

- 🏆 **Champions:** High-value customers with strong purchasing activity and significant revenue contribution.
- 💎 **Loyal:** Customers with consistent purchasing behaviour and moderate to high business value.
- ⚠️ **At Risk:** Previously valuable customers whose recent purchasing activity has declined.
- 🆕 **New:** Recently acquired customers who have not yet established repeat purchasing behaviour.
- 🔍 **Needs Attention:** Customers with moderate recency but relatively low purchase frequency.
- ❌ **Lost:** Customers showing prolonged inactivity and no meaningful recent purchasing activity.

### • Churn Identification

A fixed 90-day inactivity threshold is used to identify customers who have not made a purchase within the trailing 90 days.

This approach helps highlight inactive customers and supports targeted customer retention efforts.

**Note:** This project uses rule-based churn identification rather than predictive machine learning.

## 5. Business Impact & Insights

The dashboard is designed to support better business decisions in the following areas:

**Customer Retention:** Identify inactive and at-risk customers so retention teams can prioritize their engagement efforts.

**Marketing Optimization:** Develop targeted marketing strategies based on customer value and purchasing behaviour rather than applying a uniform approach.

**Revenue Analysis:** Understand which customer segments contribute the most revenue and where business value is concentrated.

**Customer Relationship Management:** Help CRM teams identify loyal customers, valuable customers, and customers requiring additional attention.

**Geographical Analysis:** Understand differences in customer value and churn risk across the geographical markets served.

**Data-Driven Decision Making:** Transform historical transaction records into meaningful insights that support marketing, CRM, and business leadership decisions.

## 6. Project Deliverables

- Cleaned and deduplicated transaction dataset.
- SQL scripts for data extraction and cleaning.
- Python scripts for RFM calculations and customer segmentation.
- Customer-level RFM scores and segment assignments.
- Customer churn identification using a 90-day inactivity threshold.
- Three-page interactive Power BI dashboard.
- Business insights and recommended actions for different customer segments.

## 7. Screenshots / Dashboard Preview

The project includes an interactive three-page Power BI dashboard.

**Dashboard Pages:**
1. Home & Navigation
2. Business Overview
3. RFM Analysis

*(https://github.com/SamruddhiHole/IKEA-Gifting-Customer-Analytics-RFM-Segmentation/blob/main/Power%20BI%20Screenshot/Business%20Overview-Customer.png)*

---

**Project Category:** Data Analytics | Customer Analytics | Business Intelligence

**Tools:** SQL | Python | Power BI | DAX

**Methodology:** RFM Analysis | Customer Segmentation | Rule-Based Churn Identification

## Business Value
The project helps transform raw retail transaction data into meaningful customer insights, enabling businesses to understand customer value, identify potential churn, improve customer retention, and make data-driven marketing decisions.

**Project Type:** End-to-End Customer Analytics & Business Intelligence
