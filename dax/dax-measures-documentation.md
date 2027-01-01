#Lotus Retail – DAX Measures Documentation

##Project Overview

This document presents the key DAX measures and calculations developed for the Lotus Retail Business Performance Analysis project using Power BI.

The measures support the analysis of sales performance, customer behaviour, regional performance, product performance, returns and seasonal trends.

##1. Sales Performance Measures

###Total Revenue

```Total Revenue = SUM(fact_order_details[line_total_revenue])```

###Total Orders

```Total Orders = DISTINCTCOUNT(fact_orders[order_id])```

###Total Cost

```Total Cost = SUM(fact_order_details[line_total_cost])```

###Gross Margin

```Gross Margin = [Total Revenue] - [Total Cost]```

###Gross Margin %

```Gross Margin % = DIVIDE([Gross Margin], [Total Revenue], 0)```

###Units Sold

```Units Sold = SUM(fact_order_details[quantity])```

###Average Daily Revenue

```Average Daily Revenue = DIVIDE([Total Revenue], DISTINCTCOUNT(dim_date[full_date]),0)```

##2. Customer Measures

###Total Customers

```Total Customers = DISTINCTCOUNT(fact_orders[customer_id])```

###Customer Count

```Customer Count = DISTINCTCOUNT(dim_customers_clean[customer_id])```

###Customer Order Count

```Customer Order Count = COALESCE(CALCULATE(DISTINCTCOUNT(fact_orders[order_id])),0)```

###New Customers

```New Customers = DISTINCTCOUNT(dim_customers_clean[customer_id])```

Additional customer calculations were developed to analyse cumulative customer registrations and classify customers by purchasing behaviour, including no orders, one-time customers and repeat customers.

##3. Regional and Store Measures

###Total Stores

```Total Stores = DISTINCTCOUNT(dim_stores[store_id])```

###Average Revenue per Store

```Average Revenue per Store = DIVIDE([Total Revenue],DISTINCTCOUNT(dim_stores[store_id]),0)```

Additional calculations were used to identify the top-performing and lowest-performing regions based on total revenue.

##4. Return Measures

###Total Returns

```Total Returns = DISTINCTCOUNT(fact_returns[order_id])```

###Return Amount

```Return Amount = SUM(fact_returns[return_amount])```

###Refunded Amount

```Refunded Amount = CALCULATE(SUM(fact_returns[return_amount]),fact_returns[return_status] = "Refunded")```

###Return Rate

```Return Rate = DIVIDE([Total Returns], [Total Orders], 0)```

##5. Seasonal and Time Calculations

###Ramadan Status

```Ramadan Status = IF(dim_date[is_ramadan] = 1, "Ramadan", "Non-Ramadan")```

###Weekend Status

```Weekend Status = IF(dim_date[is_weekend] = 1, "Weekend", "Weekday")```

These calculations support comparisons of revenue and order trends across Ramadan and non-Ramadan periods, as well as weekdays and weekends.

#Conclusion

DAX measures were developed to support interactive reporting and business analysis across the Lotus Retail dataset. They enabled the calculation of key performance indicators and helped translate transaction data into meaningful business insights.

#Tools Used: Power BI, DAX and Power Query.
