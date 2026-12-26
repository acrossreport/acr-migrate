# ACR Migrate

`acr-migrate.exe` convertit des définitions de rapports en définitions de conception [ACR (Across Report Renderer)](https://acrossreport.com) (`<nom>.template.json`). Windows (x64) uniquement.

| Source | Extension |
|---|---|
| ActiveReports | `.rpx` |
| Crystal Reports | `.rpt` |
| Microsoft RDL / RDLC / RDLX | `.rdl` `.rdlc` `.rdlx` |
| JasperReports | `.jrxml` |
| FastReport | `.frx` |
| DevExpress XtraReports (XML) | `.repx` |

## Téléchargement

Téléchargez `acr-migrate.exe` depuis les [Releases](../../releases). Aucune installation n’est nécessaire.

## Utilisation

```
acr-migrate Report.rpx
acr-migrate C:\reports -o C:\output
```

Indiquez un ou plusieurs fichiers ou dossiers. Chaque résultat est écrit à côté de sa source, ou dans le dossier indiqué avec `-o`. Un fichier `.template.json` qui n’est pas une définition ACR n’est jamais écrasé. Les messages sont affichés en japonais.

## Limites

La lecture des fichiers RPT est expérimentale et utilise [rpt-rs](https://github.com/blasvicco/rpt-rs) (non officiel, MPL-2.0 ; aucun logiciel SAP n’est requis). Les graphiques, tableaux croisés, contenus des sous-rapports et des images ne sont pas convertis ; les formules et les totaux sont repris par leur nom seulement. Les fichiers RPT en japonais n’ont pas été testés.

La conversion est faite au mieux. Les éléments non pris en charge (graphiques, sous-rapports, codes-barres, etc.) et les expressions illisibles sont signalés. La position des tableaux peut être estimée. Vérifiez et ajustez le résultat dans ACR Designer.

## Assistance

Fourni gratuitement, sans garantie ni obligation d’assistance. Une assistance payante à la migration est disponible sur demande : across.support@gmail.com

## Licence

Copyright (C) 2026 Across Systems Corporation.

Exécution et redistribution libres. La décompilation et la modification sont interdites. Voir LICENSE.txt.

Les noms de produits sont des marques de leurs propriétaires respectifs. Cet outil n’est ni affilié à eux ni approuvé par eux.
