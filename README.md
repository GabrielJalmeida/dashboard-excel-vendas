# 📊 Sales Dashboard — Construction Materials (2025)

Analysis and interactive dashboard developed 100% in **Excel**, from a sales database of a construction materials store throughout 2025. The project covers the entire workflow: organization and treatment of the data, creation of pivot tables and construction of a management dashboard to track revenue, profit, sales channels and team performance.

I made this project as part of my career transition into the data/technology field, applying in practice the Excel I use in my day-to-day work (I come from the sales field, so reports and spreadsheets have always been part of my routine) in a more structured case, with a clear pipeline of raw data → treated data → dashboard.

## 🖼️ Dashboard Preview

![Sales Dashboard](imagens/dashboard.png)

## 🎯 Objective

Simulate the routine of an analyst inside a company in the construction sector: consolidate thousands of sales entries, turn that into reliable indicators and deliver a dashboard that any manager can interpret in a few seconds — without needing to touch any formula.

## 🗂️ Database structure

The `Vendas_Materiais_Construcao_2025.xlsx` spreadsheet is organized into 5 tabs:

| Tab | Content |
|---|---|
| `Vendas_2025` | Raw transaction database (7.493 sales, 19 columns) |
| `Produtos` | Product registry, categories, suppliers and average prices/costs |
| `Metas` | Monthly revenue, profit and quantity sold targets |
| `Tabelas_Dinamicas` | Supporting pivot tables (by salesperson, product, city, channel, category) |
| `DashBoard` | Final dashboard, with KPIs, charts and data slicers |

Raw database columns: sale date, month/year, product code and name, category and subcategory, supplier, city and state, salesperson, sales channel, quantity sold, unit price and cost, unit and total profit, and payment method.

## 🧹 Data treatment

Before going to the pivot tables, the raw data went through a cleaning and standardization step, since they come from manual entries and present inconsistencies common in this type of database:

- Text standardization (capitalization of cities, categories and payment methods, removal of extra spaces)
- Unification of the date format
- Conversion of numeric and monetary fields to the correct types
- Standardization of product and category names, aligning with the registry in the `Produtos` tab
- Checking for duplicates and missing values

**Before:**
![Before treatment](imagens/limpeza1.png)

**After:**
![After treatment](imagens/limpeza2.png)

## 📈 What the dashboard shows

The dashboard was built with pivot tables and pivot charts connected by data slicers (Month, State, Salesperson and Sales Channel), allowing everything to be filtered at the same time:

- **Gross Profit** (main indicator, with margin over revenue)
- **Net Profit by Month (2025)** — monthly evolution
- **Net Profit by State** — comparison among the 6 states served
- **Net Profit by Sales Channel** — Loja Física, Site and WhatsApp
- **Top 10 Best-Selling Products** (by quantity)
- **Top 5 Cities by Net Profit**
- **Top 10 Salespeople by Net Profit**

## 🔎 Main insights (year 2025)

- **Total revenue:** R$ 10.999.926,55
- **Total profit:** R$ 4.401.130,15 (average margin of ~40%)
- **Total quantity sold:** 1.072.089 units, in 7.493 sales
- **Most profitable category:** Telhas, followed by Blocos and Cimento
- **State with the highest profit:** São Paulo, followed by Paraná and Minas Gerais
- **Most profitable channel:** Loja Física, ahead of WhatsApp and Site
- **Best salesperson of the year:** Carlos Mendes

## 🛠️ Techniques and resources used

- Pivot Tables (Pivot Tables)
- Pivot Charts (line, bars, pie)
- Data Slicers (Slicers) connected to multiple pivot tables
- Consolidation and support formulas (SOMASE/SOMASES, PROCV/ÍNDICE+CORRESP)
- Conditional formatting and monetary number formatting
- Organization in separate tabs (raw data, registry, targets, calculations and presentation)

## 🎥 Demo

Watch the dashboard demo:

https://youtu.be/k3qAwfXA6uQ

![Dashboard Demo](imagens/dashboard.gif)

## 📁 Repository structure

```
├── README.md
├── Vendas_Materiais_Construcao_2025.xlsx
└── imagens/
    ├── dashboard.png
    ├── dashboard.gif
    ├── limpeza1.png
    └── limpeza2.png
```

## 🚀 How to use

1. Download the `Vendas_Materiais_Construcao_2025.xlsx` file
2. Open it in Excel (Excel 2016 or higher recommended, for full support for data slicers)
3. Go to the `DashBoard` tab and use the filters (Month, State, Salesperson, Sales Channel) to explore the data

## 👤 About me

I am migrating careers, leaving the sales field for technology, with a focus on development. This project is part of my study portfolio, applying tools I already master (Excel) in more structured analyses.

- LinkedIn: [linkedin.com/in/gabriel-almeida-258453364](https://www.linkedin.com/in/gabriel-almeida-258453364)
- GitHub: [github.com/GabrielJalmeida](https://github.com/GabrielJalmeida)

