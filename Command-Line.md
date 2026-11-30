# Command line

```powershell
python -B databridge.py inspect-profile examples/profile.json
python -B databridge.py preview examples/stock.csv examples/profile.json --sample
python -B databridge.py map examples/stock.csv examples/profile.json sample-job
python -B databridge.py verify examples/stock.csv examples/profile.json sample-job
python -B databridge.py export-calcbench sample-job 1 sample-handoff --allow-quarantine
```

For `preview`, `map`, and `verify`, exit `0` means no rows were quarantined, `1` means the operation completed with quarantine, and `2` indicates an error. The bundled sample returns `1` for those three commands. The job folder contains the manifest plus separate JSONL files for accepted rows, quarantined rows, and issues.

[Back to the wiki home](Home)
