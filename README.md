<div align="center">

# 🛒 Indian E-Commerce Sales Analysis

**Where does the revenue come from?** An SQL-only analysis of 100,000 orders (2023–2025)

![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![SQL](https://img.shields.io/badge/SQL_Only-orange?style=for-the-badge)
![Data](https://img.shields.io/badge/Data-Synthetic-lightgrey?style=for-the-badge)

| 💰 Revenue | 📦 Delivered orders | 🧾 Avg order value | 📈 Growth in 2025 |
|:---:|:---:|:---:|:---:|
| **₹208.43 Cr** | **80,679** | **₹25,835** | **+68.2%** |

</div>

## 🔍 Key insights
- 💎 **25.6%** of delivered orders (₹25,000+) bring **77.4%** of revenue
- 👑 Premium customers are **14%** of buyers but give **34%** of revenue
- 📱 One smartwatch earns **21%** of item revenue
- 🏆 Maharashtra leads with **₹29.10 Cr**
- ⚠️ **17.6%** of orders were cancelled, returned or failed

## 💡 Recommendations
1. Retain Premium customers
2. Reduce dependence on one product
3. Prepare stock before October
4. Find out why orders fail

## 📸 Results

<details>
<summary><b>🏆 Top 5 states</b></summary>

![Top 5 states](IMAGES/state_revenue.png)
</details>

<details>
<summary><b>💰 Order value groups</b></summary>

![Order value](IMAGES/order_value.png)
</details>

<details>
<summary><b>👥 Customer segments</b></summary>

![Customer segments](IMAGES/customer_segments.png)
</details>

<details>
<summary><b>📅 Yearly and monthly trend</b></summary>

| Year | Revenue | Growth |
|---|---|---|
| 2023 | ₹57.42 Cr | - |
| 2024 | ₹56.31 Cr | -1.9% |
| 2025 | ₹94.70 Cr | +68.2% |

[See all 36 months](Monthly_Trends.csv)
</details>

## 🗂️ ER Diagram
![ER Diagram](er_diagram.png)

## 🛠️ Project details
**Skills:** Joins · GROUP BY · HAVING · CASE · CTEs · RANK · LAG

**Files:** `01` create and load → `02` basics → `03` summaries → `04` joins → `05` advanced

**Dataset:** [Indian E-Commerce dataset (Kaggle)](https://www.kaggle.com/code/tolstoyjustin/festival-shifted-net-demand-forecasting/input). The data is synthetic, so findings don't describe a real company.

## ▶️ How to run
1. Download the dataset and place `customers.csv`, 
`products.csv`, `orders.csv` and `order_items.csv` in `C:/
SQL_DATA/`.
2. In MySQL, run `CREATE DATABASE INDIAN_ECOMMERCE;`.
3. Enable `OPT_LOCAL_INFILE=1` in the Workbench connection 
settings.
4. Run the files in order.

---
<div align="center">

👩‍💻 **Gayatri Choudhary** · [GitHub](https://github.com/InsightWithGayatri) · [LinkedIn](https://linkedin.com/in/gayatri-choudhary16)

</div>
