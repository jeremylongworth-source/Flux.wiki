# Map and review an inventory file

1. Open [the sample mapping profile](https://github.com/jeremylongworth-source/Flux/blob/main/examples/profile.json) and select [the sample inventory file](https://github.com/jeremylongworth-source/Flux/blob/main/examples/stock.csv).
2. Use **Preview** to check the counts and sample output without creating a job. For your own profile, edit source column names and trim settings in the grid. Choose **Apply JSON** if you edited the profile JSON directly.
3. Choose a new job folder and select **Map to new job**. The sample has **one accepted and one quarantined row**.
4. Use **Show accepted**, **Show quarantine**, and **Show issues** to explore the results. Use **Verify job** to replay against the original source and profile.

Keep the original source and applied profile. A different profile, changed source, or edited job output may fail replay. An interrupted map can leave partial files. Check the existing job folder and retry at a new path.

[Back to the wiki home](Home)
