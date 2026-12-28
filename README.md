# Customer and Churn RFM Analytics Dashboard

## 1. Project Title / Headline
**Customer and Churn RFM Analytics Dashboard**
A dynamic, interactive Power BI report built to track retail revenue, customer churn, and RFM segmentation—backed by a Python and SQL data-preparation pipeline to help stakeholders pinpoint high-value cohorts, monitor retention trends, and prioritize win-back strategies.

---

## 2. Short Description / Purpose
This two-page analytical Power BI dashboard monitors over 4,000 customers and $8.89M in total revenue across international markets from 2010 to 2011. After cleaning and preprocessing the raw transactions with Python (`pandas`, `NumPy`) and structuring/querying aggregations in SQL, the report combines executive-level KPI tracking with granular Recency, Frequency, and Monetary (RFM) customer segmentation to surface churn risks and revenue concentration at a glance.

---

## 3. Tech Stack
The dashboard and its underlying data pipeline were built using the following tools and technologies:
* **Python (`pandas`, `NumPy`)** – Data cleaning, deduplication, missing-value handling, type casting, RFM feature engineering, and pre-modeling validation.
* **SQL** – Querying, joining, filtering, and aggregating transactional records and cohort summaries prior to BI ingestion.
* **Power BI Desktop** – Main data visualization platform used for designing the two-page interactive report (`Overview` and `RFM`).
* **Power Query** – Secondary transformation and schema-shaping layer for final load preparation and date/location attributes.
* **DAX (Data Analysis Expressions)** – Used for calculated KPIs (Total Customers, Total Revenue, Churned %, Avg Customer Value), RFM scoring, dynamic field/toggle parameters (`Revenue` vs. `Customer`, `Country` vs. `Segment`), and slicer logic.
* **Data Modeling** – Structured relationships enabling seamless cross-filtering across time hierarchies (`Month`, `Quarter`, `Year`), `Country`, `Segment`, and `Ischurned` status.
* **File Format** – `.pbix` for interactive development, `.png` for dashboard previews, and supporting Python/SQL scripts for reproducibility.

---

## 4. Data Source
**Source:** Anonymized Retail E-Commerce Transaction Dataset (2010–2011).

The raw dataset was cleaned in Python (`pandas`, `NumPy`) and queried in SQL to produce customer-level transaction records across multiple countries, enriched with computed RFM metrics (**Recency, Frequency, and Monetary** scores on a 1–5 scale), customer lifecycle segment labels (`Champions`, `Loyal`, `New`, `Needs Attention`, `Risk`, `Lost`), and churn status indicators.

---

## 5. Features / Highlights

### Business Problem
Retail businesses generate significant revenue from repeat buyers, yet teams often lack visibility into *which* customer groups drive revenue versus *which* are silently churning. Key questions include:
* What percentage of our customer base has churned, and how does churn trend across months, quarters, and years?
* Which RFM customer segments contribute the largest share of total customers and revenue?
* Which segments carry the highest churn risk despite high historical purchase frequency or monetary value?

### Goal of the Dashboard
To turn cleaned, SQL-verified transaction and RFM tables into a single interactive decision-support tool with dynamic slicers (`Month`, `Quarter`, `Year`, `Country`, `Segment`, `Ischurned`), a one-click **Clear all slicers** reset button, and view-switching toggles so users can move effortlessly from high-level executive KPIs to deep RFM cohort diagnostics.

### Walkthrough of Key Visuals
* **Page 1 — Business Overview:**
  * **Executive KPI Cards:** High-level metrics tracking Total Customers (`4K`), Total Revenue (`$8.89M`), Churned % (`33.39%`), and Avg Customer Value (`2K`).
  * **Total Customers by Segment (Column Chart):** Breaks down customer counts across cohorts, highlighting `Risk` (1.4K) and `New` (1.1K) as the largest segments.
  * **Revenue Retention by Segment (Pie Chart):** Displays proportional share of retention across segments, led by `Risk` (33.26%), `New` (26%), and `Loyal` (21.39%).
  * **Growth Trend Lines (Monthly, Quarterly & Yearly):** Tracks customer acquisition and active volume over time—growing from `0.9K` in 2010 to `4.2K` in 2011, with strong Q4 volume (`2,863`).
  * **Metric Toggle (`revenue` / `customer`):** Allows instant switching of visuals between financial and headcount views.

* **Page 2 — RFM Analysis:**
  * **Segment Performance Summary (Matrix/Table):** Detailed breakdown of Total Customers, Total Revenue, Avg R Score, Avg F Score, and Avg M Score per segment (e.g., `Champions` lead in Frequency `4.42` and Monetary `4.39`, while `Risk` customers have high Frequency `3.89` but low Recency `1.54`).
  * **Segment by Avg Customer Value (Column Chart):** Compares average customer value across segments, toggled dynamically between `Country` and `Segment`.
  * **Churned % Trend Lines (Monthly, Quarterly & Yearly):** Visualizes churn spikes and dips across the calendar (dropping sharply to `6.64%` in September and declining across quarters from `36.54%` in Qtr 1 to `9.54%` in Qtr 4).

### Business Impact & Insights
* **Targeted Win-Back Campaigns:** The `Risk` segment represents the single largest customer group (`1,443` customers, `33.26%` of share) with strong historical frequency (`3.89`) and monetary scores (`3.30`)—making it the highest-ROI target for immediate re-engagement campaigns.
* **VIP Loyalty Protection:** `Champions` (`232` customers) maintain the strongest RFM balance (`R: 4.32, F: 4.42, M: 4.39`) and can be prioritized for exclusive retention perks and referral programs.
* **Onboarding & Conversion Focus:** With `1,128` `New` customers generating `$58.73L` / high average value (`5,207`) but low frequency (`1.18`), automated post-purchase nurturing can accelerate their transition into the `Loyal` tier.
* **Seasonal Churn Planning:** Monitoring the quarterly churn decline (`36.54%` → `9.54%`) and monthly anomalies helps teams align promotional calendars with periods of highest drop-off.

---

## 6. Screenshots / Demos
*(Attach your two Power BI dashboard screenshots here)*
* **Page 1: Business Overview** : https://github.com/piyushgoyal20067-svg/Revenue-Customer-Churn-Intelligence-Suite/blob/main/Screenshot%20of%20the%20Dashboard%20Page%201.png
* **Page 2: RFM Analysis** : https://github.com/piyushgoyal20067-svg/Revenue-Customer-Churn-Intelligence-Suite/blob/main/Screenshot%20of%20Dashboard%20Page%202.png
```[cite: 2, 3, 4, 5, 6, 7]
