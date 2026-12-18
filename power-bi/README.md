# KRE TPS report

Open `KRE TPS.pbip` in Power BI Desktop and keep its `.Report` and `.SemanticModel` folders alongside it. Under **Home → Transform data → Edit parameters**, set **Access Database Path** to the full path of your `.accdb` file. Select **OK**, then **Home → Refresh**.

The report accepts `KRE TPS.accdb` with the `KRE Activity Tracker` table as a single capture. **Initial Capture UTC** gives that capture its date and time. The default is the first December 17 capture. When you have a weekly history database, point **Access Database Path** to that file. Its `TPS_Activity` and `TPS_Snapshots` tables supply the timestamps and historical records directly.

## Report pages

- **TPS Overview** uses Kiewit black and gold and shows counts and cost estimates for active and completed projects and transactions. The **Primary manager** slicer shows names from KRE Primary Contact without the SharePoint lookup numbers. Type the start and end dates in **Completion date range** to focus the completed cards and completed rows in the record list. Active items use the latest capture. Select a status or activity bar to filter the record list.
- **Manager Workload** uses the KRE Primary Contact field and shows active items, cost estimates, average days since the requirement was received, and items with a secondary contact. Missing or future received dates are excluded from the age calculation.
- **Weekly History** compares captured records by date and status. Each data point is a full capture of the list for that time. Select a capture to filter the record list.
- **Record Detail** opens when you select one row and use **Open record** above the table. In Power BI Desktop edit mode, Ctrl-click the button. The drillthrough uses the SharePoint ID and capture time so a historical row opens the version you selected. The SharePoint link opens the item as it exists today.

## Metric definitions

`Project Management` is grouped under Projects, and the other populated activity types are grouped under Transactions. The first capture reproduced the active counts in the reference dashboard for both groups.

Completed totals include records with status **Completed**. The report uses **Completion Date** first, **Agreement Executed Date** when that is blank, then **Modified**. Both dates selected in the slicer are inclusive. Set the start date to January 1 and the end date to the reporting date for YTD.

The amount cards total the source **Cost Estimate** field. The supplied Access file and completion date rule give slightly different totals from the reference dashboard. Prior-week new items and the 30-day closed/cancelled metrics still need the existing report’s date rules.
