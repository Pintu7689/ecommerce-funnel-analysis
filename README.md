# 🛒 E-Commerce Funnel Analysis

**Understanding where users drop off in the online shopping journey — and where the biggest revenue opportunities are hiding.**

---

## 📌 Overview & Problem Statement

Most visitors to an e-commerce site never make it to checkout. But *where* exactly do they leave — and *why* — is rarely obvious just by looking at raw traffic numbers.

This project analyzes **10,000 user sessions** across a simulated e-commerce platform to answer four core business questions:

1. At which stage of the funnel (**Browse → Add to Cart → Checkout → Purchase**) do we lose the most users?
2. Which **channels, devices, and regions** convert best — and worst?
3. Are there **time-based patterns** (day of week, hour of day) in traffic and conversions?
4. What **concrete actions** could improve conversion rate and recover lost revenue?

The end deliverable is a cleaned dataset, a full exploratory analysis in Python, and an interactive 3-page Power BI dashboard — built to mirror how a real Data/Business Analyst would investigate and report on funnel performance.

---

## 📊 Dashboard

The Power BI dashboard has three pages, each answering a different layer of the question "why are we losing users?"

### 1️⃣ Overview
High-level funnel health: total users, overall conversion rate, drop-off rate, and revenue broken down by channel, region, and device.

![Dashboard Overview](images/dashboard_overview.png)

### 2️⃣ Drop-off Diagnostics
A deeper look at exactly *where* users are lost — stage-by-stage percentages, drop-off rate by device, and revenue trend over time.

![Drop-off Diagnostics](images/dashboard_dropoff_diagnostics.png)

### 3️⃣ Customer Insights
Behavioral metrics — bounce rate, average views per user, product category performance, and daily session volume.

![Customer Insights](images/dashboard_customer_insights.png)

📥 **[Download the Power BI file](dashboard/funnel_analysis_dashboard.pbix)** to explore it interactively (filter by device, channel, region, and date).

---

## 🗂️ Project Structure

```
ecommerce-funnel-analysis/
│
├── README.md
├── .gitignore
│
├── data/
│   ├── raw/
│   │   └── ecommerce_funnel_data.csv
│   └── processed/
│       └── cleaned_ecommerce_funnel_data.csv
│
├── notebooks/
│   └── funnel_analysis.ipynb
│
├── dashboard/
│   └── funnel_analysis_dashboard.pbix
│
├── reports/
│   └── funnel_analysis_report.xlsx
│
└── images/
    ├── dashboard_overview.png
    ├── dashboard_dropoff_diagnostics.png
    ├── dashboard_customer_insights.png
    └── funnel_conversion_rates.png
```

**Quick links:**
- 📓 [Jupyter Notebook — Full EDA & Cleaning](notebooks/funnel_analysis.ipynb)
- 📄 [Raw Dataset](data/raw/ecommerce_funnel_data.csv)
- ✅ [Cleaned Dataset](data/processed/cleaned_ecommerce_funnel_data.csv)
- 📊 [Power BI Dashboard](dashboard/funnel_analysis_dashboard.pbix)
- 📈 [Summary Report (Excel)](reports/funnel_analysis_report.xlsx)

---

## 📁 Dataset

A session-level clickstream dataset simulating real e-commerce user behavior — **10,000 rows**, one row per event.

| Column | Description |
|---|---|
| `User_ID` | Unique identifier for each user |
| `Session_ID` | Unique identifier for each browsing session |
| `Event` | Funnel stage: `Browse`, `Add to Cart`, `Checkout`, or `Purchase` |
| `Timestamp` | Date and time of the event |
| `Device` | Tablet / Desktop / Mobile |
| `Region` | North / South / East / West |
| `Channel` | Social Media / Google Ads / Email / Organic |
| `Product_Category` | Beauty / Home / Fashion / Electronics / Sports |
| `Revenue` | Order value (populated only on `Purchase` events) |
| `Bounce_Flag` | Whether the session ended without meaningful engagement |

No missing values or duplicate rows were found in the raw data — cleaning focused on type conversion (timestamps), feature engineering (date parts, session sequencing), and building session-level funnel-stage summaries.

---

## 🛠️ Tools & Technologies

| Category | Tools |
|---|---|
| **Data Cleaning & Analysis** | Python, Pandas, NumPy |
| **Visualization (EDA)** | Matplotlib, Seaborn, Plotly |
| **Environment** | Jupyter Notebook |
| **Business Intelligence** | Power BI (Power Query, DAX) |
| **Version Control** | Git & GitHub |

---

## 🔍 Key Insights

- **Overall conversion rate is 10.32%**, meaning roughly **9 out of 10 sessions never result in a purchase.**
- The **single largest drop-off happens between Add to Cart and Checkout** — only about half of users who add an item to their cart proceed to checkout, making this the highest-priority stage for UX or friction improvements.
- **Checkout → Purchase has the strongest stage-to-stage conversion (76.9%)** — once a user reaches checkout, they're fairly likely to complete the purchase, suggesting the checkout experience itself isn't the main barrier.
- **Drop-off is highest on Tablet (90.2%)**, slightly ahead of Mobile (89.6%) and Desktop (89.3%) — worth investigating whether the tablet experience has UX friction the other devices don't.
- **Revenue is fairly evenly split across regions** (North 27.2%, South 25.7%, West 23.8%, East 23.3%), with **North the strongest performer** — a candidate for replicating its acquisition/marketing strategy elsewhere.
- **Organic traffic drives the highest revenue among channels**, ahead of Google Ads, Email, and Social Media — suggesting paid acquisition spend may be under-delivering relative to organic performance.
- **Product category revenue is closely bunched** (Home 0.24M down to Sports 0.21M) — no single category dominates, meaning cross-category promotion could lift overall performance rather than doubling down on one.
- **Bounce rate stands at 89.68%**, closely tracking the overall drop-off rate — reinforcing that most of the lost opportunity happens very early in the session, not deep in the funnel.

---

## 💡 Recommendations

1. **Prioritize Add-to-Cart → Checkout friction** — this is the biggest leak in the funnel; A/B test simplified cart flows, guest checkout, or cart-abandonment email triggers.
2. **Investigate the tablet experience** specifically — its drop-off rate is the highest of the three devices.
3. **Reassess paid channel spend** — Organic is outperforming Google Ads and Social Media on revenue; budget reallocation could improve ROI.
4. **Study the North region's approach** and evaluate whether it can be replicated in East, which currently underperforms.

---

## 🚀 How to Explore This Project

1. Clone the repo
   ```
   git clone https://github.com/your-username/ecommerce-funnel-analysis.git
   ```
2. Open [`notebooks/funnel_analysis.ipynb`](notebooks/funnel_analysis.ipynb) to see the full data cleaning and EDA process
3. Open [`dashboard/funnel_analysis_dashboard.pbix`](dashboard/funnel_analysis_dashboard.pbix) in Power BI Desktop to interact with the live dashboard
4. Review [`reports/funnel_analysis_report.xlsx`](reports/funnel_analysis_report.xlsx) for summary tables

---


