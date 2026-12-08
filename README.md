# 🛒 Supermarket Sales Analytics & Interactive Power BI Dashboard

### Turning Retail Transaction Data into Meaningful Business Insights
## 📌 Project Overview

Retail sales data helps businesses understand customer purchasing behavior, monitor branch performance, and identify trends across product categories. When this information is organized and analyzed effectively, it supports smarter inventory management, targeted marketing, and strategic decision-making.

This project focuses on **Supermarket Sales Analytics** using Microsoft Power BI. It transforms supermarket transaction records into an interactive Power BI report to explore overall revenue, cost of goods sold (COGS), gross income, customer segments, payment preferences, and product line performance.

The final report contains **five interactive pages**: **Dashboard (Executive Summary), Customer Analysis, Branch Analysis, Yearly Sales Analysis,** and **Feedback & Insights**. Together, these pages provide a comprehensive overview of retail operations and allow users to explore key sales metrics in detail.
## 🎯 Key Performance Indicators (KPIs)

| Metric | Value | Description |
| :--- | :--- | :--- |
| 💰 **Total Sales** | **3.11M** (`31,09,759.63`) | Total revenue generated across all branches & cities |
| 📉 **Total COGS** | **2.96M** (`29,64,604.44`) | Total Cost of Goods Sold |
| 📈 **Total Gross Income** | **148.23K** (`1,48,230.22`) | Total gross margin earned |
| 📦 **Total Quantity Sold** | **54K** | Total product units sold across **9.793K** invoices |
| 🧾 **Average Order Value** | **317.55** | Average sales amount per transaction |
| 💹 **Average Profit Margin** | **3.37%** | Overall profit margin across branches |
| ⭐ **Average Customer Rating** | **7.01 / 10** | Overall customer satisfaction score |

---

## 📑 Dashboard Pages Breakdown
> **💡 Note:** Upload your 5 dashboard screenshots to a folder named `images` in your repository so they appear automatically below.

### 1️⃣ Dashboard (Executive Summary)
* **Core KPI Cards:** Displays Total Sales (`3.11M`), Total COGS (`2.96M`), Total Gross Margin (`148.23K`), and Average Rating (`7.01`).
* **Period-Wise Sales Trend:** Tracks monthly revenue from Jan 2019 to Apr 2019, peaking in **March 2019 (`1.08M`)** and **January 2019 (`1.05M`)**.
* **City & Customer Type Comparison:** Compares Member vs. Normal sales across **Yangon**, **Mandalay**, and **Naypyitaw**.
* **Product Line Performance:** Breaks down sales and gross income across 6 product lines, led by **Health and Beauty (`0.54M`)** and **Fashion Accessories (`0.53M`)**.
* **Payment Mode Distribution:** Shows an almost equal split between **Ewallet (`33.72%` / `1.05M`)**, **Cash (`33.36%` / `1.04M`)**, and **Credit Card (`32.92%` / `1.02M`)**.
* **Interactive Filter:** City-level slicer (`All`, `Mandalay`, `Naypyitaw`, `Yangon`).
### 2️⃣ Customer Analysis
* **Volume & Transaction KPIs:** Tracks **9.793K** total invoices, **54K** total quantity sold, and **7.01** average rating.
* **Payment Method by Invoices:**
  * **Credit Card:** `3.31K` invoices (`33.8%`)
  * **Cash:** `3.26K` invoices (`33.33%`)
  * **Ewallet:** `3.22K` invoices (`32.87%`)
* **Customer Type Split:** **Normal customers (`51.13%` / `1.59M`)** generate slightly more revenue than **Members (`48.87%` / `1.52M`)**.
* **Gender & Category Insights:** Compares Sales and Gross Income between **Female** and **Male** shoppers alongside average ratings by product line.

![Customer Analysis](images/page2_customer_analysis.png)
### 3️⃣ Branch Analysis
* **Branch Performance Summary Table:**

| Branch | City | Sum of Sales | Sum of COGS | Sum of Gross Income | Quantity Sold | Share of Qty |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Alex** | Yangon | `10,68,553.94` | `10,18,730.52` | `50,936.53` | `19K` | `34.32%` |
| **Giza** | Naypyitaw | `10,34,651.92` | `9,86,423.59` | `49,321.18` | `18K` | `33.54%` |
| **Cairo** | Mandalay | `10,06,553.77` | `9,59,450.33` | `47,972.52` | `17K` | `32.14%` |
| **Total** | **All** | **`31,09,759.63`** | **`29,64,604.44`** | **`1,48,230.22`** | **`54K`** | **`100%`** |

* **City & Product Line Breakdown:** Stacked bar chart comparing category performance across Yangon, Mandalay, and Naypyitaw.
* **Branch Comparison Visuals:** Side-by-side comparison of Sales, COGS, and Gross Income with interactive Branch slicers.
![Branch Analysis](images/page3_branch_analysis.png)

---

### 4️⃣ Yearly Sales Analysis
* **Monthly & Yearly Trend:** Tracks sales and gross income trajectories across months, highlighting the Q1 peak (`Jan–Mar 2019`) and partial April data (`0.03M`).
* **Daily Sales Granularity:** Bar chart displaying daily sales volume across Days **1 to 31** of the month.
* **Monthly Product Mix:** Stacked column chart detailing how all 6 product lines contribute to monthly revenue.
* **Multi-Select Slicers:** Interactive filters for **Product Line** and **Month** (`January` through `October`).

![Yearly Analysis](images/page4_yearly_analysis.png)
### 5️⃣ Feedback & Insights
* **Customer Type Satisfaction:** Equal average rating of **7.0 (50% / 50%)** across both **Member** and **Normal** customers.
* **Product Line Ratings:**
  * 🥇 **Electronic Accessories:** `7.1`
  * 🥈 **Health and Beauty:** `7.0`
  * 🥈 **Home and Lifestyle:** `7.0`
  * 🥈 **Sports and Travel:** `7.0`
  * 🥈 **Fashion Accessories:** `7.0`
  * 🥉 **Food and Beverages:** `6.9`
* **Executive Takeaways:**
  * **Top Performing Category:** *Food and Beverages* & *Electronic Accessories* generate strong sales and gross income.
  * **Branch & City Leader:** *Alex (Yangon)* leads overall sales (`10.68L`) and profit margin.
  * **Customer Feedback:** Overall average customer rating is **7.01/10**, reflecting consistent satisfaction across all segments.
## 💡 Key Business Insights & Recommendations

1. **Replicate Branch Alex's Success:** **Alex (Yangon)** leads in revenue (`10,68,553.94`) and unit volume (`19K`). Analyzing its inventory mix and promotional strategies can help boost performance in **Cairo (Mandalay)**.
2. **Maintain Multi-Channel Payment Support:** With **Ewallet (`33.72%`)**, **Cash (`33.36%`)**, and **Credit Card (`32.92%`)** performing nearly identically, maintaining seamless checkout options across all three payment modes is critical.
3. **Boost Loyalty Program Conversion:** **Normal customers (`51.13%`)** currently outspend **Members (`48.87%`)**. Introducing targeted membership rewards can convert repeat normal shoppers into loyal members.
4. **Enhance Food & Beverages Experience:** While *Food and Beverages* is a top revenue driver, it holds the lowest rating (`6.9`). Gathering targeted customer feedback in this category can improve overall satisfaction.

## 🛠️ Tools & Skills Demonstrated

* **Microsoft Power BI:** Data modeling, interactive report design, custom page navigation buttons, and dynamic slicers.
* **DAX (Data Analysis Expressions):** Calculated measures for Total Sales, COGS, Gross Income, Profit Margin (`3.37%`), Average Order Value (`317.55`), and Average Rating (`7.01`).
* **Data Visualization:** KPI cards, line charts, stacked bar/column charts, donut charts, and summary tables.
