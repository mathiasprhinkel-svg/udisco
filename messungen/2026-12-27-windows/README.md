# UDiSCo 1.47.0 · Archivgrößen vom 27.12.2026

[English summary](../../README.md#measurements) · [Deutsche Zusammenfassung](../../README.de.md#messungen)

`messwerte.csv` enthält 70 Messungen mit dem veröffentlichten Paket 1.47.0 unter Windows 11 (Semikolon). `calgary1` und `silesia1` sind die Dateien
eines Korpus, nach Namen sortiert und ohne Trennzeichen zu einer Datei zusammengefügt. Alle anderen Zeilen sind einzeln gepackte Dateien.

```text
udisco-uds7 pack <datei> <archiv.uds7> --ohne-metadaten --stufe mod|max|ultra
udisco-uds7 pack <datei> <archiv.uds7> --ohne-metadaten --target research [--stufe ultra]
```

Gepackt wurde ohne Dateimetadaten (Zeiten, Rechte), wie bei der Reihe mit 1.46.6. Mit der Vorgabe des Programms kommen bei kleinen Dateien 19 Byte dazu.
Nach jedem Packen wurde entpackt und Byte für Byte mit der Eingabe verglichen. Gemessen sind nur Größen, die Läufe lagen teils nebeneinander.
Die Vergleichswerte der anderen Programme stehen in [2026-12-25-linux](../2026-12-25-linux/README.md) und [2026-12-26-linux](../2026-12-26-linux/README.md).

Gegenüber 1.46.6 gewinnen die meisten Dateien rund 190 Byte durch den kleineren Archivkopf, die Verfahren sind dieselben. Silesia als eine Datei fehlt
mit `ultra` und `research + ultra`, die Dateien von ThreadCore 1.2.1 wurden nicht erneut gemessen.
