# Abdul Samad Al Qurashi — Sales & Product Analytics Dashboard

## 📌 Project Overview
This project is an end-to-end data analytics solution developed to analyze sales and product performance for **Abdul Samad Al Qurashi**, a luxury brand specializing in perfumes, oud, incense, and personal care products.

The goal of the project is to transform raw product and sales data into meaningful business insights that support data-driven decisions related to sales performance, pricing strategy, inventory planning, and regional expansion.

---

## 🗂 Data Source
The data used in this project was collected from the **official Abdul Samad Al Qurashi website** and structured into a relational database.

Due to the nature of the project:
- The data is stored and processed using **SQL Server**
- The database size **exceeds GitHub’s 25 MB file size limit**
- The data contains structured relational tables designed for analytical modeling

🚫 **For these reasons, the raw data and SQL database files are not publicly shared in this repository.**  
However, the full data model, measures, visuals, and insights can be clearly reviewed through the Power BI dashboards and project documentation.

---

## 🛠 Tools & Technologies
- **SQL Server** – Data storage, cleaning, normalization, and table relationships  
- **SQL** – Data preparation and transformation  
- **Power BI Desktop** – Data modeling, analysis, and dashboard development  
- **DAX** – Measures and calculated columns  
- **Power Query** – ETL and data transformation  
- **Excel** – Initial data inspection and validation  

---

## 🧩 Data Modeling
A **Star Schema** was implemented to ensure optimal performance and scalability.

### Fact Tables
- Sales / Orders  
- Order Items  

### Dimension Tables
- Products  
- Categories  
- Branches  
- Countries  
- Date  

Relationships were designed as one-to-many to support accurate aggregation and efficient filtering across all dashboards.

---

## 📊 Dashboards & Analysis
The project consists of multiple interactive dashboards built in Power BI:

### 1️⃣ Sales Overview Dashboard
- Total Revenue  
- Total Orders  
- Average Order Value  
- Monthly revenue trends  
- Sales distribution by country  

### 2️⃣ Product & Category Performance
- Top-selling products  
- Category contribution analysis  
- Price segment analysis (Low / Medium / High)  
- Product-level revenue and quantity insights  

### 3️⃣ Branch & Geographic Performance
- Branch-level revenue comparison  
- Geographic sales distribution using maps  
- Regional performance insights  

### 4️⃣ Business Insights & Recommendations (Analytical View)
- Seasonal sales patterns  
- High-margin vs high-volume products  
- Regional growth opportunities  
- Branch productivity comparison  
- Pricing and inventory optimization insights  

---

## 📐 Key DAX Measures
Custom DAX measures and calculated columns were created to support advanced analysis, including:
- Total Revenue  
- Revenue Growth (YoY / MoM)  
- Average Order Value  
- Units Sold  
- Product & Category Contribution  
- Price Segment Performance  

---

## 💡 Key Business Insights
- Perfumes and oud products are the strongest revenue drivers.  
- GCC markets contribute the highest share of total sales.  
- Clear seasonal patterns appear in monthly revenue trends.  
- High-priced products generate significant revenue despite lower order volume.  
- Performance varies significantly across branches, highlighting optimization opportunities.  

---

## 📈 Business Value
This project demonstrates how structured data modeling and analytical dashboards can:
- Improve visibility into sales performance  
- Support strategic pricing decisions  
- Optimize product mix and inventory planning  
- Identify growth opportunities across regions and branches  

---

## 🚀 Future Enhancements
- Integration with marketing platforms (Google Ads, Meta, TikTok)  
- Inventory and stock-out analysis  
- Sales forecasting using Python or AutoML  
- Customer segmentation (RFM analysis)  

---

## 👤 Author
**Mahmoud Mohamed Fawzy Elzayat**  
Data Analyst | Business Intelligence  
LinkedIn: https://www.linkedin.com/in/mahmoud-elzayat-data-analysis/
GitHub: https://github.com/M-Elzayat

---

## 📎 Notes
If you would like to review the dataset structure, SQL logic, or Power BI model in more detail, feel free to reach out.
