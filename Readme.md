# 🛒 RetailFlow: End-to-End Retail Data Engineering Pipeline

## 📌 Overview

RetailFlow is an end-to-end Data Engineering project that simulates a real-world retail analytics pipeline. The project demonstrates the complete ETL (Extract, Transform, Load) process by generating realistic retail datasets, cleaning and validating the data, storing it in PostgreSQL, performing SQL analytics, and visualizing key business insights using Power BI.

This project was built to showcase industry-standard data engineering practices, including data generation, preprocessing, database integration, SQL analytics, and dashboard development.

---

# 🚀 Project Features

- Generate realistic retail datasets using Faker
- Data Cleaning & Validation
- Feature Engineering
- PostgreSQL Database Integration
- SQL Analytics using SQLAlchemy
- Power BI Dashboard
- Business KPI Analysis
- End-to-End ETL Pipeline

---

# 🛠 Technology Stack

| Technology | Purpose |
|------------|---------|
| Python | Data Processing |
| Pandas | Data Manipulation |
| NumPy | Numerical Operations |
| Faker | Synthetic Data Generation |
| PostgreSQL | Database |
| SQLAlchemy | Database Connectivity |
| Jupyter Notebook | Development Environment |
| Power BI | Dashboard & Visualization |
| Git & GitHub | Version Control |

---

# 📂 Project Structure

```
RetailFlow/
│
├── data/
│   ├── raw/
│   └── processed/
│
├── notebooks/
│   ├── _Data_Generation.ipynb
│   └── PostgreSQL_ETL.ipynb
│
├── images/
│   └── dashboard.png
|
├── README.md
├── requirements.txt
└── .gitignore
```

---

# 🔄 ETL Pipeline

### 1. Extract

- Generated realistic retail datasets
- Customers
- Products
- Suppliers
- Inventory
- Orders
- Payments

---

### 2. Transform

- Removed duplicates
- Validated missing values
- Standardized data formats
- Created engineered features
- Aggregated business metrics

---

### 3. Load

- Loaded cleaned datasets into PostgreSQL
- Executed SQL analytical queries
- Exported processed datasets for Power BI

---

# 📊 Power BI Dashboard

The interactive dashboard includes:

- Total Revenue KPI
- Total Orders KPI
- Total Customers KPI
- Average Order Value KPI
- Monthly Revenue Trend
- Top 10 Customers by Revenue
- Top 10 Products by Revenue
- Revenue by Category
- Revenue by Payment Method

---

# 📈 Business Insights

- Generated over **₹1.09 Billion** in total revenue.
- Successfully processed **100,000 customer orders**.
- Served **10,000 customers**.
- Average order value is approximately **₹10.97K**.
- Revenue remained relatively stable across most months.
- Face Wash emerged as the highest revenue-generating product.
- Credit Card was the highest revenue-contributing payment method.
- Revenue distribution across product categories remained well balanced.

---

# 📸 Dashboard Preview

> 
```markdown
![RetailFlow Dashboard](images/dashboard.png)
```

---

# ▶️ How to Run

### Clone the repository

```bash
git clone https://github.com/sahanag137/RetailFlow.git
```

### Install dependencies

```bash
pip install -r requirements.txt
```

### Open the notebook

```
notebooks/RetailFlow.ipynb
```

### Run all cells

Generate datasets, load PostgreSQL, execute SQL analytics, and export Power BI data.

---

# 📌 Future Improvements

- Apache Airflow for workflow orchestration
- AWS S3 integration
- Snowflake Data Warehouse
- Kafka Streaming Pipeline
- Docker Containerization
- Automated ETL Scheduling

---

# 👩‍💻 Author

**Sahana**

Data Science Student | Aspiring Data Engineer | Python | SQL | Power BI | PostgreSQL

---

# ⭐ If you found this project useful

Consider giving the repository a ⭐ on GitHub.