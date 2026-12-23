# PowerBI-Business-Finance-360

## 📊 Business Finance 360 Dashboard — AtliQ Hardware (Power BI)

An end-to-end, executive-level Business Intelligence solution built in **Microsoft Power BI** for **AtliQ Hardware**. Designed with a clean, app-like navigation hub, this dashboard consolidates **Profit & Loss (P&L), Finance, Sales, Supply Chain, and Market Share** analytics to give stakeholders a complete 360-degree view of company performance.

---

## 🎯 Business Context & Objective

As a growing global hardware company, AtliQ Hardware needs to replace fragmented spreadsheet reporting with a unified, interactive analytics tool. This dashboard helps executives and department heads answer critical business questions:
*"Which customers, products, and markets are driving Net Sales and Gross Margin, how accurate are our Supply Chain demand forecasts, and how are we performing relative to competitors?"*

---

## 🧭 Dashboard Navigation & Modules

The report opens to an interactive **Home** hub featuring dedicated navigation icons for seamless cross-department exploration:

| Module / View | Tab Name | Core Purpose & Key Metrics |
| :--- | :--- | :--- |
| **Profit & Loss** | `P&L Static 8.4` | Generate P&L statements for any customer, product, country, or aggregation over any time period. |
| **Finance View** | `Financial View 2.0` | Analyze **customer performance** across **Net Sales** and **Gross Margin**, including a Profitability/Growth matrix. |
| **Sales View** | `sales View` | Analyze **product performance** across **Net Sales** and **Gross Margin**, with a Profitability/Growth matrix. |
| **Supply Chain** | `supply chain view` | Track **Forecast Accuracy**, **Net Error**, and risk profiles by product, segment, category, and customer. |
| **Market Share** | `Market share` | Benchmark AtliQ Hardware's performance against competitors across regions and segments. |
| **Executive View** | *(Executive Hub)* | A top-level dashboard consolidating core insights from all dimensions of the business. |
| **Info & Support** | `Home` | Quick access to the user manual, tool overview, and support specialist contact. |

---

## 🛠️ Technical Highlights & Data Model

* **Data Architecture:** Built on a structured relational model combining dimension and fact tables:
  * **Dimension Tables:** `dim_customer`, `dim_date`, `dim_market`, `dim_product`
  * **Fact & Operational Tables:** `fact_actual_estimate`, `fact_forecast_monthly`, `freight_cost`, `manufacturing_cost`, `marketshare`, `post_invoice_deductions`
  * **Helper & Reporting Tables:** `Key Measures`, `P&L`, `P&L coloumn`, `Fiscal_year`, `last_sales_month`, `sub_zone`, `category`
* **Dedicated `Key Measures` Table:** Centralized DAX measures to keep the model clean, maintainable, and fast.
* **Custom App-Like UX:** Designed with intuitive icon-based navigation, a consistent Home button across pages, and clean typography for executive presentations.
* **Drill-Through & Cross-Filtering:** Configured with cross-report drill-through support (`Keep all filters`) so users can move seamlessly between summary KPIs and granular breakdowns.

---

## 📊 Key Strategic Capabilities

* **Profitability & Growth Tracking:** Isolate high-value customers and top-performing products using dynamic Net Sales and Gross Margin matrices.
* **Forecast & Risk Management:** Compare actual sales against monthly forecasts to measure **Net Error** and **Forecast Accuracy**, minimizing overstocking and stockout risks.
* **Cost-to-Serve Visibility:** Integrate `manufacturing_cost`, `freight_cost`, and `post_invoice_deductions` to understand true bottom-line profitability by market and sub-zone.

---

## 📁 Repository Contents

* `Business_finance_360.pbix` - Complete Power BI Desktop file including the data model, Power Query transformations, and DAX measures.
* `README.md` - Documentation detailing business objectives, dashboard views, and data architecture.

---

## 👤 Author

**Vivek Bisht**  
Data Analyst Portfolio | Excel • SQL • Power BI
