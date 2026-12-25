# UDiSCo 1.46.6 und 7-Zip 26.01 unter Linux · 25.12.2026

[English summary](../../README.md#measurements) · [Deutsche Zusammenfassung](../../README.de.md#messungen)

- `einzelmessungen.csv`: jede Messung mit Archivgröße, Zeiten, Rückwegprüfung und Prüfsumme des Archivs (Semikolon, Dezimalpunkt)
- `eingaben.csv`: Größe und SHA-256 der Eingabedateien. Die acht Dateien von ThreadCore 1.2.1 sind nicht öffentlich und fehlen dort.
- `werkzeuge.csv`: Größe und SHA-256 der verwendeten Programme und Downloads

```text
udisco-uds7 pack <datei> <archiv.uds7> --ohne-metadaten --stufe mod|ultra
udisco-uds7 pack <datei> <archiv.uds7> --ohne-metadaten --stufe ultra --target research      (Profil "research + ultra")
7zz a <archiv.7z> -mx=9 -ms=on -mtm=off -m0=LZMA2 -mf=off <datei>                           (ebenso -m0=PPMd)
7zz a <archiv.7z> -mx=9 -ms=on -mtm=off -m0=PPMd:o=16:mem=256m -mf=off <datei>
```

Nach jedem Packen wurde entpackt und jede Datei über SHA-256 verglichen. `cal14` ist Calgary ohne `paper3` bis `paper6`.
Die Zeiten sind Prozesslaufzeiten unter wechselnder Last und kein Geschwindigkeitsvergleich. Die Zeiten für ThreadCore 1.2.1 im README
sind Mediane aus drei getrennten Kontrollläufen, die sich teilweise mit einem anderen Test überschnitten; sie stehen nicht in `einzelmessungen.csv`.
Der erste Versuch mit enwik8 und automatischer Fadenzahl brach ab; gezählt ist der vollständige Lauf mit einem Faden.

Datenquellen: [Canterbury und Calgary](https://github.com/pfalcon/canterbury-corpus/tree/c380ef9dc1dc62691757fdfeebdc2f85710e1e46) ·
[Silesia](https://sun.aei.polsl.pl/~sdeor/corpus/silesia.zip) · [enwik8](https://mattmahoney.net/dc/enwik8.zip) · [7-Zip](https://www.7-zip.org/a/7z2601-linux-x64.tar.xz)
