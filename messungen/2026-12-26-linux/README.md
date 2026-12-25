# UDiSCo 1.46.6 gegen 7-Zip, Zstandard, RAR und ZIP · 26.12.2026

[English summary](../../README.md#measurements) · [Deutsche Zusammenfassung](../../README.de.md#messungen)

`messwerte.csv` enthält alle 28 geprüften Messungen (Semikolon, Dezimalkomma). Die Tabellen im README lassen PPMd mit Ordnung 8 und 12
sowie Zstandard -19 aus. Silesia mit `ultra` und `research + ultra` fehlt, diese Läufe liegen noch nicht geprüft vor.

- **Eingabe:** Die Dateien jedes Korpus nach Namen sortiert und ohne Trennzeichen zu einer Datei zusammengefügt. Calgary mit 18 Dateien,
  Silesia mit 12. SHA-256 der Eingabe steht in jeder Zeile.
- **Programme:** UDiSCo 1.46.6, 7-Zip 26.01, Zstandard 1.5.7, RAR 7.30 (Linux), Info-ZIP 3.0
- **System:** Debian 13 x86-64, AMD EPYC 9V74, neun sichtbare logische Prozessoren, geteilte Umgebung
- **Prüfung:** Nach dem Entpacken SHA-256 gegen die Eingabe verglichen
- **Zeiten:** je ein Lauf, teils neben anderen Aufträgen, kein Geschwindigkeitsvergleich

Diese Größen sind nicht mit [2026-12-25-linux](../2026-12-25-linux/README.md) vergleichbar, dort wurde jede Datei einzeln gepackt.

Datenquellen: [Calgary](https://www.data-compression.info/files/corpora/largecalgarycorpus.zip) · [Silesia](https://sun.aei.polsl.pl/~sdeor/corpus/silesia.zip)
