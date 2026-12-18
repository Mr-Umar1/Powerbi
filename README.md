# Powerbi
An interactive Swiggy Sales &amp; Customer Analytics Power BI Dashboard analyzing order trends, top-performing restaurants, delivery performance, and revenue insights to support data-driven business decisions.
# 🍔 Food Delivery Operations Analytics | Power BI

An end-to-end **Power BI Business Intelligence Project** simulating a real-world food delivery platform (similar to Swiggy/Zomato) operating across multiple Indian cities. This project transforms raw transactional order data into an interactive, 4-page executive dashboard to track sales performance, restaurant revenue, delivery efficiency, order cancellations, and customer retention.

---

## 📌 Project Overview
- **Role:** Junior Data Analyst / Power BI Developer
- **Industry:** Food Delivery & E-commerce
- **Tools Used:** Microsoft Power BI Desktop, Power Query, DAX, Microsoft Excel
- **Dataset:** `Food_Delivery_Orders.xlsx` (1,000+ records)

---

## 🧹 1. Data Cleaning & Transformation (Power Query)
Before modeling, the raw Excel dataset was thoroughly cleaned and standardized in Power Query:
- Removed duplicate `Order_ID` records and checked for blank `Customer_ID` and missing `Restaurant_Name` values.
- Corrected all data types (`Order_Date` as Date, `Order_Time` & `Delivery_Time` as Time).
- Identified and handled invalid entries (zero/negative `Order_Amount`, invalid `Distance_KM`, and `Rating` values outside 1–5).
- Standardized restaurant names and city names for consistency.
- Validated delivery times for `Cancelled` and `Pending` orders and removed unnecessary columns.

---

## 🗂️ 2. Data Modeling (Star Schema)
Built a clean **Star Schema** data model with proper primary/foreign keys and one-to-many (`1:*`) relationships:
- **Fact Table:** `Fact_Orders`
- **Dimension Tables:** `Dim_Date` (dedicated calendar table for time intelligence), `Dim_Customer`, `Dim_Restaurant`, `Dim_City`, `Dim_Delivery_Partner`

---

## 🧮 3. Calculated Columns (DAX)
- **Delivery Duration (Mins):** Difference between `Order_Time` and `Delivery_Time`
- **Order Value Category:** Low (< ₹300), Medium (₹300–₹700), High (₹701–₹1,200), Premium (> ₹1,200)
- **Delivery Distance Category:** Short (< 3 KM), Medium (3–7 KM), Long (> 7 KM)
- **Order Time Category:** Breakfast (7–11 AM), Lunch (11 AM–4 PM), Evening (4–7 PM), Dinner (7–11 PM)
- **Delivery Performance:** Fast (< 25 min), Normal (25–40 min), Delayed (> 40 min)

---

## 📊 4. DAX Measures & Time Intelligence
Created **20+ core DAX measures** alongside advanced analytical challenges:

### Core KPIs
- Total Orders, Total Revenue, Average Order Value (AOV), Average Rating
- Delivered Orders, Cancelled Orders, Pending Orders
- Cancellation Rate (%), Delivery Success Rate (%)
- Total Customers, Total Restaurants, Active Delivery Partners
- Average Delivery Time, Total Delivery Distance, Average Delivery Distance
- Max Order Amount, Min Order Amount, High Value Orders, High Rated Orders, Delayed Deliveries

### Advanced DAX Challenges
- Month-over-Month (MoM) Revenue Growth & Previous Month Revenue
- Year-to-Date (YTD) Revenue & Running Total of Monthly Revenue
- Top 5 Restaurants using `RANKX`
- Repeat Customer Percentage & Customer Retention Analysis
- Revenue Contribution % by City
- Average Delivery Time by Delivery Partner & Cancellation Rate by Restaurant

---

## 📈 5. Dashboard Pages & Features

### Pages Included
1. **Executive Overview:** Total Orders, Total Revenue, AOV, Average Rating cards, Monthly Revenue Trend, Order Status Donut, City-wise Orders, and Food Category Sales.
2. **Restaurant Performance:** Top 10 Restaurants by Revenue, Restaurant-wise Orders, Category-wise Revenue, Average Order Value, Rating Comparison, and Performance Ranking.
3. **Delivery Operations:** Average Delivery Time, Delayed Deliveries, Delivery Partner Performance, City-wise Delivery Time, Distance vs. Delivery Duration, Delivery Performance Category, and Hour-wise Order Volume.
4. **Customer & Order Analysis:** Total & Repeat Customers, Average Rating, Cancellation Rate, Payment Mode Analysis, Order Value Category, Rating Distribution, and Customer Order Details.

### Interactive Features
- **Slicers:** Date Range, City, Restaurant, Food Category, Payment Mode, Delivery Partner
- **Navigation & UX:** Page Navigation Buttons, Bookmarks, Dynamic Chart Titles, Conditional Formatting
- **Deep-Dive Analytics:** Restaurant & Customer Drill-through pages, Top N Restaurant Filter, Decomposition Tree, and Key Influencers visual

---

## 🔍 6. Key Business Insights
*(Apne actual dashboard ke data ke hisaab se neeche ke points update kar dein)*
- **Top Revenue City:** [City Name] contributes the highest share of total revenue.
- **Most Popular Category & Slot:** [Food Category] drives the highest sales, with peak ordering during **[Time Slot, e.g., Dinner 7–11 PM]**.
- **Top Restaurant:** [Restaurant Name] leads in total order volume.
- **Cancellation Rate:** Overall order cancellation rate stands at **[X]%**.
- **Delivery Efficiency:** [Delivery Partner] maintains the lowest average delivery time; distance strongly correlates with delivery delays in **[City Name]**.
- **Payment Preference:** **[UPI / Card / Cash / Wallet]** is the most preferred payment mode.
- **Customer Retention:** **[X]%** of total customers place repeat orders.

---

## 💡 7. Recommendations for Management
- Optimize delivery partner allocation during peak **[Dinner/Lunch]** hours to reduce delayed deliveries above 40 minutes.
- Review operations and order prep times for restaurants with ratings **below 3.0** and high cancellation rates.
- Introduce loyalty discounts and combo offers targeting **Medium-to-High value** customers to boost repeat order rate.

---

## 📷 Dashboard Preview
*(Yahan apne chaaro dashboard pages ke screenshots upload karke unka link lagayein)*
- `Executive Overview`
- `Restaurant Performance`
- `Delivery Operations`
- `Customer & Order Analysis`

---

## 📂 Repository Contents
- `Food_Delivery_Operations_Analytics.pbix` – Completed Power BI Dashboard
- `Food_Delivery_Orders.xlsx` – Cleaned Excel Dataset (1,000+ records)
- `README.md` – Project Documentation & Insights

---

*Built by **[Shaikh Umar Shaikh Rafique]** | Connect with me on [LinkedIn](www.linkedin.com/in/shaikh-umar-rafique-859810400)*
```[cite: 1]

---

### GitHub Topics (Tags)
`power-bi`, `dax`, `power-query`, `star-schema`, `data-analytics`, `food-delivery`, `dashboard`, `business-intelligence`, `portfolio-project`[cite: 1]FollowUp label="Kya aapko Power BI screenshots ke liye folder structure aur upload steps chahiye?" query="Haan, mujhe GitHub par dashboard screenshots aur .pbix file sahi se upload karne ka folder structure aur steps bata do.
