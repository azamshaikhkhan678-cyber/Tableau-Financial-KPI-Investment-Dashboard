# Financial KPI Monitoring & Investment Insights Dashboard in Tableau

## 📌 Project Overview
This project tracks key financial KPIs—including **Revenue, Profit Margin %, ROI %, Expense Ratio, and Net Cash Flow**—and analyzes investment performance across business units, products, and regions using an interactive **Tableau Dashboard**.

## 🔗 Live Interactive Dashboard
👉 **[View Interactive Dashboard on Tableau Public](PASTE YOUR TABLEAU LINK HERE)**

## 🎯 Key Objectives
- Monitor real-time financial health through executive KPI cards (**Total Revenue, Profit Margin %, ROI %, Net Cash Flow**).
- Track monthly and quarterly **Revenue & Profit trends** to identify growth momentum.
- Compare revenue contribution across **Regions and Business Units**.
- Evaluate risk-return tradeoffs using an **Investment vs. Return scatter plot** and a **Regional Product ROI % heatmap**.

## 🛠️ Tools & Calculated Fields Used
- **Tool:** Tableau Public
- **Dataset:** Financial Transaction & Investment Dataset (`Transaction_ID`, `Date`, `Business_Unit`, `Region`, `Product`, `Revenue`, `Expense`, `Profit`, `Investment_Amount`, `Return_Amount`, `Cash_Flow`)
- **Calculated Measures:**
  - `Profit Margin % = SUM([Profit]) / SUM([Revenue])`
  - `ROI % = (SUM([Return Amount]) - SUM([Investment Amount])) / SUM([Investment Amount])`
  - `Expense Ratio = SUM([Expense]) / SUM([Revenue])`
  - `Net Cash Flow = SUM([Cash Flow])`

## 📁 Repository Contents
- `README.md` — Project overview, metrics, and live dashboard link.
- `Financial_Transactions.csv` — Financial and investment transaction dataset.
- `1_Tableau_Dashboard.png` — High-resolution screenshot of the published Tableau dashboard.
