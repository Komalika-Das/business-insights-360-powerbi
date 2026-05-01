
# 📊 Sales & Profitability Analysis | AtliQ Hardware

_Built a comprehensive Power BI analytics solution for AtliQ Hardware, delivering actionable insights across finance, sales, marketing, and supply chain functions to support data-driven decision-making._

---

## 📌 Table of Contents
- <a href="#overview">Overview</a>
- <a href="#business-problem">Business Problem</a>
- <a href="#dataset">Dataset</a>
- <a href="#tools--technologies">Tools and Technologies</a>
- <a href="#data-cleaning--preparation">Data Cleaning and Transformation</a>
- <a href="#research-questions--key-findings">Key Insights</a>
- <a href="#dashboard">Dashboard</a>
- <a href="#final-recommendations">Recommendations</a>
- <a href="#author--contact">Author & Contact</a>

---
<h2><a class="anchor" id="overview"></a>Overview</h2>

This project delivers a business intelligence solution for AtliQ Hardware, a global electronics company specializing in PCs, peripherals, and accessories. Operating across regions such as APAC, North America, and Europe, the company serves customers through retailers, distributors, and direct sales channels. The dashboard provides insights into key KPIs like Net Sales, Gross Margin, and Net Profit, while enabling analysis of customer performance, product trends, forecast accuracy, and operational risks to support data-driven decision-making.

---
<h2><a class="anchor" id="business-problem"></a>Business Problem</h2>

Despite rapid revenue growth, AtliQ Hardware faced declining profitability after expanding into the U.S. market, highlighting issues in cost structure and operational efficiency. The company relied heavily on surveys, intuition, and Excel-based reporting, which limited deep business analysis and timely decision-making. To overcome these challenges and stay competitive, AtliQ adopted a data-driven approach by implementing Power BI as a centralized analytics solution.

---
<h2><a class="anchor" id="dataset"></a>Dataset</h2>

The analysis is based on a combination of SQL databases and Excel files provided as part of the project.

- Excel Files:
   - Operating Expenses  
   - Targets (available only for FY 2022)  
   - Market Share  

- SQL Databases:
   - gdb041
      - Fact Tables: fact_sales_monthly, fact_forecast_monthly
      - Dimension Tables: dim_customer, dim_market, dim_product 
   - gdb056
      - Supporting cost and pricing tables: freight_cost, gross_price, manufacturing_cost, post_invoice_deductions, pre_invoice_deductions

### Data Coverage
- Fiscal Year: September to August  
- Historical Data Range: September 2017 to December 2021  
- Includes both actual sales data and forecast estimates  

---
<h2><a class="anchor" id="tools--technologies"></a>Tools and Technologies</h2>

- Data Cleaning & Transformation: Power Query
- Data Visualization: Power BI
- Data Analysis: DAX

---
<h2><a class="anchor" id="data-cleaning--preparation"></a>Data Cleaning and Transformation</h2>

- Removed leading and trailing spaces
- Standardized naming conventions across datasets
- Created a **dim_date table** for time-based analysis
- Merged **fact_sales_monthly** and **fact_forecast_monthly** into a single table: **fact_actual_estimates**
- Derived calculated fields using related tables:
  - Pre-invoice deductions from percentage tables
  - Cost and pricing metrics integration
- Disabled load for intermediate tables
- Reduced model size and improved performance

---
<h2><a class="anchor" id="research-questions--key-findings"></a>Key Insights</h2>

### Financial Performance
- Net Sales grew significantly from $111M (FY 2019) to $3.74B (FY 2022), reflecting rapid business expansion across regions and product categories.
- Gross Margin stayed relatively stable (~36–41%), but Net Profit % declined from 2.2% (FY 2019) to -14.0% (FY 2022) due to rising operational and logistics costs.

### Regional Performance
- APAC was the highest revenue-contributing region from FY 2019–FY 2022, led by India, with Amazon as the top global customer each year.
- LATAM consistently contributed the lowest revenue across all years, reflecting weaker regional performance.
- North America generated comparatively stronger Gross Margins despite lower revenue contribution than APAC.

### Product Performance
- The Notebook segment was the top-performing category across all fiscal years, with Business laptops leading from FY 2019–FY 2021, while Gaming laptops emerged as the top-performing products in FY 2022.
- The Desktop segment generated the lowest revenue in FY 2020 due to shifting demand toward portable devices during the pandemic, while the Networking segment became the lowest contributor in FY 2022.
- All major product segments operated at negative net profit margins and the issue lies less in product demand and more in pricing strategy, operational costs, and margin optimization.

### Customer Insights
- AtliQ Exclusive consistently ranked among the top-performing customers across the years, generating both high revenue and strong gross margins.
- Customers such as Acclaimed Stores and Digimarket generated high sales volumes but comparatively lower profitability.
- Customer performance varied across years and regions, reflecting differences in pricing strategies, discounting, and profitability contribution.

### Supply Chain Insights
- Forecast Accuracy dropped from ~86% (FY 2019) to ~73% (FY 2020) due to COVID-19 disruptions but improved significantly to ~80% (FY 2021) to 81% (FY 2022).
- Excess Inventory (EI) was higher during FY 2020–FY 2021 due to COVID-19 demand uncertainty and inventory buildup, while Out-of-Stock (OOS) situations increased in FY 2022 as demand recovered rapidly and inventory levels were tightened.

### Market & Growth Trends
- PC Market Share improved consistently between FY 2019–FY 2022 as AtliQ Hardware expanded aggressively across regions and product categories.
- India and Southeast Asia (SE) emerged as key contributors to market share growth by FY 2022.
- Dale remained the market leader across all years, while AtliQ continued strengthening its competitive position against other manufacturers.
- Revenue growth was primarily driven through the Retailer channel, which consistently contributed over 68–71% of total sales across the years.

---
<h2><a class="anchor" id="dashboard"></a>Dashboard</h2>

The Power BI dashboard provides a centralized and interactive view of AtliQ Hardware’s business performance across multiple functional areas. It enables stakeholders to monitor KPIs, analyze trends, identify operational bottlenecks, and support strategic decision-making through dynamic visualizations and drill-through analysis.

🔗 **Interactive Power BI Dashboard:** [Click here to view](https://app.powerbi.com/view?r=eyJrIjoiMWEwN2E0ZjItZjM5Zi00YmM1LWI1YWUtYzhiZDNhM2RhNzEwIiwidCI6ImM2ZTU0OWIzLTVmNDUtNDAzMi1hYWU5LWQ0MjQ0ZGM1YjJjNCJ9&pageName=d76ae7311b87b0988433)

- **Finance View** – P&L analysis, profitability trends, and expense breakdown
![Buiness_Insights 360](images/Finance%20View.png)

- **Sales View** – Customer performance, product sales, and regional revenue analysis
![Buiness_Insights 360](images/Sales%20View.png)

- **Marketing View** – Product and customer segmentation insights
![Buiness_Insights 360](images/Marketing%20View.png)

- **Supply Chain View** – Forecast accuracy, inventory risks, and operational efficiency
![Buiness_Insights 360](images/Supply%20Chain%20View.png)

- **Executive View** – High-level KPI summary for leadership decision-making
![Buiness_Insights 360](images/Executive%20View.png)

---
<h2><a class="anchor" id="final-recommendations"></a>Recommendations</h2>

- Reduce dependency on lower-margin high-revenue regions such as APAC, which contributed approximately 50.7% of total revenue in 2022 but operated at weaker profitability levels.
- Strengthen expansion in higher-margin markets like North America, which achieved the strongest Gross Margin performance at ~ 45% in 2022.
- Improve inventory planning and regional stock allocation to reduce Excess Inventory (EI) during demand uncertainty and Out-of-Stock (OOS) situations during high-demand periods.
- Optimize operational, manufacturing, and freight costs, which increased significantly alongside rapid business expansion between FY 2019–FY 2022.
- Re-evaluate aggressive discounting and pricing strategies across lower-profitability products and regions to improve Net Profit margins.

---
<h2><a class="anchor" id="author--contact"></a>Author & Contact</h2>

**Komalika Das** 
📧 Email: komalikadas0025@gmail.com  
 
