# ACR Migrate

ACR Migrate は、帳票定義ファイルを [ACR (Across Report Renderer)](https://acrossreport.com) のデザイン定義(`<名前>.template.json`)に変換します。Windows(x64とARM64)、macOS(Apple SiliconとIntel)、Linux(x64とARM64)で使えます。

| 変換元 | 拡張子 |
|---|---|
| ActiveReports | `.rpx` |
| Crystal Reports | `.rpt` |
| Microsoft RDL / RDLC / RDLX | `.rdl` `.rdlc` `.rdlx` |
| JasperReports | `.jrxml` |
| FastReport | `.frx` |
| DevExpress XtraReports (XML) | `.repx` |

## ダウンロード

[Releases](../../releases) から、お使いのPCに合うZIPをダウンロードして展開してください。`acr-migrate-windows-x64.zip`(Intel / AMD)または `acr-migrate-windows-arm64.zip`(ARM64)です。Linuxでは `acr-migrate-linux-x64.zip`(x64)または `acr-migrate-linux-arm64.zip`(ARM64、glibc 2.34 以降)を使います。macOSでは `acr-migrate-macos-arm64.zip`(Apple Silicon)または `acr-migrate-macos-x64.zip`(Intel)を使います。インストールは不要です。

## 使い方

以下の例はx64版のファイル名です。Windows ARM64版は `acr-migrate-windows-arm64`、Linux版は `./acr-migrate-linux-x64`(x64)または `./acr-migrate-linux-arm64`(ARM64)、macOS版は `./acr-migrate-macos-arm64`(Apple Silicon)または `./acr-migrate-macos-x64`(Intel)に読み替えてください。macOS版は署名・公証済みです。初回の実行時は、インターネット接続が必要になることがあります。

```
acr-migrate-windows-x64 Report.rpx
acr-migrate-windows-x64 C:\reports -o C:\output
```

ファイルかフォルダを1つ以上指定します。結果は変換元と同じ場所、または `-o` で指定したフォルダに作ります。ACR の定義でない `.template.json` は上書きしません。

## 制限

RPT の読み取りは実験段階で、[rpt-rs](https://github.com/blasvicco/rpt-rs)(非公式、MPL-2.0。SAP のソフトは不要)を使っています。グラフ、クロス集計、サブレポートの中身、画像の中身は変換できません。数式・集計は名前だけを移します。日本語の RPT は未確認です。

変換はベストエフォートです。対応していない部品(グラフ、サブレポート、バーコードなど)や読めない式は、注意として表示します。表の位置は推定になることがあります。結果は ACR Designer で確認・調整してください。

## サポート

無償で提供し、動作保証やサポートはありません。移行作業の有償支援は across.support@gmail.com へお問い合わせください。

## ライセンス

Copyright (C) 2026 Across Systems Corporation.

実行・再配布は自由です。逆コンパイル・改変は禁止します。LICENSE.txt をご覧ください。

製品名は各社の商標です。本ツールは各社と提携しておらず、承認も受けていません。
