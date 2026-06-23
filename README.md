Supply Chain & Inventory Analytics Dashboard
Project Overview

Supply chain management plays a critical role in ensuring product availability, minimizing operational costs, and maximizing profitability. Businesses must continuously monitor inventory levels, supplier performance, logistics costs, and product demand to maintain an efficient and resilient supply chain.

This project analyzes supply chain and inventory data to uncover key operational insights related to revenue generation, inventory management, supplier contributions, and logistics performance. Using Python, Pandas, Matplotlib, and Seaborn, the analysis provides actionable recommendations to improve supply chain efficiency and support data-driven decision-making.

Business Problem

Organizations often struggle with balancing inventory levels, reducing stockout risks, managing supplier relationships, and controlling shipping expenses. Poor supply chain decisions can lead to lost sales, excess inventory costs, and operational inefficiencies.

This project seeks to answer the following business questions:

Which product categories generate the most revenue?
Which product categories maintain the highest inventory levels?
Which suppliers contribute most to business performance?
Are there inventory risks that could impact operations?
How do stock levels influence revenue generation?
What opportunities exist for supply chain optimization?
Dataset Information
Dataset Name

Supply Chain Analysis Dataset

Dataset Statistics
Metric	Value
Total Records	100
Total Features	24
Missing Values	0
Data Quality Status	Clean
Dataset Features

The dataset contains information related to:

Product Type
SKU
Product Price
Availability
Products Sold
Revenue Generated
Customer Demographics
Stock Levels
Lead Times
Order Quantities
Shipping Times
Shipping Carriers
Shipping Costs
Supplier Name
Location
Production Volumes
Manufacturing Costs
Inspection Results
Defect Rates
Transportation Modes
Logistics Costs
Tools and Technologies
Programming Language
Python
Development Environment
Google Colab
Libraries Used
Pandas
NumPy
Matplotlib
Seaborn
Project Workflow
1. Data Collection

Imported the supply chain dataset into Google Colab for analysis.

2. Data Exploration

Performed an initial assessment of:

Dataset dimensions
Data types
Statistical summaries
Missing values
3. Data Cleaning
Verified data quality
Checked for null values
Confirmed dataset completeness
4. Feature Engineering

Created an inventory risk classification:

High Risk Inventory
Low Risk Inventory

Based on median stock levels.

5. Exploratory Data Analysis (EDA)

Analyzed:

Product revenue performance
Inventory levels
Supplier contributions
Shipping costs
Revenue-to-stock relationships
Inventory risk patterns
6. Data Visualization

Built visualizations to communicate supply chain trends and business insights.

7. Business Intelligence Reporting

Generated strategic recommendations for inventory optimization and operational improvement.

Key Performance Indicators (KPIs)

The following KPIs were analyzed:

Revenue Metrics
Total Revenue
Revenue by Product Type
Revenue by Supplier
Inventory Metrics
Average Stock Levels
Inventory Risk Classification
Supplier Metrics
Top Revenue-Contributing Suppliers
Logistics Metrics
Shipping Cost Distribution
Operational Metrics
Revenue vs Stock Levels
Key Findings
1. Skincare Products Generate the Highest Revenue

Among all product categories, skincare products produced the highest total revenue.

Business Impact

The skincare category is the strongest contributor to overall business performance and should be prioritized for growth initiatives.

2. Cosmetics Hold the Highest Average Inventory Levels

Cosmetics maintain higher stock levels compared to skincare and haircare products.

Business Impact

The organization may be carrying excess inventory, resulting in higher storage and holding costs.

3. Inventory Risk Is Evenly Distributed

Inventory classification revealed a nearly equal split between high-risk and low-risk inventory items.

Business Impact

Several products may be vulnerable to stockouts if demand increases unexpectedly.

4. Supplier Performance Is Uneven

A small number of suppliers contribute a significant share of total revenue.

Business Impact

The business may be exposed to supplier concentration risk.

5. Revenue Does Not Strongly Depend on Stock Levels

The analysis showed no strong relationship between inventory quantity and revenue generation.

Business Impact

Maintaining excessive stock does not necessarily lead to increased sales.

6. Shipping Costs Vary Across Orders

Shipping expenses are spread across a broad range rather than concentrated at specific cost levels.

Business Impact

Transportation expenses represent a potential area for cost optimization.

Business Recommendations
Recommendation 1: Expand High-Performing Product Categories

Increase investment in skincare products through improved inventory planning and targeted marketing.

Expected Outcome

Higher revenue growth and improved profitability.

Recommendation 2: Optimize Inventory Levels

Review inventory policies for product categories with excessive stock levels.

Expected Outcome

Reduced carrying costs and improved inventory turnover.

Recommendation 3: Implement Automated Inventory Monitoring

Deploy inventory tracking systems to proactively identify low-stock products.

Expected Outcome

Reduced stockout risk and improved customer satisfaction.

Recommendation 4: Diversify Supplier Base

Reduce dependency on top-performing suppliers by expanding supplier relationships.

Expected Outcome

Improved supply chain resilience and reduced operational risk.

Recommendation 5: Improve Logistics Efficiency

Review shipping carriers and transportation methods to identify cost-saving opportunities.

Expected Outcome

Lower logistics expenses and improved operational margins.

Skills Demonstrated
Data Analytics
Data Cleaning
Data Exploration
Exploratory Data Analysis (EDA)
Data Visualization
Business Intelligence
Supply Chain Analytics
Inventory Analysis
Supplier Performance Analysis
Revenue Analysis
Risk Assessment
Logistics Analysis
Technical Skills
Python
Pandas
NumPy
Matplotlib
Seaborn
Google Colab
Business Skills
KPI Development
Insight Generation
Data Storytelling
Strategic Recommendations
Decision Support Analytics
Project Structure
supply-chain-inventory-analytics/

│
├── data/
│   └── supply_chain_data.csv
│
├── notebooks/
│   └── Supply_Chain_Analytics_Dashboard.ipynb
│
├── visuals/
│   ├── revenue_by_product.png
│   ├── stock_levels.png
│   ├── supplier_performance.png
│   ├── shipping_cost_distribution.png
│   ├── inventory_risk.png
│   └── revenue_vs_stock.png
│
└── README.md
Results

The analysis identified skincare as the highest-performing product category, highlighted inventory optimization opportunities, revealed supplier concentration risks, and demonstrated that inventory volume alone does not guarantee higher revenue. These findings can help businesses improve inventory planning, supplier management, and supply chain efficiency.

Conclusion

This project demonstrates how data analytics can be applied to supply chain management to improve operational efficiency, reduce inventory risks, and support strategic decision-making. Through exploratory analysis and visualization, the project provides valuable insights into product performance, supplier effectiveness, and logistics operations.

Author

Margaretmary Ajuruchi

Data Analytics Portfolio Project | Supply Chain & Inventory Analytics Dashboard
