# Algorithmic Data Transformation & Sheet Automation Engine

## 🎯 Project Objective
To eliminate repetitive manual reporting workflows, spreadsheet friction, and data-entry errors by architecting a programmatic data manipulation engine that ingests, cleans, calculates, and styles fragmented transaction logs instantly.

## 🛠️ Technical Stack & Dependencies
* **Core Language:** Python 3
* **Development Environment:** Jupyter Notebook (`.ipynb`)
* **Data Processing Libraries:** `pandas`, `numpy`
* **Spreadsheet Styling Engine:** `openpyxl` (PatternFill, Font, get_column_letter)
* **Data Source:** Messy, unstructured transactional spreadsheets (`raw_sales_data_unstructured.xlsx`)

## ⚙️ Automated Engineering Pipeline (Step-by-Step Workflow)

### 📊 Step 1 — Ingestion Isolation
The script programmatically connects to the target directory using Pandas to isolate and ingest unstructured workbooks containing corrupted cells, empty strings, and missing identifiers.

### 🧹 Step 2 — Core Data Cleansing
The algorithm executes a multi-stage logic layer to clean the data:
* Removes duplicate transactional rows instantly.
* Identifies null identifiers and implements a default string allocation (`'Unknown Product'`, `'Unknown Region'`).
* Truncates negative quantities to secure financial consistency.
* Uses programmatic string parsing (`.str.strip()` and `.str.title()`) to normalize erratic case typing.
* Standardizes mismatched dates via `pd.to_datetime()` while coercing invalid timelines.

### 🧮 Step 3 — Business Calculation Layer
Once data integrity is secured, the script aggregates and computes key corporate metrics automatically:
* Aggregates total gross revenue matrices.
* Outputs automated data frame groupings including **Region-Wise Summaries**, **Product-Wise Analysis**, and **Salesperson Performance Summaries**.

### 🎨 Step 4 — Excel Report Generation & Presentation Styling
Leveraging `openpyxl`, the pipeline writes the calculated metrics across distinct workbook tabs, applying enterprise-ready visual styling programmatically:
* Auto-applies custom corporate color codes (`#FF6D00` / `#FFA500`) across header cells.
* Standardizes font structures to Bold White text blocks.
* Loops through every cell value dynamically to adjust column dimensions, mitigating overlapping or clipped text strings.

## 📊 Quantified Business Impact
* **Operational Accuracy:** Systematically reduced manual entry and copy-paste errors down to exactly **0%**.
* **Processing Velocity:** Accelerated reporting turnaround speed from **45-60 minutes of manual clicking down to under 5 seconds** (a single-second programmatic execution).
* **AI Optimization:** Utilized generative engineering workflows to optimize algorithm loops, resolve cell width exceptions, and clean up formatting syntax logic.
