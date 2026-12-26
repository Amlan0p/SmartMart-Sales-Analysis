<div align="center">

# SmartMart Sales Performance Analytics

**End-to-End Retail Analytics Pipeline, Dynamic Streamlit BI Platform & Power BI Dashboard**

Transforms raw transaction-level retail data into verified KPIs, interactive multi-dataset exploration, RFM customer segments, Pareto/ABC classifications, automated Excel workbooks, Power BI star-schema visuals, and a 45-page executive report.

[![Live Demo](https://img.shields.io/badge/Live_App-smartmart.streamlit.app-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)](https://smartmart.streamlit.app/)
[![Python](https://img.shields.io/badge/Python_3-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org)
[![Pandas](https://img.shields.io/badge/Pandas_·_NumPy-150458?style=for-the-badge&logo=pandas&logoColor=white)](https://pandas.pydata.org)
[![Power BI](https://img.shields.io/badge/Power_BI_·_DAX-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)](https://powerbi.microsoft.com)
[![Plotly](https://img.shields.io/badge/Plotly-3F4F75?style=for-the-badge&logo=plotly&logoColor=white)](https://plotly.com)

[Live Streamlit App](https://smartmart.streamlit.app/) · [Screenshots](#-dashboard-screenshots) · [Key Findings](#-verified-business-insights) · [Architecture](#-architecture) · [Local Setup](#-local-setup)

<br />

<img src="docs/assets/streamlit/overview.png" alt="SmartMart Dynamic Streamlit Analytics Platform Overview" width="100%" />

</div>

---

## Overview

**SmartMart Sales Performance Analytics** is a complete data-analytics suite developed by **Team A** at **Cronus Consultants** (mentor: Subhashish Banerjee; contributor: **Amlan Kar**). It combines:

1. A reproducible **9-step Python ETL & analytics pipeline** (`main.py`)
2. A **dynamic multi-dataset Streamlit + Plotly BI platform** (`streamlit_app.py`) that works on the built-in SmartMart CSVs *or* any user-uploaded CSV/Excel dataset
3. The original **6-page classic SmartMart Streamlit dashboard** (`streamlit_app_classic.py`)
4. A **4-page Microsoft Power BI Desktop dashboard** (`.pbix`, Power Query M, **46 DAX measures**, star schema)
5. Automated **10-sheet Excel workbook**, **10 Matplotlib/Seaborn charts**, **TXT insights**, and a **45-page DOCX/PDF report**

> [!NOTE]
> All SmartMart transaction records are **synthetic** (generated deterministically with `RANDOM_SEED = 42` for reproducible analytics). The platform focuses on descriptive & diagnostic BI (no ML forecasting or database backend).

---

## Verified Business Insights

Computed from **`15,075` raw rows → `14,970` cleaned orders** (`75` duplicates and `30` invalid rows removed), spanning **`2023-01-01` to `2024-12-31`**:

| Metric | Value |
| :--- | :--- |
| **Total Revenue** | **`₹189,024,945.86`** (2024: `₹96,863,375.48`, **`+5.1%` YoY**) |
| **Orders / Customers / Units** | `14,970` orders · `2,953` customers · `30,256` units |
| **AOV / Avg Selling Price** | `₹12,626.92` per order · `₹6,247.52` per unit |
| **Top / Lowest Product** | `Laptop` (`₹44.35M`) · `Biscuits (Pack)` (`₹43.85K`) |
| **Top / Lowest Category** | `Electronics` (`₹71.22M`, `37.7%`) · `Grocery` (`₹1.09M`, `0.58%`) |
| **Top / Lowest Region** | `East` (`₹39.66M`, 3,038 orders) · `West` (`₹36.13M`, 3,009 orders) |
| **Peak / Lowest Month** | `November 2023` · `February 2023` |
| **Repeat Customers** | `2,435` repeat (**`82.5%`**) · `518` one-time |
| **Leading Payment Method** | `UPI` (`37.5%` orders, `37.9%` revenue — `₹71.57M`) |
| **Pareto / ABC Split** | **10 of 35 products (`28.6%`)** drive ~80% of revenue (Class A: `9`, B: `11`, C: `15`) |

---

## Dashboard Screenshots

### 1. Dynamic Streamlit Analytics Platform (`streamlit_app.py`)

Works with SmartMart demo data, uploaded `.csv`/`.xlsx`/`.xls` files, or manually entered rows — featuring confidence-based schema detection, interactive data cleaning, Plotly visuals, and in-memory exports.

<table>
  <tr>
    <td width="50%">
      <img src="docs/assets/streamlit/data_preparation.png" alt="Streamlit Data Preparation" />
      <p align="center"><strong>Data Preparation</strong> — Quality scoring, missing/duplicate checks & undoable cleaning</p>
    </td>
    <td width="50%">
      <img src="docs/assets/streamlit/exploratory_analysis.png" alt="Streamlit Exploratory Analysis" />
      <p align="center"><strong>Exploratory Analysis</strong> — Interactive Plotly distributions & slice filters</p>
    </td>
  </tr>
  <tr>
    <td width="50%">
      <img src="docs/assets/streamlit/business_intelligence.png" alt="Streamlit Business Intelligence" />
      <p align="center"><strong>Business Intelligence</strong> — Pareto/ABC, RFM segments & YoY trends</p>
    </td>
    <td width="50%">
      <img src="docs/assets/streamlit/data_management.png" alt="Streamlit Data Management" />
      <p align="center"><strong>Data Management</strong> — Add rows, upload datasets, inspect & remap schema</p>
    </td>
  </tr>
</table>

### 2. Power BI Desktop Dashboard (`SmartMart_Sales_Dashboard_Final.pbix`)

1920×1080 4-page dashboard with **5 synced slicers** (`Date`, `Region`, `Category`, `Product`, `Payment_Mode`) and **46 DAX measures** reconciled against Python.

<table>
  <tr>
    <td width="50%">
      <img src="powerbi/screenshots/01_Executive_Overview.png" alt="Power BI Executive Overview" />
      <p align="center"><strong>Executive Overview</strong></p>
    </td>
    <td width="50%">
      <img src="powerbi/screenshots/02_Product_Performance.png" alt="Power BI Product Performance" />
      <p align="center"><strong>Product Performance</strong></p>
    </td>
  </tr>
  <tr>
    <td width="50%">
      <img src="powerbi/screenshots/03_Regional_Performance.png" alt="Power BI Regional Performance" />
      <p align="center"><strong>Regional Performance</strong></p>
    </td>
    <td width="50%">
      <img src="powerbi/screenshots/04_Customer_Payment.png" alt="Power BI Customer and Payment" />
      <p align="center"><strong>Customer & Payment</strong></p>
    </td>
  </tr>
</table>

### 3. Automated Python Executive Dashboard & Charts

<img src="outputs/charts/executive_dashboard.png" alt="SmartMart Matplotlib Executive Dashboard" width="100%" />

<p align="center"><em>Composite Matplotlib/Seaborn executive dashboard auto-generated by <code>python main.py</code></em></p>

---

## Architecture

```mermaid
flowchart LR
    Raw["Raw CSV<br/>15,075 synthetic rows<br/>(seed = 42)"] --> Pipe["9-Step Python Pipeline<br/>main.py + src/"]
    Pipe --> Clean["Cleaned CSVs<br/>14,970 rows · 2,953 customers · 35 products"]
    Clean --> Charts["10 PNG Charts +<br/>10-Sheet Excel + TXT Insights"]
    Clean --> ST["Dynamic Streamlit App<br/>streamlit_app.py (7 pages)"]
    Clean --> PBI["Power BI Star Schema<br/>.pbix · 46 DAX Measures"]
    Upload["User CSV / XLSX / Manual Rows"] --> ST
```

<details>
<summary><strong>View Star Schema & Data Pipeline Diagrams</strong></summary>
<br />
<table>
  <tr>
    <td width="50%"><img src="docs/assets/diagrams/architecture_overview.png" alt="Architecture Overview" /></td>
    <td width="50%"><img src="docs/assets/diagrams/star_schema.png" alt="Power BI Star Schema" /></td>
  </tr>
</table>
</details>

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **ETL & Analytics** | Python 3, `pandas>=2.0`, `numpy>=1.24`, `openpyxl`, `xlrd` |
| **Interactive Web BI** | `streamlit>=1.40`, `plotly>=5.18` (7-page dynamic platform + 6-page classic app) |
| **Static Charts & Reports** | `matplotlib>=3.7`, `seaborn>=0.12`, 10-sheet Excel workbook, `python-docx` + LibreOffice (45-page PDF) |
| **Enterprise BI** | Microsoft Power BI Desktop, Power Query M, **46 DAX measures**, custom JSON theme |
| **Testing & Audit** | `pytest` (**13 test modules, 93 test functions**), 366 Power BI asset checks, 109 Python-vs-DAX reconciliation checks |

---

## Verification & Quality Audit

- **Unit & Integration Tests:** `13` pytest modules (`93` test functions) across ETL, analytics, schema detection, dynamic UI helpers, and Power BI asset checks.
- **Power BI Static Validation (`validate_powerbi_assets.py`):** **`366` checks passed**.
- **Python vs. DAX Reconciliation (`reconcile_python_vs_dax.py`):** **`109` checks — `106` matched, `3` expected-by-design** (2 repeat-customer filter-context differences in Year 2024 + 1 rounding boundary at `95.004%`).
- **Known `.pbix` Audit Notes:** Documented transparently in `powerbi/verification/pbix_inspection_report.md` and `docs/Testing_Report.md` (e.g., Year-Month line charts currently sorted by measure rather than chronologically, and Top-N filters omitted in the delivered `.pbix`).

---

## Local Setup

No environment variables are required.

```bash
git clone https://github.com/Amlan0p/SmartMart-Sales-Analysis.git
cd SmartMart-Sales-Analysis

python -m venv .venv
source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install -r requirements.txt

# 1. Run the 9-step ETL, analytics, chart & Excel pipeline
python main.py

# 2. Launch the dynamic multi-dataset Streamlit platform
python -m streamlit run streamlit_app.py

# (Optional) Launch the classic 6-page SmartMart dashboard
python -m streamlit run streamlit_app_classic.py
```

### Tests & Verification Scripts

```bash
pytest -q
python powerbi/verification/validate_powerbi_assets.py
python powerbi/verification/reconcile_python_vs_dax.py
python powerbi/verification/inspect_pbix.py
```

### Optional: Rebuild Final Report (DOCX / PDF)

```bash
pip install -r requirements-docs.txt
python docs/make_diagrams.py
python docs/build_documentation.py   # Requires LibreOffice for PDF export
```

---

## Project Structure

```text
SmartMart-Sales-Analysis/
├── config.py                     # Paths, RANDOM_SEED=42, thresholds & chart DPI
├── main.py                       # 9-step pipeline CLI orchestrator
├── streamlit_app.py              # Dynamic 7-page BI platform (supports uploads)
├── streamlit_app_classic.py      # Classic 6-page SmartMart dashboard
├── data/{raw,processed}/         # Synthetic raw & cleaned CSVs + dimension tables
├── src/                          # 21 modules (core pipeline + dynamic BI + classic)
├── tests/                        # 13 pytest test modules (93 test functions)
├── outputs/
│   ├── charts/                   # 10 PNG charts (incl. executive_dashboard.png)
│   ├── reports/                  # business_insights.txt, Excel workbooks
│   └── results/                  # Test & Power BI reconciliation summaries
├── powerbi/
│   ├── SmartMart_Sales_Dashboard_Final.pbix
│   ├── power_query/              # M scripts & DataFolderPath parameter
│   ├── dax/                      # date_table.dax & measures.dax (46 measures)
│   ├── screenshots/              # 4 Power BI Desktop page captures
│   └── verification/             # Asset validation, reconciliation & .pbix inspection
├── documentation/                # SmartMart_Final_Report.{docx,pdf} (45 pages)
└── docs/                         # Report builders, Testing_Report.md, diagrams & screenshots
```

---

## Author

Built by **Amlan Kar** (Team A · Cronus Consultants) — B.Tech CSE Student, Narula Institute of Technology

[![Portfolio](https://img.shields.io/badge/Portfolio-amlan0p.github.io-6D28D9?style=flat-square&logo=googlechrome&logoColor=white)](https://amlan0p.github.io/Portfolio/)
[![GitHub](https://img.shields.io/badge/GitHub-Amlan0p-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/Amlan0p)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Amlan_Kar-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/amlan-kar-961b7b43b)
[![Email](https://img.shields.io/badge/Email-amlankar00%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:amlankar00@gmail.com)
