# 📊 Business Sales Performance Analytics

A Power BI dashboard providing a comprehensive view of business sales performance across customers, products, markets, and time periods — built on a real-world online retail dataset.

![Dashboard Preview](Business_Sales_Performance_Analytics.png)

---

## 📌 Overview

This dashboard consolidates key sales metrics into a single interactive view, enabling quick identification of top-performing products and customers, revenue trends, and geographic market distribution.

| Metric | Value |
|---|---|
| 💰 Total Revenue | 9.75M |
| 🛒 Total Orders | 26K |
| 🏷️ Average Order Value | 376.36 |
| 👤 Total Customers | 4,373 |

---

## 📂 Dashboard Sections

### 1. KPI Cards
Four summary cards at the top display high-level business metrics at a glance — Total Revenue, Total Orders, Average Order Value, and Total Customers.

### 2. Top 10 Customers by Revenue
A horizontal bar chart ranking the top 10 customers by their total revenue contribution. Useful for identifying high-value accounts and prioritizing customer retention efforts.

### 3. Top 10 Products by Revenue
A bar chart showing the best-performing products by revenue. Key performers include:
- **DOTCOM POSTAGE** — highest revenue product
- **REGENCY CAKESTAND 3 TIER**
- **WHITE HANGING HEART T-LIGHT HOLDER**
- **PARTY BUNTING**
- **JUMBO BAG RED RETROSPOT**

### 4. Total Revenue by Month
A line chart tracking monthly revenue across January to December, revealing seasonal patterns. Revenue peaks significantly in **November**, driven by holiday demand.

### 5. Revenue by Market (Donut Chart)
Breaks down revenue share by country:

| Country | Share |
|---|---|
| 🇬🇧 United Kingdom | 88.12% (8.19M) |
| 🇳🇱 Netherlands | 3.06% (0.28M) |
| 🇮🇪 EIRE | 2.12% (0.2M) |
| 🇩🇪 Germany | — |
| 🇫🇷 France | — |
| 🇦🇺 Australia | — |

### 6. Sum of Revenue by Country (Map)
A geographic map visual showing revenue distribution across countries, with Europe as the dominant region.

---

## 🗄️ Data Source

**File:** `online_retail.xlsx`  
**Period:** December 2010 – December 2011  
**Source:** Online retail transaction records

### Dataset Stats

| Property | Value |
|---|---|
| Total Rows | 541,909 |
| Total Columns | 8 |
| Unique Invoices | 25,900 |
| Unique Products | 4,070 |
| Unique Customers | 4,372 |
| Countries Covered | 38 |

### Column Descriptions

| Column | Type | Description |
|---|---|---|
| `InvoiceNo` | Integer | Unique invoice number for each transaction |
| `StockCode` | String | Unique product/item code |
| `Description` | String | Product name and description |
| `Quantity` | Integer | Number of units purchased per transaction |
| `InvoiceDate` | DateTime | Date and time the invoice was generated |
| `UnitPrice` | Float | Price per unit in GBP (£) |
| `CustomerID` | Integer | Unique identifier for each customer |
| `Country` | String | Country where the customer is located |

### Data Quality Notes

- `Description` has **1,454 missing values** — handled during data preparation
- `CustomerID` has **135,080 missing values** — guest/anonymous transactions excluded from customer-level analysis
- Negative `Quantity` values represent returns/cancellations

---

## 💡 Key Insights

- The **United Kingdom** contributes over **88%** of total revenue, indicating heavy market concentration.
- Revenue peaks in **November**, showing strong seasonal demand during the holiday period.
- A small number of customers generate multiple orders, indicating **strong repeat purchasing behavior**.
- Top products like **DOTCOM POSTAGE** and **REGENCY CAKESTAND 3 TIER** drive a disproportionate share of revenue.

---

## ✅ Recommendations

1. **Expand into European markets** (Netherlands, Germany, France) to reduce reliance on the UK.
2. **Increase inventory and promotion** of top-selling products ahead of peak season.
3. **Prepare holiday campaigns** targeting November and December for maximum sales impact.
4. **Invest in customer loyalty programs** to retain high-value repeat buyers.

---

## 🛠️ Tools & Technologies

- **Dashboard:** Microsoft Power BI Desktop
- **Data Source:** `online_retail.xlsx` — Online retail transaction dataset
- **Visuals Used:** KPI Cards, Bar Charts, Line Chart, Donut Chart, Map Visual, Insights Panel

---

## 🚀 Getting Started

1. Clone this repository:
   ```bash
   git clone https://github.com/your-username/business-sales-analytics.git
   ```
2. Open `online_retail.xlsx` to explore the raw data.
3. Open the `.pbix` file in **Power BI Desktop**.
4. Update the data source path to point to your local copy of `online_retail.xlsx` if needed.
5. Refresh the data and explore the dashboard.

---

## 📁 Repository Structure

```
📦 business-sales-analytics
 ┣ 📊 Business_Sales_Performance_Analytics.pbix   # Power BI report file
 ┣ 📷 Business_Sales_Performance_Analytics.png    # Dashboard screenshot
 ┣ 📂 online_retail.xlsx                          # Source dataset (541,909 rows)
 ┗ 📄 README.md                                   # Project documentation
```

---

## 📄 License

This project is for educational and portfolio purposes. The dataset is based on the publicly available UCI Online Retail dataset. Feel free to fork and adapt it for your own use.
