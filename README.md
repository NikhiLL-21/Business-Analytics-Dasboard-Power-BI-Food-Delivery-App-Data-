# Business-Analytics-Dasboard-Power-BI-Food-Delivery-App-Data-
📊 Business Analytics Dashboard – Food Delivery App (Power BI)

This project is a Power BI Business Analytics Dashboard built using a Food Delivery dataset. It provides insights into orders, customers, restaurants, delivery performance, and revenue trends.

🚀 Project Overview

The dashboard helps stakeholders analyze:

📦 Order performance
💰 Revenue trends
🚚 Delivery efficiency
👥 Customer behavior
🍽️ Restaurant performance
🛠️ Tools & Technologies
Microsoft Power BI
Power Query (Data Cleaning & Transformation)
DAX (Data Analysis Expressions)
📂 Project Workflow
1. Data Preparation
Import dataset
Inspect columns
Clean and transform data in Power Query
2. Data Modeling
Create RestaurantID
Build:
Restaurants table
Orders table
Customers table
Date table
Define relationships
3. Feature Engineering
Create calculated columns
Build measures (KPI, customer, performance, time intelligence)
4. Dashboard Development
Build 5 report pages
Add slicers & interactions
Final formatting & UI improvements
🧮 Calculated Columns
🔹 Customer Table
FilterCity = 
VAR val = 'Customer'[city]
VAR wordCount = LEN(val) - LEN(SUBSTITUTE(val, " ", "")) + 1
RETURN
IF(
    ISBLANK(val) || wordCount > 4 || LEN(val) > 50,
    BLANK(),
    val
)
🔹 Restaurants Table
Cost Bucket =
SWITCH(
    TRUE(),
    Restaurants[CostForTwo] < 500, "Budget",
    Restaurants[CostForTwo] < 1000, "Mid Range",
    "Premium"
)
Rating Bucket =
SWITCH(
    TRUE(),
    Restaurants[Rating] >= 4.5, "Excellent",
    Restaurants[Rating] >= 4.0, "Good",
    Restaurants[Rating] >= 3.0, "Average",
    "Low"
)
🔹 Orders Table
Delivery Status =
IF(Orders[DeliveryTimeMins] > 45, "Late", "On Time")
Order Month = FORMAT(Orders[OrderDate], "MMM YYYY")
📏 Core Measures (DAX)
🔹 KPI Measures
Total Orders = COUNT(Orders[OrderID])

Total Revenue = SUM(Orders[OrderValue])

Avg Order Value = DIVIDE([Total Revenue], [Total Orders])

Avg Delivery Time = AVERAGE(Orders[DeliveryTimeMins])

Total Customers = DISTINCTCOUNT(Orders[CustomerID])

Total Restaurants = DISTINCTCOUNT(Restaurants[RestaurantID])
🔹 Order Status Measures
Delivered Orders =
CALCULATE([Total Orders], Orders[OrderStatus] = "Delivered")

Cancelled Orders =
CALCULATE([Total Orders], Orders[OrderStatus] = "Cancelled")

Cancellation % =
DIVIDE([Cancelled Orders], [Total Orders])

Late Orders =
CALCULATE([Total Orders], Orders[Delivery Status] = "Late")

Late Delivery % =
DIVIDE([Late Orders], [Total Orders])
🔹 Customer Measures
Repeat Customers =
COUNTROWS(
    FILTER(
        VALUES(Orders[CustomerID]),
        CALCULATE(COUNT(Orders[OrderID])) > 1
    )
)

Repeat Customer % =
DIVIDE([Repeat Customers], [Total Customers])

Orders Per Customer =
DIVIDE([Total Orders], [Total Customers])
🔹 Restaurant Performance Measures
Revenue per Restaurant =
DIVIDE([Total Revenue], [Total Restaurants])

Avg Rating = AVERAGE(Restaurants[Rating])

Avg Votes = AVERAGE(Restaurants[Votes])
🔹 Time Intelligence Measures
Revenue YTD = TOTALYTD([Total Revenue], DateTable[Date])

Orders YTD = TOTALYTD([Total Orders], DateTable[Date])

Revenue Previous Month =
CALCULATE([Total Revenue], DATEADD(DateTable[Date], -1, MONTH))

Revenue Growth % =
DIVIDE([Total Revenue] - [Revenue Previous Month], [Revenue Previous Month])
📊 Dashboard Pages
Overview Dashboard
Revenue Analysis
Customer Insights
Delivery Performance
Restaurant Performance
🎯 Key Insights Generated
Identify high-performing restaurants
Track late deliveries and cancellations
Analyze repeat customer behavior
Monitor revenue growth trends
Evaluate operational efficiency
📌 Future Enhancements
Add real-time data integration
Predictive analytics (ML models)
Geo-mapping of orders
Customer segmentation
📎 How to Use
Download the .pbix file
Open in Microsoft Power BI
Refresh dataset (if needed)
Explore dashboards using slicers
