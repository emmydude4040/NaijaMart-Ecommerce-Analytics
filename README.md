# NaijaMart E-Commerce Analytics: End-to-End Python EDA & Power BI Dashboard

## Project Overview
An end-to-end data analytics project analyzing 500+ retail transactions across five Nigerian cities (Lagos, Abuja, Port Harcourt, Kano, and Ibadan). Raw operational logs were audited, cleaned, and enriched using **Python (`Pandas`, `NumPy`, `Matplotlib`, `Seaborn`)**, then modeled into an interactive **Power BI** executive dashboard with custom **DAX** measures.

## Business Objectives
1. Identify top-performing product categories and regional markets by **Net Profit** and **Profit Margin %**.
2. Evaluate how promotional discount tiers (`0%` to `35%`) impact order profitability and break-even thresholds.
3. Monitor operational return rates across product lines and payment methods.

## Tools & Technical Workflow
* **Data Cleaning & Feature Engineering (`Python` / `Pandas` / `NumPy`):**
  * Audited data quality (`.info()`, `.describe()`, `.isnull()`) and removed exact duplicate order records.
  * Standardized inconsistent city casing and whitespace (`.str.strip().str.title()`) and corrected negative quantity anomalies (`np.abs()`).
  * Applied distribution-aware imputation (median for `customer_age`, mode for `payment_method`).
  * Engineered financial KPIs: `gross_revenue_ngn`, `net_revenue_ngn`, `total_cost_ngn`, and `net_profit_ngn`.
* **Exploratory Data Analysis (`Matplotlib` & `Seaborn`):**
  * Built horizontal category profit rankings, discount break-even boxplots (`plt.axhline(0)`), and correlation heatmaps (`r = -0.34` between discount rate and net profit).
* **Business Intelligence & Reporting (`Power BI` & `DAX`):**
  * Built a dedicated `_Measures` table with dynamic DAX calculations (`Total Net Revenue`, `Total Net Profit`, `Profit Margin %`, and `Return Rate %` using `CALCULATE` and `DIVIDE`).
  * Designed an interactive executive report with KPI cards, category/discount breakdowns, and dynamic city slicers.

## Key Business Insights & Recommendations
* **Discount Cap Policy:** Orders discounted at **35%** pushed median net profit below the ₦0 break-even threshold (`r = -0.34` correlation). **Recommendation:** Cap standard promotional discounts at **25%** and require margin approval for higher tiers.
* **Category Focus:** **Electronics** led overall net profit generation across active orders (`31.25%` overall profit margin), warranting targeted inventory and marketing allocation.
* **Return Monitoring:** Overall return rate stood at **18.42%**, highlighting an opportunity to audit fulfillment quality and payment-on-delivery policies in high-return segments.
