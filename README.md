# 🛒 Indian E-Commerce Sales Analysis using SQL

## 🎯 Objective
To find where revenue comes from across products, locations, customers and time, using only MySQL.

## 📦 Dataset
[Indian E-Commerce Customer & Order Intelligence Dataset](https://www.kaggle.com/code/tolstoyjustin/festival-shifted-net-demand-forecasting/input) from Kaggle, covering 2023 to 2025.

**This is synthetic data.** The findings do not describe any real company.

Tables used:

| Table | Rows |
|---|---|
| CUSTOMERS | 25,000 |
| PRODUCTS | 550 |
| ORDERS | 100,000 |
| ORDER_ITEMS | 254,331 |

## 🛠️ SQL skills used
Table creation with primary and foreign keys, bulk loading, filtering, aggregation, `GROUP BY` and `HAVING`, joins, `CASE`, CTEs, `RANK` and `LAG`.

## 🗂️ ER Diagram

```mermaid
erDiagram
    CUSTOMERS ||--o{ ORDERS : places
    ORDERS ||--o{ ORDER_ITEMS : contains
    PRODUCTS ||--o{ ORDER_ITEMS : "appears in"

    CUSTOMERS {
        varchar CUSTOMER_ID PK
        varchar CUSTOMER_SEGMENT
        varchar STATE
    }
    ORDERS {
        varchar ORDER_ID PK
        varchar CUSTOMER_ID FK
        date ORDER_DATE
        varchar ORDER_STATUS
        decimal FINAL_AMOUNT
    }
    ORDER_ITEMS {
        varchar ORDER_ITEM_ID PK
        varchar ORDER_ID FK
        varchar PRODUCT_ID FK
        int QUANTITY
        decimal ITEM_REVENUE
    }
    PRODUCTS {
        varchar PRODUCT_ID PK
        varchar PRODUCT_NAME
        varchar CATEGORY
        decimal PRICE
    }
```

## 📁 Files
| File | Contents |
|---|---|
| `01_CREATE_AND_LOAD.sql` | Creates the tables and loads the data |
| `02_BASIC_QUERIES.sql` | Basic exploration |
| `03_SUMMARY_QUERIES.sql` | Summaries by status, state, category and city |
| `04_JOIN_QUERIES.sql` | Category, order value and customer segment analysis |
| `05_ADVANCED_QUERIES.sql` | Top products and monthly growth |

## 🔍 Key findings
Revenue figures are for delivered orders unless stated otherwise.

- **Orders:** 80.7% of orders were delivered. 17.6% were cancelled, returned or failed.
- **Sales:** 80,679 delivered orders generated ₹208.43 crore, with an average order value of ₹25,835.
- **States:** Maharashtra leads with ₹29.10 crore. The top five states bring in about 51% of revenue.
- **Cities:** Mumbai, Pune and Nagpur have the most orders (all order statuses).
- **Categories:** Electronics earns about 50% of item revenue.
- **Top product:** one smartwatch (PROD10246) earns ₹42.34 crore, about 21% of item revenue.
- **Order value:** orders of ₹25,000 or more are 25.6% of delivered orders but 77.4% of revenue.
- **Customers:** Premium customers are about 14% of buyers but bring in about 34% of revenue.
- **Growth:** revenue fell 1.9% in 2024 and grew 68.2% in 2025. October to December made up 44% of 2025 revenue.

Category and product figures use `ITEM_REVENUE`. Other revenue figures use `FINAL_AMOUNT`, so their totals differ.

## 📅 Yearly trend

| Year | Revenue | Growth |
|---|---|---|
| 2023 | ₹57.42 crore | - |
| 2024 | ₹56.31 crore | -1.9% |
| 2025 | ₹94.70 crore | +68.2% |

## 📸 Query results

### Top 5 states by revenue
![Top 5 states by revenue](IMAGES/state_revenue.png)

### Revenue by order value
![Revenue by order value](IMAGES/order_value.png)

### Customer segments
![Customer segments](IMAGES/customer_segments.png)

[See all 36 Months Trend](Monthly_Trends.csv)

## 💡 Recommendations
1. Focus retention offers on Premium customers.
2. Reduce dependence on a single product by promoting other strong products.
3. Plan stock and delivery capacity before October.
4. Investigate why orders are cancelled, returned or failed.

## ▶️ How to run
1. Download the dataset and place `customers.csv`, `products.csv`, `orders.csv` and `order_items.csv` in `C:/SQL_DATA/`.
2. In MySQL, run `CREATE DATABASE INDIAN_ECOMMERCE;`.
3. Enable `OPT_LOCAL_INFILE=1` in the Workbench connection settings.
4. Run the files in order.

## 👩‍💻 Author
**Gayatri Choudhary** ([@InsightWithGayatri](https://github.com/InsightWithGayatri))
[LinkedIn](https://linkedin.com/in/gayatri-choudhary16)
