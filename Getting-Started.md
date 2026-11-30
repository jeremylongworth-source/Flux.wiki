# Getting started

Build the Windows desktop app from a checkout of [Flux](https://github.com/jeremylongworth-source/Flux). Use the .NET 10 SDK to build. The published app needs the .NET 10 Desktop Runtime and Python 3.11 or later.

```powershell
dotnet publish desktop/DataBridge.Desktop.csproj -c Release --self-contained false
.\desktop\bin\Release\net10.0-windows\publish\DataBridge.Desktop.exe
```

Keep the published folder together. Set `DATABRIDGE_PYTHON` to a full Python executable path if Python is outside your PATH.

## Check your setup

In the desktop app, press **F1** and choose **Check setup**. This checks
whether the configured Python is version 3.11 or later and the bundled
engine file is present. If Python is missing, install it and reopen the
app. Run `python --version` in PowerShell to see which version Windows
finds. If you need to use a different interpreter, set its full path and run
the app from the same PowerShell window.

```powershell
$env:DATABRIDGE_PYTHON = 'C:\Path\To\python.exe'
```

[Python downloads for Windows](https://www.python.org/downloads/windows/)

## Try the example

Press **F1** and choose **Load example** to open the bundled sample files.

Follow [map and review an inventory file](Map-and-Review) to try the bundled example. The [source README](https://github.com/jeremylongworth-source/Flux#readme) lists tests that run without research archives.
