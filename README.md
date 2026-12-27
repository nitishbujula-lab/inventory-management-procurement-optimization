# Inventory Management and Procurement Optimization

**Domain:** Inventory and procurement operations  
**Tools:** SAP ERP and SAP EWM operational workflows, Excel, Power BI, Tableau

## Business question

Where do inventory accuracy gaps, lead time delays, and manual purchase requisition work slow down material availability and order processing, and which of those problems should be fixed first?

## Dataset and labelling

This repository is a written summary of operational workflow work. It does not contain a public or simulated dataset, and no employer or customer data is published here. For that reason, this README does not report a quantified before and after result. The KPI definitions below are the measures I would use to track this work in a live operation.

## KPI definitions

| KPI | Definition |
| --- | --- |
| Inventory accuracy | Locations or SKUs where system quantity matches counted quantity, divided by locations or SKUs counted |
| Stockout rate | Demand lines that could not be filled from available stock, divided by all demand lines |
| Supplier lead time | Days from purchase order release to goods receipt, tracked by supplier and material |
| On time receipt rate | Purchase orders received by the promised date, divided by all purchase orders received |
| Purchase requisition cycle time | Time from requisition creation to purchase order release |
| Excess stock share | Value of stock above the agreed maximum level, divided by total inventory value |

## Method

- Managed end to end inventory transactions in ERP systems so stock visibility stayed aligned with procurement and fulfillment operations.
- Reviewed stock movement and lead time patterns to support replenishment decisions and reduce stockout risk.
- Looked for manual steps in purchase requisition handling that could be simplified or automated.
- Used Excel, Power BI, and Tableau reporting to follow inventory accuracy, stock movement, and procurement KPIs.

My SAP EWM experience here is operational use of warehouse workflows. It is not system configuration work.

## Key findings

- The main problems were inventory accuracy gaps, lead time delays, and manual purchase requisition work. Together they slowed material availability and order processing.
- Stock visibility, reorder timing, and lead time review were the areas that needed the closest attention.
- This repository does not publish the underlying counts, so no percentage improvement is claimed here. A live version of this analysis would report each KPI with its numerator, denominator, and time period.

## Recommendations

- Count and investigate the locations with repeated accuracy gaps first, instead of spreading cycle counts evenly.
- Review lead times by supplier and material before changing reorder points, so a supplier delay is not mistaken for a forecasting problem.
- Standardize purchase requisition steps and approval checks to cut manual follow up.
- Review slow moving and excess stock on a regular cycle with procurement, not only when space runs short.

## Tools

SAP ERP and SAP EWM operational workflows, Excel, Power BI, and Tableau.

## Files and how to view

This repository currently contains this README only. There is no dataset, workbook, or dashboard file to run. The structure above shows the business question, the KPI definitions, and the method so the work can be reviewed and repeated on a suitable dataset.

## Limitations

- No public dataset is included, so the findings cannot be reproduced from this repository alone.
- No quantified baseline or outcome is published here, so the size of the improvement is not stated.
- Operational workflow findings depend on local process rules. The same KPI definitions may need adjustment in a different warehouse or ERP setup.
