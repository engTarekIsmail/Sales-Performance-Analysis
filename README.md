# 📊 Sales & Customer Analytics Dashboard — Power BI

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)

> An interactive **Sales & Customer Segmentation Dashboard** built with **Power BI**, featuring RFM-based customer segmentation, month-over-month sales trends, product performance, and customer lifecycle tracking — all in one unified view.

---

## 🖼️ Dashboard Preview

| Overview Page | Sales & Product Breakdown |
|---|---|
| ![Dashboard Page 1](![alt text](image.png)) | ![Dashboard Page 2](![alt text](image-1.png)) |

---

## ✨ Key Features

- 📦 **7 KPI Cards** — Customer Base, Total Sales, AVG Sales per Customer, Number of Orders, Number of Items, AVG Items per Order, AVG Ticket Size
- 🍩 **Total Sales MOM** — Donut chart showing segment-level sales contribution
- 📈 **Customer Focus Line Chart** — Tracks Number of Customers, New Customers, and Last Timers month-by-month
- 📊 **Items Sold by Category & Product** — Horizontal bar chart ranking product categories
- 🏷️ **Items Sold by Segment** — RFM-based segment distribution (Champion, Loyal, At Risk, etc.)
- 🔍 **4 Interactive Filters** — Supplier, Product, Segment, and Date Range Slider

---

## 🗂️ Project Structure

```
📁 Sales-Dashboard-PowerBI/
│
├── 📁 OrderDetails_Data/          # Raw CSV data files
│   ├── Categories.csv
│   ├── Customers.csv
│   ├── Employees.csv
│   ├── Order_Details Data1.csv
│   ├── Orders.csv
│   ├── Products.csv
│   ├── Shippers.csv
│   └── Suppliers.csv
│
├── 📁 Images/                     # Dashboard screenshots
│   ├── dashboard_page1.png
│   └── dashboard_page2.png
│
├── 📄 SalesDashboard.pbix         # Main Power BI file
└── 📄 README.md
```

---

## 🗃️ Data Model

The data model follows a **Star Schema** with one central Fact table and multiple Dimension tables:

| Table | Type | Description |
|---|---|---|
| `Order_Details Data (Fact)` | ⚡ Fact | Core transactional data: sales, quantity, price |
| `Dim - Orders` | 📋 Dimension | Order-level data linked to customers, shippers, employees |
| `Dim - Customers` | 👤 Dimension | Customer details: name, address, country |
| `Dim - Products` | 📦 Dimension | Product info linked to categories and suppliers |
| `Dim - Categories` | 🏷️ Dimension | Product category names and descriptions |
| `Dim - Suppliers` | 🏭 Dimension | Supplier contact and location info |
| `Dim - Shippers` | 🚚 Dimension | Shipping company details |
| `Dim - Employees` | 👷 Dimension | Employee info for order assignment |
| `DimDate` | 📅 Dimension | Date table with Month, Quarter, Week fields |
| `Customer Insights Table` | 🔍 Calculated | RFM scores: Behavior, Frequency Score, First/Last Seen |

---

## 📋 Requirements

### Software
- **Power BI Desktop** — Version 2.115 or later
  - Download: [https://powerbi.microsoft.com/desktop](https://powerbi.microsoft.com/desktop)

### Data Files
All 8 CSV files must be present in the `OrderDetails_Data/` folder:

| File | Description |
|---|---|
| `Categories.csv` | Product categories |
| `Customers.csv` | Customer master data |
| `Employees.csv` | Employee records |
| `Order_Details Data1.csv` | Transactional order line items (Fact) |
| `Orders.csv` | Order headers |
| `Products.csv` | Product catalogue |
| `Shippers.csv` | Shipping companies |
| `Suppliers.csv` | Supplier information |

---

## 🚀 Getting Started

1. **Clone the repository**
   ```bash
   git clone https://github.com/YOUR_USERNAME/Sales-Dashboard-PowerBI.git
   cd Sales-Dashboard-PowerBI
   ```

2. **Open the dashboard**
   - Launch **Power BI Desktop**
   - Open `SalesDashboard.pbix`

3. **Refresh the data source** *(if prompted)*
   - Go to **Home → Transform Data → Data Source Settings**
   - Update the file path to point to your local `OrderDetails_Data/` folder
   - Click **Refresh**

---

## 📐 DAX Measures Used

Some of the key calculated measures in this report:

```dax
-- Total Sales
Total Sales = SUM(Order_Details[Total Sales])

-- Average Ticket Size
AVG Ticket Size = DIVIDE([Total Sales], [Number of Orders])

-- AVG Sales per Customer
AVG Sales per Customer = DIVIDE([Total Sales], DISTINCTCOUNT(Order_Details[CustomerID]))

-- New Customers (Month)
New Customers = 
CALCULATE(
    COUNTROWS(VALUES(Order_Details[CustomerID])),
    FILTER(
        'Customer Insights Table',
        'Customer Insights Table'[FIRST SEEN] = MIN(DimDate[Month])
    )
)
```

---

## 🎯 Customer Segments (RFM)

| Segment | Description |
|---|---|
| 🏆 01 - Champion | Bought recently, buy often, highest spenders |
| 💛 02 - Loyal Customer | Regular buyers with good frequency |
| 🌱 03 - Potential Loyalist | Recent customers with average frequency |
| ⚠️ 07 - Cannot Lose Them | High-value customers who haven't bought recently |
| 🔴 09 - At Risk | Past frequent buyers, now inactive |
| 💤 10 - Hibernating | Low recency, low frequency |
| ❌ 11 - Lost | Longest inactive period, lowest scores |

---

## 👤 Author

**Tarek Ismail**
- GitHub: https://github.com/engTarekIsmail
- LinkedIn: https://www.linkedin.com/in/tarek-shabana-76318732b/

---

## 📄 License

This project is licensed under the **MIT License** — feel free to use, modify, and share.

---

> ⭐ If you found this project useful, please consider giving it a star!
