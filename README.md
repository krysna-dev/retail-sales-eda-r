# retail-sales-eda-r
Exploratory Data Analysis of 302K+ retail transactions in R (data cleaning, KPIs, and ggplot2 insights).

# Retail Sales & Customer Satisfaction Exploratory Data Analysis (R)

## Project Overview
An end-to-end Exploratory Data Analysis (EDA) of **302,010 retail transactions** (`30` columns) conducted in **R** (`data.table`, `dplyr`, `ggplot2`, `scales`). The goal of this project is to clean raw transactional data, calculate core business KPIs, and uncover actionable insights across seasonality, customer segments, product brands, shipping, and payment channels.

> **Notebook:** View the full cleaned R code and outputs in [`Retail_Sales_EDA_R.ipynb`](Retail_Sales_EDA_R.ipynb).

---

## Data Cleaning & Validation
* **Raw Dataset:** `302,010` rows × `30` columns (`retail_data.csv`)
* **Cleaning Steps:**
  * Removed `7` exact duplicate rows (`distinct()`) and incomplete records containing missing values (`na.omit()`).
  * Verified US date format (`MM/DD/YYYY`) by cross-checking `Date` against `Month`, converted text dates using `as.Date()`, and built a chronological `Year_Month` column (`%Y-%m`).
* **Verified Clean Dataset:** **`293,905` orders** (`Mar 2023 – Feb 2024`)

---

## Headline Business KPIs
| Metric | Value |
| :--- | :--- |
| **Total Clean Orders** | `293,905` |
| **Unique Customers** | `86,485` |
| **Total Revenue** | `$401,968,223` |
| **Average Order Value (AOV)** | `$1,367.68` |
| **High-Rating Orders** | `190,709` |
| **Overall Satisfaction Rate** | **`64.9%`** |

---

## Key Business Insights & Visualizations

### 1. Monthly Seasonality
* Monthly revenue remained steady between **$32.3M and $34.3M** across all 12 months, peaking in **August 2023 (`$34,344,182`)** and dipping in **February 2024 (`$32,299,533`)**.
* Customer satisfaction remained stable year-round (`64.3%` in Dec 2023 to `65.3%` in Jun & Oct 2023).

![Monthly Retail Revenue Trend](chart1_monthly_revenue.png)

### 2. Customer Segments & Geographic Performance
* **Customer Segments:** **`Regular`** shoppers drove nearly half of total revenue (**`$195.2M`**, `142,548` orders) yet recorded the **lowest satisfaction (`60.8%`)**, trailing `New` (`65.9%`) and `Premium` (`72.6%`) despite nearly identical average spend (`~$1,364–$1,369`).
* **Countries:** **`USA`** led total revenue (**`$126.6M`**, `92,798` orders) followed by `UK` (`$84.4M`) and `Germany` (`$70.4M`), but the largest market (`USA`, `62.2%`) had lower satisfaction than smaller markets **`Canada` (`68.4%`)** and **`Australia` (`68.3%`)**.

![Total Retail Revenue by Country](chart2_revenue_by_country.png)

### 3. Product Categories & Brands
* **Categories:** **`Electronics` (`$95.0M`, `70.2%` satisfied)** and **`Grocery` (`$89.0M`, `68.3%` satisfied)** led both revenue and satisfaction, while `Clothing`, `Books`, and `Home Decor` all sat near `61.1%–61.3%`.
* **Brands:** **`Pepsi`** led overall sales (**`$40.4M`**, `76.9%` satisfied), while specialty appliance brands **`Mitsubhisi` (`100%`)**, **`BlueStar` (`100%`)**, and **`Whirepool` (`98.0%`)** achieved near-perfect satisfaction.

![Customer Satisfaction Rate by Product Brand](chart3_brand_satisfaction.png)

### 4. Shipping & Payment Channels
* **Shipping:** **`Same-Day`** delivery was both the most popular option (`101,540` orders, `$138.8M`) and achieved the highest satisfaction (**`66.3%`** vs. `63.8%` for `Standard`).
* **Payments:** **`Credit Card`** led in volume (`$120.2M`) and satisfaction (**`68.5%`**), followed by **`Cash` (`67.6%`)**. Notably, **`Debit Card`**—the #2 largest revenue channel (**`$102.2M`**)—had the lowest satisfaction (**`60.1%`**), flagging a key area for checkout/refund investigation.

![Customer Satisfaction Rate by Payment Method](chart4_payment_satisfaction.png)

---

## Recommendations
1. **Improve Regular Customer Retention:** Prioritize post-purchase support and loyalty perks for `Regular` customers, who represent ~48.6% of revenue (`$195.2M`) but show the lowest satisfaction (`60.8%`).
2. **Audit Debit Card Checkout & Refund Experience:** Investigate why `Debit Card` orders (`$102.2M`) lag behind `Credit Card` (`68.5%`) and `Cash` (`67.6%`) by over 7–8 percentage points.
3. **Expand Same-Day Delivery & US Support:** Replicate `Canada`/`Australia` service standards in the `USA` market (`62.2%` satisfaction) and incentivize `Same-Day` shipping where feasible.

---

## Tools Used
* **Language & Libraries:** R (`data.table`, `dplyr`, `ggplot2`, `scales`)
* **Environment:** Google Colab (R Runtime)
