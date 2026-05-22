# 📊 E-Commerce Intelligence Dashboard
### Fashion D2C · Marketplace Analytics · FY 2024

> An end-to-end business analytics project simulating the data operations of a fashion D2C brand across 5 Indian marketplaces — built to demonstrate
Founders Office-level thinking: from raw data to actionable business recommendations.

---

  Business Problem

Fashion D2C brands selling across Myntra, Amazon, Ajio and other marketplaces face a core challenge: **GMV is vanity, net profit is sanity.
Platform fees (18–20%), return rates (10–15%), and deep discounting erode margins invisibly. This dashboard answers 5 questions leadership actually cares about:

| # | Question |
|---|---|
| 1 | Which categories are driving growth and which are destroying margin? 
| 2 | Which marketplace is actually profitable after platform fees and logistics? 
| 3 | Are we discounting ourselves to death? 
| 4 | Where is demand concentrated geographically  and are we missing markets? 
| 5 | What should leadership prioritise next? 

---

 Dataset Overview

| Attribute | Detail |
|---|---|
| **Total Orders**  2,000 
| **Order Period**  Jan 2024 – Dec 2024 (FY 2024) 
| **Categories**  T-Shirts, Shirts, Joggers, Shorts, Hoodies, Jackets, Trousers 
| **Channels**  Myntra, Amazon, Ajio, Direct Website, Nykaa Fashion 
| **Cities**  Bengaluru, Mumbai, Delhi, Hyderabad, Chennai, Pune, Kolkata, Ahmedabad 
| **Fields**| Order ID, Date, SKU, Category, Channel, City, Qty, MRP, Discount %, Selling Price, Revenue, COGS, Gross Profit, Order Status 
| **Note**  Synthetically generated dataset modelled on Indian fashion D2C transaction structures 

**Key Metrics (Delivered Orders)**

- 💰 Total GMV: ₹31.8L
- 📦 Orders Fulfilled: 1,416 of 2,000
- 🎯 Avg Order Value: ₹2,248
- 📈 Gross Margin: 57.4%
- 🔄 Return Rate: 14.6% (industry benchmark: ~12%)

---

 Dashboard Sheets

### 📊 Dashboard
Executive summary view — KPI cards, channel revenue snapshot, category snapshot. Designed for a Founders Office audience: key answers 
visible in 30 seconds, drill-down available in subsequent sheets.

### 📦 Category Analysis
- Revenue, COGS, Gross Profit per category
- Avg Discount %, Avg Selling Price, AOV, Realization %
- Gross Margin color-coded: 🟢 ≥50% · 🟡 42–50% · 🔴 <42%
- Bar chart: Revenue vs Gross Profit by Category

### 💰 Channel P&L
Full P&L per marketplace — not just revenue:
- Platform fees deducted (Myntra/Nykaa: 20%, Amazon/Ajio: 18%, Direct: 5%)
- Logistics costs modelled
- Net Margin color-coded by profitability
- Key finding: Direct Website net margin is ~12–15pts higher than Myntra

### 📈 Monthly Trend
- Month-on-month revenue and GP trend
- MoM growth % (green = growth, red = decline)
- Quarterly rollup summary
- Seasonality patterns identified for inventory planning

### 🌆 City Analysis
- Revenue, AOV, GM % by city
- Category mix by top 3 cities (Bengaluru, Mumbai, Delhi)
- Geo-specific demand patterns for personalised merchandising

### 💡 Recommendations
Strategic recommendations derived from the data analysis:

| # | Initiative | Priority | Est. Impact |
|---|---|---|---|
| 1 | D2C Channel Scale-Up | 🔴 HIGH | ₹2–3L net profit unlock |
| 2 | Discount Floor Policy | 🔴 HIGH | 3–5pt GM improvement |
| 3 | Return Rate Reduction | 🔴 HIGH | 2–3pt return reduction |
| 4 | Q4 Inventory Planning | 🟡 MEDIUM | ₹4–6L Q4 GMV uplift |
| 5 | Geo-Personalised Merch | 🟡 MEDIUM | 8–12% CTR improvement |
| 6 | Category Portfolio Fix | 🟢 QUICK WIN | AOV +₹150/order |

---

## 🛠 Tools Used

| Tool | Usage |
|---|---|
| Python | Synthetic dataset generation and Excel file automation (pandas, numpy, openpyxl) |
| Advanced Excel** | Dashboard design, P&L modelling, conditional formatting, pivot analysis, charting |

---

## 💡 Key Insights

1. Direct Website** has only 5% platform fee vs 18–20% on marketplaces — shifting 15% of Myntra volume to D2C could unlock ₹2–3L in additional annual net profit
2. Jackets & Hoodies** have the highest AOV (₹2,999 / ₹1,999 MRP) but are discounted >22% on average — a discount floor policy is the single biggest margin lever available
3. Return rate of 14.6%** exceeds the ~12% industry benchmark — top-returned SKUs need size guide and photography audits across all channels
4. Q4 demand spikes 2x** for Jackets and Hoodies — inventory builds must begin 10–12 weeks prior to the festive season
5. Mumbai over-indexes on formal wear**, Delhi on winterwear — geo-personalised merchandising can improve CTR by 8–12%

---

## 📌 About This Project

Built as part of independent research into marketplace operations and D2C business analytics for the Indian fashion industry. The dataset is synthetically generated to mirror real-world fashion e-commerce transaction structures — designed to demonstrate domain understanding, not to represent any specific company's data.


