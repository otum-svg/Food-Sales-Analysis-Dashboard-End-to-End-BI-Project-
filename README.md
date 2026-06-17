## 📌 Project Overview
This project delivers an end-to-end Business Intelligence solution for a restaurant business to track and analyze sales performance, customer behavior, and geographical demand. The project bridges the gap between backend data processing using **MySQL** and frontend executive decision-making using **Power BI**.

---

## 🛠️ Tech Stack & Tools Used
*   **Database Administration:** MySQL Workbench 8.0 (Data Profiling, Quality Check, KPI Verification)
*   **ETL & Data Cleaning:** Power Query (Power BI Desktop)
*   **Data Visualization:** Power BI Desktop (Interactive Dashboard Design)
*   **Data Source:** Excel/CSV Staging Dataset (`new one.xlsx`)

---

## 💾 Phase 1: Backend Data Analysis (SQL)
Before building the dashboard, **10+ complex analytical queries** were executed in MySQL to profile the database, verify transactional records, and pre-calculate key metrics. 

### Key Business Metrics Calculated via SQL:
*   **Total Revenue & Order Volume:** Aggregated global sales and transactional counts.
*   **Average Order Value (AOV):** Calculated the average ticket size per customer transaction.
*   **Customer Retention Analysis:** Segmented orders into "New" vs "Returning" to measure customer loyalty across different regions.

> **Technical Note on Data Pipeline:** Due to local MySQL 8.0 authentication plugin constraints (`caching_sha2_password`), a structured data staging workflow was adopted. Verified database tables were securely exported into a cleaned CSV/Excel format to ensure seamless integration into Power BI.

---

## 🧼 Phase 2: Data Cleaning & Staging (Power Query)
To ensure absolute data governance and accurate reporting, the following transformation steps were performed:
1.  **Text Standardization:** Identified text anomalies and trailing/leading invisible spaces in the `Customer_Type` field (e.g., `' New'`, `'New '`, `'Returning '`).
2.  **Trim Operations:** Applied the `Trim` function in Power Query to eliminate duplicates, successfully normalizing the data down to two clean distinct categories: **New** and **Returning**.
3.  **Data Type Validation:** Ensured numerical columns (`Total_Price`, `Quantity`) and Date hierarchies were strictly formatted.

---

## 📊 Phase 3: Dashboard Layout & Features (Power BI)
The final deliverable is a highly responsive, executive-facing dashboard built with a professional dark abstract theme designed for maximum readability.

### Key Visual Elements:
*   **High-Level KPI Cards:** Instantly displays **Total Revenue ($158K)**, **Total Orders (579)**, and **Total Quantity Sold (1K+)** without complex DAX overhead, using native Power BI implicit aggregations.
*   **Top Selling Items (Horizontal Bar Chart):** Ranks the highest revenue-generating products, highlighting **Chicken Biryani ($16.0K)** and **Butter Chicken ($10.0K)** as core drivers.
*   **Sales by Location (Clustered Column Chart):** Showcases geographical performance, establishing **Noida Sector 15** and **Greater Noida** as high-performing clusters.
*   **Interactive Segment Slicers:** Uses modern tile slicers allowing stakeholders to instantly filter the entire ecosystem by *New* or *Returning* customer groups.

---

## 🚀 Key Business Insights
1.  **Product Winners:** Chicken Biryani is the undisputed star product, leading both volume and revenue generation.
2.  **Geographical Giants:** The Noida region holds the highest density of orders, indicating that localized marketing spend should be focused here.
3.  **Data-Driven Actions:** Low-performing locations (like Karol Bagh, Lajpat Nagar) have been flagged for operational review or targeted promotional campaigns.

---

## 📂 How to Explore this Project
1.  Check the '/SQL_Queries/' directory to review the backend script logic.
2.  Download the dashboard  'image.
3.  Refer to the dataset `new one.xlsx` for raw transaction logs.
