# Support workload and SLA

Open dashboard.html locally in a browser. All JavaScript and data are included. Choose a queue and priority. Open ticket age is measured at the snapshot. Breach rate divides missed first-response targets by assessable tickets. Awaiting-response tickets count as breaches only after their target expires. In the browser, inspect the oldest open records. In Power BI, select a queue bar to filter the ticket detail table.

## Power BI Desktop

Open [Support.pbip](Support.pbip) with both sibling report and semantic model folders in place. Use Refresh to load the embedded Power Query snapshot. The CSV provides the same rows for inspection. To connect a live export, replace the Records query source in Power Query and preserve its column names and types.
