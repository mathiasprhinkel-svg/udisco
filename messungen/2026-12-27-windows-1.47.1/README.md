# UDiSCo 1.47.1 · Archivgrößen vom 27.12.2026

[English summary](../../README.md#measurements) · [Deutsche Zusammenfassung](../../README.de.md#messungen)

`messwerte.csv` enthält 70 Messungen mit dem veröffentlichten Paket 1.47.1 unter Windows 11 (Semikolon), daneben die Größen mit 1.47.0.
`calgary1` und `silesia1` sind die Dateien eines Korpus, nach Namen sortiert und ohne Trennzeichen zu einer Datei zusammengefügt. Alle anderen
Zeilen sind einzeln gepackte Dateien.

```text
udisco-uds7 pack <datei> <archiv.uds7> --ohne-metadaten --stufe mod|max|ultra
udisco-uds7 pack <datei> <archiv.uds7> --ohne-metadaten --target research [--stufe ultra]
```

Nach jedem Packen wurde entpackt und Byte für Byte mit der Eingabe verglichen. Gemessen sind nur Größen.

Gegenüber 1.47.0 sind diese Archive kleiner, weil auch einzelne Textdateien den kleineren Archivkopf bekommen:

| Datei | 1.47.0 B | 1.47.1 B |
|---|---|---|
| asyoulik.txt | 36.217 | 36.015 |
| bib | 24.008 | 23.805 |
| paper1 | 14.699 | 14.607 |
| paper6 | 10.711 | 10.651 |
| progl | 12.360 | 12.243 |
| progp | 8.333 | 8.306 |

**Diese Archive öffnet UDiSCo erst ab Version 1.47.1.** Für Empfänger mit älteren Versionen packt der Schalter `--alter-kopf` mit dem größeren Kopf
wie vor 1.47.0. Silesia als eine Datei fehlt mit `ultra` und `research + ultra`, die Dateien von ThreadCore 1.2.1 wurden nicht erneut gemessen.
