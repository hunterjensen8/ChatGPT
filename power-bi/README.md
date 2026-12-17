# KRE TPS report

Open `KRE TPS.pbip` in Power BI Desktop and keep its `.Report` and `.SemanticModel` folders alongside it. Under **Home → Transform data → Edit parameters**, set **Access Database Path** to the local or Kiewit network path of `KRE TPS Reporting History.accdb`, then refresh. The model reads `TPS_Activity` and `TPS_Snapshots`. It needs the history version of the database with `snapshot_at_utc` and the capture table.

## Report pages

- **TPS Overview** shows counts and cost estimates for active projects and transactions from the latest capture. Select a status or activity bar to filter the record list.
- **Manager Workload** uses the KRE Primary Contact field and shows active items, cost estimates, average days since the requirement was received, and items with a secondary contact. Missing or future received dates are excluded from the age calculation.
- **Weekly History** compares captured records by date and status. Each data point is a full capture of the list for that time. Select a capture to filter the record list.
- **Record Detail** opens by right-clicking a record and selecting **Drill through → Record Detail**. The drillthrough uses the SharePoint ID plus capture time so a historical row opens the correct version. The SharePoint link opens the item as it exists today.

## Metric definitions

`Project Management` is grouped under Projects, and the other populated activity types are grouped under Transactions. The first capture reproduced the active counts in the reference dashboard for both groups.

The transaction cost estimate still needs reconciliation with the reference dashboard. The draft totals the source `Cost Estimate` field in its original units. Completed YTD, prior-week new items, and the 30-day closed/cancelled figures need the current report's date rules or formulas. The recorded Completion Date alone does not reproduce the reference Completed YTD totals.
