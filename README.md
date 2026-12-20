# Inventory Analyzer – FMCG & Quick Commerce Operations Portal
![Inventory Analyzer Dashboard](inventory-analyzer-dashboard.webp)

🚀 **[Live Demo – Open Inventory Analyzer](https://script.google.com/a/*/macros/s/AKfycbxTV-2bEn7Z_92po0ccfrenQveHA8fi90maO4tHdkrkoZvhQ0JGFtgL9t4qLK1PQqVsww/exec?utm_source=chatgpt.com)**

A browser-based inventory analysis tool concept built for FMCG warehouses, dark stores and quick-commerce operations. It turns uploaded Excel/CSV inventory data into an operational view of batch-level stock, expiry exposure, dispatch eligibility, FEFO priorities and stock ageing.

> **Project type:** Portfolio / demonstration project  
> **Primary domain:** FMCG, Supply Chain, Warehouse Operations, Quick Commerce  
> **Data handling:** Uploaded data is processed in the browser for the analysis session; it is not intended to be stored as a permanent operational database.

## Why this project

In FMCG and quick-commerce environments, inventory decisions are time-sensitive. Teams need to identify batches that are expired or approaching expiry, understand which stock is eligible for dispatch, and prioritise older-expiry batches before they become write-offs. A SKU-level total alone is not sufficient because the same SKU can exist in several batches with different manufacturing, GRN and expiry dates.

The Inventory Analyzer was designed around that operational problem. It keeps inventory at batch level and provides analysis that can support daily warehouse and dark-store decisions.

## Key capabilities

- **Excel / CSV upload:** Load an inventory file and preview the records before analysis.
- **Inventory overview:** Summarise the uploaded inventory and highlight areas requiring attention.
- **Expiry analysis:** Identify batches in configurable expiry windows, including 1–4 weeks and 1–3 months.
- **Batch-level analysis:** Treat each batch separately even when multiple batches belong to the same SKU.
- **Dispatch eligibility:** Flag inventory with less than the configured 30-day remaining shelf-life threshold as not eligible for dispatch under the demonstration business rule.
- **FEFO analysis:** Support First Expiry, First Out prioritisation so batches with earlier expiry dates can be considered first.
- **Stock ageing:** Analyse inventory age using the GRN date.
- **Warehouse and category views:** Break down inventory exposure by warehouse and product category.
- **Data-quality checks:** Identify invalid date relationships and other records that need review.
- **Export:** Download filtered or analysed records in Excel / CSV format.

## Business rules and validation logic

The following rules are used as the project's illustrative FMCG operating assumptions. Actual dispatch and shelf-life policies should always be configurable to match the retailer, category, supplier and customer requirements.

1. `Manufacturing_Date <= GRN_Date <= Today`
2. `Expiry_Date > Manufacturing_Date`
3. A batch with fewer than 30 days remaining before expiry is flagged as **not dispatch eligible** under the default rule.
4. Expiry windows are evaluated at batch level, not only at SKU level.
5. FEFO ordering uses the earliest expiry date as the primary priority; operational execution may also need warehouse, location, quality-hold and allocation constraints.
6. Stock ageing is calculated from the GRN date.

The date fields in the sample data are represented as `DD-MM-YYYY` text to avoid spreadsheet locale and date-serial interpretation differences during browser-side parsing.

## Technology stack

- **Google Apps Script** – web-app entry point and deployment wrapper.
- **HTML5** – application structure.
- **CSS3** – layout, styling and responsive interface.
- **JavaScript** – client-side data processing, business rules, filters and interactions.
- **SheetJS (xlsx)** – reading Excel workbooks in the browser and supporting spreadsheet export workflows.
- **CSV / Excel** – input and output data formats.

## High-level workflow

1. User opens the deployed Apps Script web app.
2. User uploads an Excel or CSV inventory file.
3. The browser reads the file and prepares a structured batch-level dataset.
4. Date fields and required columns are checked before analysis.
5. JavaScript applies expiry, dispatch, FEFO and ageing rules.
6. Dashboard views and filtered tables present the results.
7. User exports the relevant report for operational follow-up.

## Data model

The demonstration dataset uses these fields:

| Field | Purpose |
|---|---|
| `SKU_ID` | Product / SKU identifier |
| `Product_Name` | Product description |
| `Category` | FMCG category |
| `Batch_ID` | Unique batch identifier |
| `Manufacturing_Date` | Manufacturing date |
| `Expiry_Date` | Batch expiry date |
| `Warehouse_ID` | Warehouse / fulfilment centre identifier |
| `Available_Qty` | Available quantity |
| `Unit_Cost` | Unit cost used for indicative inventory valuation |
| `GRN_Date` | Goods Receipt Note date |
| `Supplier_Name` | Supplier / vendor name |
| `Shelf_Life_Days` | Product shelf-life reference field |

## Challenges addressed

### 1. SKU-level totals hide batch-level expiry risk

A single SKU may have several batches with different expiry dates. Aggregating only at SKU level can hide a near-expiry batch behind healthier stock. The analysis therefore needs to preserve batch identity and evaluate each batch independently.

### 2. Date parsing and spreadsheet locale differences

Excel date cells can be represented as serial values and interpreted differently by spreadsheet libraries or browser locale settings. This can lead to incorrect date comparisons. The sample data uses explicit `DD-MM-YYYY` text values, and the application needs a consistent date parser before applying business rules.

### 3. Turning operational policy into clear logic

A shelf-life threshold is not just a visual indicator; it changes dispatch decisions. The project makes the 30-day threshold explicit so that users can see which batches are flagged. In a production rollout, this threshold should be configurable by category, SKU, customer or channel rather than assumed universal.

### 4. Keeping the tool lightweight

For a quick operational review, a full database setup may be unnecessary. The browser-session processing approach reduces backend complexity and avoids retaining uploaded files as permanent application data. The trade-off is that data is session-based and very large files may be limited by browser memory and processing capacity.

### 5. Making analysis actionable

The goal is not simply to display charts. Expiry, FEFO, ageing and dispatch flags should help an operations user decide which batches to inspect, prioritise, transfer, promote, return or hold, subject to the organisation's SOPs.

## Potential business impact

The tool is intended to improve visibility and decision speed. It can potentially help operations teams:

- identify near-expiry stock earlier and reduce avoidable expiry-related wastage;
- prioritise batches using FEFO and reduce the risk of older stock remaining untouched;
- prevent batches below the configured shelf-life threshold from being dispatched;
- spot ageing inventory and take action before stock becomes slow-moving or obsolete;
- compare expiry and ageing exposure across warehouses and categories;
- reduce manual filtering and repeated spreadsheet work during daily reviews;
- create a consistent report for warehouse, category and inventory follow-up.

**Impact measurement:** No verified reduction in wastage, cost or processing time is claimed here. To quantify impact in a live operation, compare baseline and post-adoption metrics such as expiry write-off value, near-expiry stock value, FEFO adherence, manual report preparation time and dispatch exceptions.

## Sample data

A 10,000-row FMCG-style demonstration dataset is available in the project working files. It is intended for testing and portfolio demonstration, not as real company or customer data. Do not upload confidential inventory, supplier or customer data to a public repository.

Suggested repository location:

```text
sample-data/
  inventory_sample.csv
```

If you publish the full 10,000-row dataset, label it clearly as synthetic/demo data and check that it contains no confidential or personally identifiable information.

## Google Apps Script setup

1. Open [Google Apps Script](https://script.google.com/) and create a new project.
2. Add a server-side file named `Code.gs` and paste the project's `doGet()` function.
3. Add an HTML file named `Index.html` and paste the complete front-end application code.
4. Ensure the HTML file name used by `createHtmlOutputFromFile('Index')` matches `Index` exactly.
5. If SheetJS is loaded from a CDN, verify the script URL and version in `Index.html`; otherwise bundle the library according to its licence and distribution terms.
6. Select **Deploy → New deployment → Web app**.
7. Choose the appropriate execution identity and access level. For a public portfolio demo, use a non-sensitive sample dataset and review access settings before sharing.
8. Deploy, open the generated web-app URL, upload the sample CSV/XLSX and test the key workflows.

## Suggested GitHub repository structure

```text
fmcg-inventory-analyzer/
├── README.md
├── Code.gs
├── Index.html
├── sample-data/
│   └── inventory_sample.csv
├── screenshots/
│   └── inventory-analyzer-overview.png
├── docs/
│   ├── business-rules.md
│   └── testing-checklist.md
└── .gitignore
```

## Testing checklist

- Upload a valid CSV and XLSX file.
- Confirm required columns are detected and missing columns are reported.
- Confirm `DD-MM-YYYY` dates parse consistently.
- Test a batch that expires today, within 7 days, within 30 days, beyond 30 days and beyond 3 months.
- Test multiple batches for the same SKU with different expiry dates.
- Test manufacturing date after GRN date, future GRN date and expiry date before manufacturing date.
- Confirm the 30-day dispatch threshold at the boundary (29, 30 and 31 days remaining).
- Confirm FEFO order within the relevant SKU / warehouse scope.
- Confirm stock ageing uses GRN date.
- Export filtered results and verify row counts and date values.
- Refresh or close the browser and confirm session-based data is not presented as permanently saved.

## Limitations and future enhancements

- Add configurable shelf-life thresholds by category, SKU, customer or sales channel.
- Add warehouse / dark-store transfer recommendations based on demand and expiry exposure.
- Add slow-moving and non-moving inventory classification.
- Add inventory valuation at risk and expiry write-off estimation with validated cost logic.
- Add scheduled alerts for near-expiry batches if connected to a secure backend or notification service.
- Add role-based access, audit logs and secure storage before using real operational data.
- Add automated test cases for date parsing, boundary conditions and FEFO prioritisation.

## Important note

This is a portfolio demonstration and decision-support prototype. It does not replace an organisation's WMS, ERP, quality-control process or approved dispatch SOP. Validate all rules against the applicable business policy before operational use.
