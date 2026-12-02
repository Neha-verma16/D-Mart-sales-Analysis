<div align="center">

# 🛒 DMart Retail Sales Analysis Dashboard

### An interactive Power BI report turning retail sales data into clear, actionable insights

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-Measures-398048?style=for-the-badge)
![Data Visualization](https://img.shields.io/badge/Data%20Visualization-4C7A2B?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Completed-40A84F?style=for-the-badge)

</div>

---

## 📸 Dashboard Preview

<div align="center">

![DMart Sales Analysis Dashboard](dashboard.png)

*Main dashboard page: KPIs, category performance, state-wise revenue, payment and channel split, and monthly trends.*

</div>

---

## 📑 Table of Contents

- [🎯 Project Overview](#-project-overview)
- [❓ Business Questions Answered](#-business-questions-answered)
- [📊 Report Pages](#-report-pages)
- [📐 Key Metrics (DAX Measures)](#-key-metrics-dax-measures)
- [📈 Chart Explanations](#-chart-explanations)
- [🗂️ Dataset](#️-dataset)
- [🧰 Tools & Skills](#-tools--skills)
- [🎨 Design Choices](#-design-choices)
- [💡 Key Insights](#-key-insights)
- [🚀 How to Use](#-how-to-use)
- [📁 Repository Structure](#-repository-structure)
- [📬 Contact](#-contact)

---

## 🎯 Project Overview

This project analyses the sales performance of a **DMart-style retail business** using **Microsoft Power BI**. The report brings revenue, profit, orders and quantity together in one place, so a business user can see **what is selling, where, through which channel, and how profitable it is**, without writing a single query.

**Highlights**

- ✅ 4 report pages: KPIs, Charts, extra Chart view and a combined Dashboard
- ✅ 5 core DAX measures driving every KPI card
- ✅ Interactive slicers for **Sales Status** and **Store Format**
- ✅ Geographic, categorical, payment-based and time-based views
- ✅ Custom green theme and logo for a clean, branded look

---

## ❓ Business Questions Answered

| # | Question | Visual used |
|---|----------|-------------|
| 1 | How much revenue, profit and volume are we generating? | KPI cards |
| 2 | Which product categories sell the most? | Bar chart |
| 3 | Which states and cities bring in the most revenue? | Treemap, Funnel, Filled map |
| 4 | How do customers pay? | Donut chart |
| 5 | Which sales channel contributes the most? | Donut chart (share of total) |
| 6 | Which store format is the most profitable? | Pie chart |
| 7 | How does revenue move month by month? | Area chart |
| 8 | Which products give the best profit and margin? | Matrix / pivot table |

---

## 📊 Report Pages

### 1️⃣ KPI's
Headline numbers at a glance, shown as cards:

`💰 Total Revenue` · `🧾 Total Orders` · `📦 Total Quantity` · `📈 Total Profit` · `% Total Profit Percent`

### 2️⃣ Charts
Detailed breakdowns of the business:

- 📊 **Bar chart**: quantity sold by category
- 🗺️ **Filled map**: sales status by state
- 🍩 **Donut chart**: revenue by payment method
- 📋 **Pivot table**: product-wise quantity, profit and profit %
- 🌄 **Area chart**: revenue by order month

### 3️⃣ Chart_1
A second view focused on geography and format:

- 🌳 **Treemap**: revenue by state
- 🔻 **Funnel**: revenue by city
- 🥧 **Pie chart**: profit by store format
- 🌄 **Area chart**: revenue trend by order month

### 4️⃣ Dashboards ⭐
The final one-page executive view, combining everything above:

- Title banner: **DMART SALES ANALYSIS DASHBOARD**
- Five KPI cards across the top
- Slicers for **Sales Status** and **Store Format**
- Category bar chart, state treemap, payment donut, sales-channel donut
- Monthly revenue area chart (split by category) and product profit matrix

---

## 📐 Key Metrics (DAX Measures)

Every KPI card and chart in the report is powered by five core measures.

> ⚠️ **Note:** Replace the column names below (e.g. `Sales_Amount`, `Order_ID`) with the exact names in your `DMart Data_Set` table if they differ.

### 💰 Total Revenue
Adds up the sales value of every row in the current filter context.
```DAX
Total Revenue = SUM ( 'DMart Data_Set'[Sales_Amount] )
```

### 🧾 Total Orders
Counts the unique orders, so an order with several products is counted once.
```DAX
Total Orders = DISTINCTCOUNT ( 'DMart Data_Set'[Order_ID] )
```

### 📦 Total Quantity
Total number of units sold.
```DAX
Total Quantity = SUM ( 'DMart Data_Set'[Quantity] )
```

### 📈 Total Profit
Total profit earned across all sales.
```DAX
Total Profit = SUM ( 'DMart Data_Set'[Profit] )
```

### % Total Profit Percent
Profit margin as a share of revenue. `DIVIDE` is used instead of `/` so the report shows a blank rather than an error when revenue is zero.
```DAX
Total Profit Percent = DIVIDE ( [Total Profit], [Total Revenue], 0 )
```

### 🧠 Why these measures matter
| Concept | Where it shows up |
|---------|-------------------|
| **Filter context** | The same measure gives different results per state, category or month, depending on the visual it sits in |
| **Slicer interaction** | Choosing a Store Format or Sales Status recalculates every KPI instantly |
| **Reusable measures** | `Total Profit Percent` is built from two other measures, so logic is defined only once |
| **Percent of total** | The Sales Channel donut shows each channel's share of overall revenue, which in DAX terms is revenue divided by revenue with all filters removed |

Example of the percent-of-total logic used by the Sales Channel donut:
```DAX
Revenue % of Total =
DIVIDE (
    [Total Revenue],
    CALCULATE ( [Total Revenue], ALL ( 'DMart Data_Set' ) )
)
```

---

## 📈 Chart Explanations

Why each chart was chosen, and what it tells you:

| Chart | Fields used | What it shows | Why this chart |
|-------|-------------|---------------|----------------|
| 🔢 **KPI Cards** | Total Revenue, Orders, Quantity, Profit, Profit % | The five headline numbers of the business | Fast, scannable summary at the top of the page |
| 📊 **Bar Chart** | Category, Quantity | Which product categories sell the most units | Bars make ranking and comparison between categories easy |
| 🌳 **Treemap** | State, Total Revenue | Each state's revenue share, bigger block = more revenue | Shows part-to-whole across many states in a small space |
| 🗺️ **Filled Map** | State, Sales Status | Sales status across geographic regions | Reveals regional patterns that a table would hide |
| 🔻 **Funnel** | City, Total Revenue | Cities ranked from highest to lowest revenue | Highlights top contributors and the drop-off to smaller cities |
| 🍩 **Donut: Payment Method** | Payment_Method, Total Revenue | How revenue splits across payment types | Good for a small number of categories adding up to 100% |
| 🍩 **Donut: Sales Channel** | Sales_Channel, Revenue % of Total | Each channel's percentage of total revenue | Shows channel dependence at a glance |
| 🥧 **Pie Chart** | Store_Format, Profit | Profit contribution by store format | Compares a few formats as shares of one whole |
| 🌄 **Area Chart** | Order_Month, Total Revenue (and Category) | Monthly revenue trend, split by category on the dashboard | Shows growth, dips and seasonality over time |
| 📋 **Matrix / Pivot Table** | Product_Name, Quantity, Profit, Profit % | Product-level detail with margin | Gives exact numbers for drilling into individual products |
| 🎚️ **Slicers** | Sales_Status, Store_Format | Filters for the whole page | Lets viewers explore the data themselves |

### 🔄 How the visuals work together
- 🖱️ **Cross-filtering:** clicking a state in the treemap updates the category bars, payment donut and product matrix.
- 🎚️ **Slicers:** changing Store Format or Sales Status recalculates every KPI and chart on the page.
- 🔍 **Top to bottom reading:** KPIs give the "what", charts give the "where and how", and the product matrix gives the "which products".

---

## 🗂️ Dataset

The report is built on a single table, **`DMart Data_Set`**, with these fields:

| Field | Description |
|-------|-------------|
| `Category` | Product category |
| `Product_Name` | Individual product |
| `Quantity` | Units sold |
| `Profit` | Profit per record |
| `State` / `City` | Geographic location |
| `Store_Format` | Type of store |
| `Payment_Method` | How the customer paid |
| `Sales_Channel` | Channel through which the sale happened |
| `Sales_Status` | Status of the sale |
| `Order_Month` | Month of the order (time analysis) |

---

## 🧰 Tools & Skills

| Area | Details |
|------|---------|
| **Tool** | Microsoft Power BI Desktop |
| **Language** | DAX (calculated measures) |
| **Visuals** | Cards, Bar, Donut, Pie, Area, Treemap, Funnel, Filled Map, Matrix, Slicers |
| **Skills shown** | Data modelling, KPI design, dashboard layout, custom theming, interactive filtering |

---

## 🎨 Design Choices

- 🟢 **Green colour palette** (custom theme) that matches a grocery/retail identity
- 🖼️ **Logo and title banner** for a branded, professional header
- 🧭 **Slicers placed top-right** so filters are always within reach
- 📐 **1920 × 1080 canvas** with a consistent grid, ideal for desktop and presentations
- 🔍 **KPIs first, details below**: a top-down reading flow from summary to detail

---

## 💡 Key Insights

> ✏️ *Add your own findings here after reviewing the dashboard. Recruiters love specific numbers!*

- 🏆 Top-selling category: `___`
- 📍 Highest-revenue state: `___`
- 💳 Most-used payment method: `___`
- 🛍️ Best-performing sales channel: `___`
- 📅 Peak revenue month: `___`

---

## 🚀 How to Use

1. **Clone** this repository
   ```bash
   git clone https://github.com/<your-username>/<your-repo-name>.git
   ```
2. **Open** `Dmart_Retail.pbix` in [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free)
3. **Explore** the four pages and use the slicers to filter the data
4. **Interact**: click any chart element to cross-filter the rest of the report

---

## 📁 Repository Structure

```
📦 dmart-retail-powerbi
 ┣ 📄 Dmart_Retail.pbix     # Power BI report file
 ┣ 🖼️ dashboard.png         # Dashboard screenshot used in this README
 ┗ 📄 README.md             # Project documentation
```

---

## 📬 Contact

<div align="center">

👤 **Your Name**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/your-profile)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/your-username)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:your.email@example.com)

⭐ *If you found this project useful, please consider giving it a star!* ⭐
