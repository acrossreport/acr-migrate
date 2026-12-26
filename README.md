# ACR Migrate

ACR Migrate converts report definition files into [ACR (Across Report Renderer)](https://acrossreport.com) design definitions (`<name>.template.json`). Windows (x64 and ARM64), macOS (Apple Silicon and Intel) and Linux (x64 and ARM64).

| Source | Extension |
|---|---|
| ActiveReports | `.rpx` |
| Crystal Reports | `.rpt` |
| Microsoft RDL / RDLC / RDLX | `.rdl` `.rdlc` `.rdlx` |
| JasperReports | `.jrxml` |
| FastReport | `.frx` |
| DevExpress XtraReports (XML) | `.repx` |

## Download

Download the ZIP for your PC from [Releases](../../releases) and extract it: `acr-migrate-windows-x64.zip` (Intel / AMD) or `acr-migrate-windows-arm64.zip` (ARM64). For Linux, use `acr-migrate-linux-x64.zip` (x64) or `acr-migrate-linux-arm64.zip` (ARM64, glibc 2.34 or later). For macOS, use `acr-migrate-macos-arm64.zip` (Apple Silicon) or `acr-migrate-macos-x64.zip` (Intel). No installation is required.

## Usage

The examples use the x64 file name. On Windows ARM64, use `acr-migrate-windows-arm64`. On Linux, use `./acr-migrate-linux-x64` (x64) or `./acr-migrate-linux-arm64` (ARM64). On macOS, use `./acr-migrate-macos-arm64` (Apple Silicon) or `./acr-migrate-macos-x64` (Intel). The macOS files are signed and notarized; an internet connection may be needed the first time you run them.

```
acr-migrate-windows-x64 Report.rpx
acr-migrate-windows-x64 C:\reports -o C:\output
```

Give one or more files or folders. Each result is written next to its source, or into the folder given with `-o`. A `.template.json` file that is not an ACR definition is never overwritten. Messages are shown in Japanese.

## Limitations

RPT reading is experimental and uses [rpt-rs](https://github.com/blasvicco/rpt-rs) (unofficial, MPL-2.0; no SAP software is required). Charts, cross-tabs, subreport contents and image contents are not converted, and formulas and summaries are copied by name only. Japanese RPT files have not been tested.

Conversion is best-effort. Unsupported items (charts, subreports, barcodes and the like) and unreadable expressions are reported as notes. Table positions may be estimated. Check and adjust the result in ACR Designer.

## Support

Provided free of charge with no warranty or support obligation. Paid migration support is available on request: across.support@gmail.com

## License

Copyright (C) 2026 Across Systems Corporation.

Free to run and redistribute. Decompilation and modification are prohibited. See LICENSE.txt.

Product names are trademarks of their respective owners. This tool is not affiliated with or endorsed by them.
