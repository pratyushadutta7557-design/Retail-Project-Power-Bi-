<div align="center">

# 🏥 Healthcare Power BI Analytics Project

**A multi-hospital financial & operations dashboard built in Power BI**

`10 report pages` · `596 DAX measures` · `6 dimensions + 6 fact tables` · `Star-schema data model`

*Compiled with Power BI · Opened & edited in Power BI Desktop (PBIP project format)*

</div>

---

## 📁 Project Structure

```
Retail-Project-Power-Bi-/
│
├── PowerBI/
│   ├── Healthcare sample project.pbip          # ← PBIP project manifest (open this in Power BI Desktop)
│   ├── Healthcare sample project.Report/        #   report layout, visuals, themes, bookmarks
│   ├── Healthcare sample project.SemanticModel/ #   data model, DAX measures, relationships, queries
│   └── Healthcare_Analytics.pbix                #   compiled / publishable report
│
├── Dataset/
│   ├── DimDate.csv
│   ├── DimDepartment.csv
│   ├── DimFacility.csv
│   ├── DimGLAccount.csv
│   ├── DimPayer.csv
│   ├── DimProductCategory.csv
│   ├── FactFinanceDaily.csv
│   ├── FactOperationsDaily.csv
│   ├── FactPatientDaily.csv
│   ├── FactQualityDaily.csv
│   ├── FactRevenueCycleDaily.csv
│   ├── FactSupplyChainDaily.csv
│   └── SecurityUserFacility.csv
│
├── Screenshots/
│   └── ...                                        #   report page screenshots (Sales_Overview, etc.)
│
├── Documentation/
│   ├── Data_Model.png
│   ├── DAX_Measures.md
│   └── Data_Dictionary.md
│
└── README.md
```

> **Tip:** the `.pbip` manifest references the two sibling folders
> `Healthcare sample project.Report` and `Healthcare sample project.SemanticModel`,
> so **keep the whole `PowerBI/` folder together** — don't copy the manifest out on its own.

---

## 🚀 Getting Started

### Prerequisites
- [Power BI Desktop](https://app.powerbi.com) (current month or later — PBIP support)
- Nothing else. The data model reads straight from CSV files.

### 1. Open the project
Double-click `PowerBI/Healthcare sample project.pbip`, or in Power BI Desktop:
**File → Open a Power BI project (.pbip)**.

### 2. Point the data sources at your `Dataset/` folder
The model loads its 13 CSVs via `File.Contents()` against **absolute local paths**
that were used when the model was built. If the files aren't where the queries expect
them, you'll see *Data source* errors on first refresh.

- **File → Options → Data source settings**, or edit each query
  (**Transform Data → Data source settings**) and browse to your `Dataset/*.csv`.
- For a clean, shareable setup, consider replacing the 13 `Csv.Document(File.Contents("C:\…"))`
  sources with a **folder source** that points at `Dataset/`, so the model is portable.

### 3. Refresh
**Home → Refresh**. The import-mode model loads all 13 files into memory.

> **Publishing:** `PowerBI/Healthcare_Analytics.pbix` is the compiled, publish-ready report.
> Publish it to your Power BI workspace, or publish the `.pbip` workflow if you want
> the editable project to travel with the repo.

---

## 🧭 Report Pages (10)

| # | Page | What it shows |
|---|------|---------------|
| 01 | **Executive** | Board-level KPIs: revenue, margin, encounter volume, hospital ranking |
| 02 | **Financial** | Income statement, budget vs actual, P&L bridge, expense mix |
| 03 | **Revenue Cycle** | RCM net revenue, denials, clean-claim rate, A/R aging, collection rate |
| 04 | **Patient Analytics** | Admissions, LOS, case-mix index, appointment & no-shows |
| 05 | **Emergency Dept** | ED visits, door-to-provider wait, boarding, LWBS |
| 06 | **Bed Capacity** | Licensed / staffed / in-service beds, occupancy, turnaround |
| 07 | **Clinical Quality** | Readmissions, mortality, falls, CLABSI/CAUTI, sepsis, patient experience |
| 08 | **Workforce** | Headcount, FTE, overtime, shift fill rate, labor cost |
| 09 | **Surgery & OR** | OR utilization, first-case on-time, cancellations, surgical P&L |
| 10 | **Supply Chain** | Inventory value, turnover, stockouts, supplier on-time delivery |

---

## 🧬 Data Model

Star schema: **6 dimension tables** feed **6 daily-grain fact tables**, joined through
surrogate keys (`FacilityKey`, `DateKey`, `DepartmentKey`, `GLAccountKey`, `PayerKey`,
`ProductCategoryKey`), plus a `SecurityUserFacility` row-level-security bridge and a
calculated-measures table.

![Data Model](Documentation/Data_Model.png)

| Dimensions | Facts (daily grain) |
|------------|---------------------|
| DimDate · DimFacility · DimDepartment · DimGLAccount · DimPayer · DimProductCategory | FactFinanceDaily · FactOperationsDaily · FactPatientDaily · FactQualityDaily · FactRevenueCycleDaily · FactSupplyChainDaily |

→ **Full table/column definitions:** [Documentation/Data_Dictionary.md](Documentation/Data_Dictionary.md)

---

## 📐 DAX

The model defines **596 measures** (one dedicated calculated table), covering:
core financials, revenue cycle, clinical quality, operations, workforce, supply chain,
budgeting, year-over-year comparisons, targets & performance status, rankings,
reconciliation checks, and presentation helpers.

→ **Grouped measure reference:** [Documentation/DAX_Measures.md](Documentation/DAX_Measures.md)

---

## 📚 Documentation

| File | Contents |
|------|----------|
| [Data_Dictionary.md](Documentation/Data_Dictionary.md) | Every table & column, types, and meaning |
| [DAX_Measures.md](Documentation/DAX_Measures.md) | All measures, grouped by theme |
| [Data_Model.png](Documentation/Data_Model.png) | Visual star-schema diagram |

---

## 📝 Notes & Conventions

- **Import mode:** all tables are in Import mode for fast, self-contained analysis.
- **Surrogate keys:** every fact carries `DateKey`/`FacilityKey`/… so relationships are
  stable and unambiguous; `DimDate` is a full calendar dimension (incl. fiscal periods).
- **Security:** `SecurityUserFacility` maps users → facilities for row-level security
  (map `UserEmail` to the service-principal or user in Power BI service to activate RLS).
- **Targets:** many quality/financial measures carry a paired `… Target` and a
  `… Performance Status` measure (On Target / Above / Below) to drive dashboard traffic-lights.

---

<div align="center">

_Built with ⚡ Power BI &middot; Star-schema modelling &middot; DAX &middot; Row-Level Security_

</div>
