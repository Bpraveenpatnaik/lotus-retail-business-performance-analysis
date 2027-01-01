# Lotus Retail – Business Performance Analysis

## Project Overview

The Lotus Retail Business Performance Analysis project uses historical Egyptian retail data covering January 2022 to December 2024 to evaluate business performance and generate actionable insights.

The project was developed using Power BI, Power Query and DAX, covering the complete analytical workflow from data preparation and modelling to dashboard development and business recommendations.

## Business Objectives

- Evaluate overall sales and revenue performance.
- Analyse regional and store-level performance.
- Understand customer growth, loyalty and purchasing behaviour.
- Evaluate product performance, profitability and inventory distribution.
- Identify seasonal and time-based sales trends.
- Translate analytical findings into business recommendations.

## Tools and Technologies

- Power BI
- Power Query
- DAX
- Data Modelling
- Data Visualization
- Microsoft Excel / CSV

## Project Workflow

1. Data understanding and initial inspection.
2. Data cleaning and transformation using Power Query.
3. Data modelling using fact and dimension tables.
4. Development and validation of DAX measures.
5. Interactive dashboard development.
6. Business performance analysis and recommendations.

## Dashboard Overview

The project includes six interactive dashboard pages covering different aspects of retail business performance.

### 1. Executive Overview

Monitors key performance indicators, revenue trends, store performance and product category contribution.

![Executive Overview](screenshots/Executive.png)

### 2. Regional Performance

Evaluates revenue contribution across seven regions and 15 stores, including average revenue per store and geographical performance.

![Regional Performance](screenshots/Regional.png)

### 3. Customer Insights

Analyses customer growth, loyalty tier distribution, customer demographics and purchasing behaviour.

![Customer Insights](screenshots/Customer%20Insights.png)

### 4. Product Performance

Examines product revenue, category contribution, units sold, gross margin and inventory distribution.

![Product Performance](screenshots/Product%20Performance.png)

### 5. Seasonal and Time Analysis

Compares monthly revenue and order trends, Ramadan versus Non-Ramadan performance, and weekday versus weekend revenue.

![Seasonal and Time Analysis](screenshots/Seasonal%20and%20Time%20Analysis.png)

## Key Business Findings

| KPI | Result |
|---|---:|
| Total Revenue | EGP 45.35 Million |
| Total Orders | 12,000 |
| Registered Customers | 3,000 |
| Gross Margin | 21.39% |
| Active Products | 319 |

### Additional Insights

- Electronics generated approximately EGP 34.4 million in revenue.
- Clothing generated approximately EGP 11.0 million in revenue.
- Repeat customers represented approximately 92.4% of purchasing customers.
- Greater Cairo was the highest-performing region in the selected 2022 regional analysis.
- Average daily revenue was lower during Ramadan compared with Non-Ramadan days.

## Repository Structure

```text
lotus-retail-business-performance-analysis/
│
├── dax/
│   ├── README.md
│   └── dax-measures-documentation.md
│
├── power-bi/
│   ├── README.md
│   └── Power BI project file
│
├── report/
│   ├── README.md
│   └── Business Performance Analysis Report.pdf
│
├── screenshots/
│   ├── README.md
│   ├── Executive.png
│   ├── Regional.png
│   ├── Customer Insights.png
│   ├── Product Performance.png
│   └── Seasonal and Time Analysis.png
│
└── README.md
