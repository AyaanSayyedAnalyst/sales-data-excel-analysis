
# 📊 Sales Analysis – Retail Orders (2014–2017)

_Analyzing retail sales performance across categories, states, and customers using Excel PivotTables, formulas, and an interactive dashboard._

---

## 📌 Table of Contents
- <a href="#overview">Overview</a>
- <a href="#business-problem">Business Problem</a>
- <a href="#dataset">Dataset</a>
- <a href="#tools--technologies">Tools & Technologies</a>
- <a href="#project-structure">Project Structure</a>
- <a href="#data-cleaning--preparation">Data Cleaning & Preparation</a>
- <a href="#key-findings">Key Findings</a>
- <a href="#dashboard">Dashboard</a>
- <a href="#how-to-run-this-project">How to Run This Project</a>
- <a href="#final-recommendations">Final Recommendations</a>
- <a href="#author--contact">Author & Contact</a>

---
<h2><a class="anchor" id="overview"></a>Overview</h2>

This project analyzes 9,994 retail orders placed between 2014 and 2017 to understand sales and profit performance across product categories, states, and customers. The entire pipeline — cleaning, formulas, pivot analysis, and an interactive dashboard — was built in a single Excel workbook.

---
<h2><a class="anchor" id="business-problem"></a>Business Problem</h2>

Understanding which categories, regions, and customers drive sales and profit is essential for prioritizing inventory, marketing, and retention efforts. This project aims to:
- Identify top-performing sub-categories by sales
- Track profit trends by category over time
- Spot seasonal sales patterns by month
- Identify top customers by sales
- Determine which states drive the most revenue
- Track customer base growth year over year

---
<h2><a class="anchor" id="dataset"></a>Dataset</h2>

- `salesdata.csv` — raw order-level data (Order Date, Customer Name, State, Category, Sub-Category, Product Name, Sales, Quantity, Profit)
- 9,994 rows spanning 2014–2017, no missing values

---

<h2><a class="anchor" id="tools--technologies"></a>Tools & Technologies</h2>

- Microsoft Excel
  - PivotTables & PivotCharts
  - Slicers (Category, Year)
  - Formulas: `SUM`, `SUMIF`, `SUMIFS`, `AVERAGE`, `AVERAGEIF`, `AVERAGEIFS`, `MAX`, `MAXIFS`, `MIN`, `MINIFS`, `IF`
  - Text functions: `CONCAT`, `LEN`
  - Conditional formatting (date-based highlighting with `YEAR`/`MONTH`)
  - Macro (VBA) for one-click data cleaning and formatting
- GitHub

---
<h2><a class="anchor" id="project-structure"></a>Project Structure</h2>

```
sales-analysis/
│
├── README.md
├── Sales_Analysis_Report.md      # Full write-up of findings
├── salesdataproject.xlsm         # Excel workbook (data, pivots, dashboard, macros)
├── salesdata.csv                 # Raw source data
│
├── images/
│   └── dashboard.png             # Dashboard screenshot
```

---
<h2><a class="anchor" id="data-cleaning--preparation"></a>Data Cleaning & Preparation</h2>

- Verified no null values across all 9 columns
- Derived Year/Month fields from Order Date using conditional formatting formulas
- Built a macro (`Ctrl+Shift+Q`) to clean and format the raw data table in one click
- Used `IF` logic to flag each order as "Profitable" or "Unprofitable" based on the Profit column

---
<h2><a class="anchor" id="key-findings"></a>Key Findings</h2>

1. **Sales by Sub-Category**: Phones ($330K), Chairs ($328K), and Storage ($224K) lead; Fasteners and Labels trail
2. **Profit by Category Over Time**: Technology and Office Supplies show steady year-over-year profit growth; Furniture profit is flat and volatile
3. **Monthly Sales Pattern**: November, September, and December are peak months; January and February are slowest — a clear Q4 seasonal pattern
4. **Top 5 Customers by Sales**: Sean Miller ($25K), Tamara Chand ($19K), Raymond Buch ($15K), Tom Ashbrook ($15K), Adrian Barton ($14K)
5. **Sales by State**: California ($458K) and New York ($311K) far outpace all other states
6. **Customer Growth**: Customer count dipped in 2015 (573) but grew steadily to 693 by 2017

📄 Full write-up with tables and commentary: [`Sales_Analysis_Report.md`](./Sales_Analysis_Report.md)

---
<h2><a class="anchor" id="dashboard"></a>Dashboard</h2>

- Interactive Excel dashboard (PivotTables + PivotCharts) with Category and Year slicers, showing:
  - Sales by Category (Sub-Category breakdown)
  - Profit Gained Over Time
  - State-wise Sales (map)
  - Customer Count by Year
  - Top 5 Customers
  - Monthly Sales trend

![Sales Analysis Dashboard](images/Screenshot%202025-08-04%20182708.png)

---
<h2><a class="anchor" id="how-to-run-this-project"></a>How to Run This Project</h2>

1. Clone the repository:
```bash
git clone https://github.com/yourusername/sales-analysis.git
```
2. Open `salesdataproject.xlsm` in Microsoft Excel (enable macros to use the data-cleaning button)
3. Explore the `Dashboard` tab and use the Category/Year slicers to filter the view
4. Review findings in [`Sales_Analysis_Report.md`](./Sales_Analysis_Report.md)

---
<h2><a class="anchor" id="final-recommendations"></a>Final Recommendations</h2>

- Double down on Technology and Office Supplies — both show steady profit growth
- Review Furniture pricing/shipping costs to address flat margins despite solid sales
- Plan inventory and staffing around Q4 seasonality (Sept–Dec)
- Launch a loyalty program targeting the top 5 customers by sales
- Prioritize California and New York in regional marketing efforts
- Keep tracking customer count year over year to sustain acquisition growth

---
<h2><a class="anchor" id="author--contact"></a>Author & Contact</h2>

**Ayaan Sayyed**  
Data Analyst  
📧 Email: ayaansayyed445@gmail.com  
🔗 [LinkedIn](https://www.linkedin.com/in/ayaan-sayyed-aba0a9250/)
