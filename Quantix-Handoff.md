# Export a Quantix request

1. In **Review job**, identify the accepted row’s `source.record`. This is the original source ordinal.
2. In **Export to Quantix**, enter that number and a new handoff folder. For the sample job, use record **1**.
3. Review quarantined rows before selecting **Allow export from a job with quarantined rows**, if needed.
4. Choose **Export request**, then **Copy exported request path**.
5. In Quantix, choose **Import copied request**. The sample produces a **17-item** reorder point. [Quantix wiki](https://github.com/jeremylongworth-source/Quantix/wiki)

Use **Open handoff folder** to find both files. You can also browse for the
request in Quantix using **Import request**.

Keep `request.json` and `lineage.json` together. The lineage records the source location and hashes for the request, job manifest, source, and profile. Only an accepted row can be exported.

[Back to the wiki home](Home)
