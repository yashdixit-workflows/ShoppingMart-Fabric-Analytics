# 🛒 Shopping Mart Sales Analytics using Microsoft Fabric & Power BI

## 📌 Project Overview

This project demonstrates an end-to-end retail analytics solution built using **Microsoft Fabric** and **Power BI**. The solution follows the **Medallion Architecture (Bronze → Silver → Gold)** to ingest, transform, and analyze shopping mart sales data.

The project automates data ingestion, transformation, orchestration, and reporting, enabling business users to gain insights through interactive Power BI dashboards connected via **Direct Lake**.

---

## 🏗️ Architecture

```
                CSV Files
                    │
                    ▼
          Bronze Lakehouse
                    │
            PySpark Notebook
                    │
                    ▼
          Silver Lakehouse
                    │
            PySpark Notebook
                    │
                    ▼
           Gold Lakehouse
                    │
      Direct Lake Semantic Model
                    │
                    ▼
          Power BI Dashboard
```

---

## 🚀 Technologies Used

- Microsoft Fabric
- Fabric Data Factory Pipelines
- Lakehouse
- Medallion Architecture
- PySpark Notebooks
- SQL
- Power BI Desktop
- Direct Lake
- Git & GitHub

---

## 📂 Project Structure

```
ShoppingMart-Fabric-Analytics/
│
├── data/
│   ├── sample_sales.csv
│   └── sample_customers.csv
│
├── notebooks/
│   ├── Bronze_Load.ipynb
│   ├── Silver_Transformation.ipynb
│   └── Gold_Aggregation.ipynb
│
├── sql/
│   ├── GoldViews.sql
│   └── ValidationQueries.sql
│
├── powerbi/
│   ├── ShoppingMart.pbix
│   └── Dashboard.png
│
├── screenshots/
│   ├── MasterPipeline.png
│   ├── BronzeLakehouse.png
│   ├── SilverLakehouse.png
│   ├── GoldLakehouse.png
│   └── Dashboard.png
│
└── README.md
```

---

## ⚙️ Data Pipeline

The project uses a Master Pipeline to orchestrate the complete ETL process.

### Workflow

1. Load raw CSV files into the Bronze Lakehouse.
2. Perform data cleansing and transformations in the Silver Lakehouse.
3. Create business-ready tables in the Gold Lakehouse.
4. Refresh the Direct Lake semantic model.
5. Visualize insights in Power BI.

---

## 📊 Power BI Dashboard

The dashboard provides interactive business insights, including:

- Total Sales
- Total Profit
- Total Orders
- Sales by Category
- Sales by Region
- Sales by Segment
- Monthly Sales Trend
- Top Customers
- Top Products
- Profit Analysis
- Interactive Filters and Slicers

---

## 📈 Key Features

- End-to-end Microsoft Fabric implementation
- Medallion Architecture
- Automated Data Factory Pipeline
- PySpark data transformations
- Gold Layer reporting
- Direct Lake connectivity
- Interactive Power BI dashboard
- Scalable analytics solution

---

## 📷 Screenshots

### Master Pipeline

> *(Add screenshot here)*

---

### Lakehouse Architecture

> *(Add screenshot here)*

---

### Power BI Dashboard

> *(Add screenshot here)*

---

## 🎯 Business Benefits

- Automated data processing
- Improved data quality
- Faster reporting
- Single source of truth
- Scalable data architecture
- Near real-time analytics with Direct Lake

---

## 🔮 Future Enhancements

- Incremental Data Loading
- Data Quality Validation
- CI/CD with GitHub Actions
- Parameterized Pipelines
- Real-Time Streaming Analytics
- Microsoft Fabric Deployment Pipelines

---

## 👨‍💻 Author

**Your Name**

LinkedIn: https://linkedin.com/in/your-profile

GitHub: https://github.com/your-username

---

## ⭐ If you found this project useful, consider giving it a Star!