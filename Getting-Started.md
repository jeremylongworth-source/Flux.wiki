# Getting started

## Run from a Windows ZIP

If you received a Windows ZIP, choose **Extract All** and open the
extracted app folder. Keep the files together. Follow `Start here.txt`
and launch **DataBridge.Desktop.exe** from that folder.

You need Python 3.11 or later. The welcome file says whether the ZIP
includes the .NET Desktop Runtime. If it needs a separate runtime, install
the .NET 10 **Desktop Runtime** for your Windows architecture.
[Microsoft .NET 10 downloads](https://dotnet.microsoft.com/en-us/download/dotnet/10.0)

## Build from source

Build the Windows desktop app from a checkout of [Flux](https://github.com/jeremylongworth-source/Flux). Use the .NET 10 SDK to build. The published app needs the .NET 10 Desktop Runtime and Python 3.11 or later.

```powershell
dotnet publish desktop/DataBridge.Desktop.csproj -c Release --self-contained false
.\desktop\bin\Release\net10.0-windows\publish\DataBridge.Desktop.exe
```

Keep the published folder together. Set `DATABRIDGE_PYTHON` to a full Python executable path if Python is outside your PATH.

## Check your setup

Press **F1** and choose **Check setup** to check the installed Python
version and the bundled engine file. If the app needs a different
interpreter, choose **Choose Python…** and select an installed Python
3.11 or later executable. The app uses the choice immediately and
remembers it for your next launch.

**Use default Python** clears the saved choice. The app then uses
`DATABRIDGE_PYTHON` if set, or the `python` command on PATH.

[Python downloads for Windows](https://www.python.org/downloads/windows/)

## Try the example

Press **F1** and choose **Load example** to open the bundled sample files.

Follow [map and review an inventory file](Map-and-Review) to try the bundled example. The [source README](https://github.com/jeremylongworth-source/Flux#readme) lists tests that run without research archives.
