# Common use cases

Use Flux when an inventory CSV or TSV needs to be checked against a repeatable mapping before it can be reviewed or used for a calculation.

## Review a warehouse export before handing it off

A warehouse analyst receives a CSV with unfamiliar column names. Open a profile and map the source headers to the expected fields, then use **Preview** to see the accepted and quarantined counts before saving a job. Try the included inventory CSV and profile. Flux accepts **one row** and quarantines **one row** because it lacks safety stock. [Map and review an inventory file](Map-and-Review)

## Send a data correction back to the source team

An operations coordinator needs to tell the source team which rows to fix. After mapping, use **Show quarantine** and **Show issues** to find the field and original record associated with each issue. Keep the original file and applied profile with the job so the team can reproduce the result. When a corrected file arrives, map it to a new job folder and compare the counts. [Map and review an inventory file](Map-and-Review)

## Move a clean inventory row into a reorder calculation

An inventory planner needs a Quantix request with a trace back to the source row. In **Export to Quantix**, use the accepted row's `source.record` and a new handoff folder. Keep the request and lineage files together. For the sample, review the quarantined row and select **Allow export from a job with quarantined rows** before exporting record **1**. Copy the exported request path in Flux, then choose **Import copied request** in Quantix to reproduce a **17-item** reorder point. [Export a Quantix request](Quantix-Handoff)

[Back to the wiki home](Home)
