## E-commerce Cart Abandonment Analysis Dashboard

An end-to-end e-commerce optimization project examining checkout drop-offs, payment gateway success rates, and fee-based friction points to lower transaction abandonment rates.

---

## 📊 Project Artifacts & Documentation

### 1. Interactive Analytics Dashboard
![Abandonment Dashboard](Abandonment-Dashboard.png)
*Reference file: Abandonment-Dashboard.png*

### 2. High-Level Performance KPIs
![KPIs Summary](KPIS.png)
*Reference file: KPIS.png*

### 3. Granular Pivot Table Breakdowns
![Pivot Tables Breakdown](Pivot-Tables.png)
*Reference file: Pivot-Tables_2.png*

---

##  Key Business Insights Identified

### 1. Funnel Performance Metrics
* **Baseline Volumetrics:** Processed **220 Total Orders**, yielding **200 Completed Orders** against **20 Abandoned Carts**.
* **Funnel Health:** The platform maintains a baseline **9% Cart Abandonment Rate**.

### 2. Transaction & Payment Friction
* **Gateway Vulnerability:** **UPI payment methods** experience the heaviest share of total abandonment (**32%**), identifying a clear point of integration friction.
* **Payment Failures:** Out of all checked-out attempts, **14% of transactions fail** at the processing stage, while 86% succeed.

### 3. Product & Fee Sensitivity
* **Category Vulnerability:** Abandonment volume peaks directly within the **Sports (5)** and **Clothing (5)** product categories.
* **Fee Elasticty:** Higher platform fees correlate directly with increased checkout drop-offs. Cart saves fall to their lowest volume (68) when fees are entirely removed, whereas higher fees push drop-off volumes upward.
* **Logistics Overhead:** Shipping costs serve as a severe barrier; abandonment behaviors respond dynamically across 40 and 60 fee thresholds.

---

## Strategic Recommendations & Action Plan

* **Checkout Optimization:** Re-engineer the checkout flow for **UPI options** or provide targeted cashback incentives to recover the 32% payment drop-off block.
* **Fee Structure Adjustment:** Introduce a rolling tier structure or **free shipping incentives above a minimum order value (₹X)** to bypass delivery fee abandonment.
* **Platform Fee Subsidies:** Mitigate upfront platform application fees during key checkout phases to reduce friction in high-impact categories like Sports and Apparel.

---

##  Tech Stack & Implementation Details
* **Data Core:** Excel Data Analysis Toolpak & Multi-dimensional Pivot Tables (Slicing order status by platform fees, shipping costs, categories, and gateway paths).
* **Visualization Engine:** High-contrast performance reporting tracking transaction success donut metrics alongside categorical horizontal tracking.

---
## Author
Sinha Amanprit ANoj
