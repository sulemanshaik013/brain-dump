# Linux and Windows commands

## Downloading InfluxDB (Windows)

Purpose: fetches the InfluxDB 2.7.11 Windows archive.

```powershell
wget https://download.influxdata.com/influxdb/releases/influxdb2-2.7.11-windows.zip
```

Notes:

- `wget` is not installed by default on Windows; `Invoke-WebRequest -Uri <url> -OutFile <file>` is the built-in alternative.
- See [InfluxDB](../03-Databases/InfluxDB.md) for the version context.

## Downloading InfluxDB (Linux)

Purpose: fetches the InfluxDB 2.0.7 linux/amd64 archive.

```bash
wget https://download.influxdata.com/influxdb/releases/influxdb2-2.0.7-linux-amd64.tar.gz
```

## Unpacking an archive (PowerShell)

Purpose: extracts a downloaded zip into a tool directory.

```powershell
Expand-Archive .\influxdb2-2.7.11-windows.zip -DestinationPath "D:\Softwares\InfluxData\influxdb\"
```

Notes:

- `Expand-Archive` refuses to merge into a non-empty directory unless `-Force` is passed; `-Force` overwrites existing files.
- For `.tar.gz` on Windows 10+, `tar -xzf <file>` is available.

## Adding the extracted binaries to PATH

```powershell
$env:Path = "D:\Softwares\InfluxData\influxdb;" + $env:Path
```

Notes:

- The change affects only the current session; `setx` or the System Properties dialog persists it.
