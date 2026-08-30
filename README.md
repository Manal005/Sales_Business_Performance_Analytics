# Sales Performance Dashboard (Power BI)

An interactive Power BI dashboard for analyzing sales performance, profitability, product categories, and customer trends.

---

## Key Metrics (KPIs)
- **Total Revenue:** `$2.30M`
- **Total Earnings (Profit):** `$286.40K`
- **Units Sold:** `37.87K`
- **Profit Margin:** `12.47%`

---

## Dashboard Overview
1. **Revenue Trends:** Tracks yearly sales performance (2016 – 2020).
2. **Category Performance:** Compares revenue across main groups (*Digital Equipment*, *Workspace Fixtures*, *Work Essentials*).
3. **Quarterly Distribution:** Displays revenue changes across quarters (Q1 – Q4).
4. **Top Clients:** Highlights top revenue-generating customers by `Client_ID`.
5. **Interactive Filters (Slicers):** Filter data by Year, Zone, Client Type, Delivery Mode, and Category.

---

## Dataset Summary (`BrainLytics_combined1`)

| Column Name | Description |
| :--- | :--- |
| `Client_ID` & `Client_Type` | Customer identifier and customer type |
| `Main_Group` & `Sub_Group` | Main and sub product categories |
| `Revenue` | Total sales revenue |
| `Earnings` | Total profit |
| `Profit Margin` | Profitability percentage (DAX Measure) |
| `Units_Sold` | Quantity sold |
| `Purchase_Date` & `Dispatch_Date` | Order purchase and dispatch dates |
| `Nation`, `Province`, `Town`, `Zone` | Geographic location details |
| `Delivery_Mode` | Shipping method |

---

## Tools Used
- **Power BI Desktop**
- **DAX**
- **Power Query**