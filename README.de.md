> **Artikel:** [Can AI model weights be compressed without losing information?](https://buildforpeople.dev/articles/compress-ai-model-weights-without-losing-information)  
> Gastbeitrag auf BuildForPeople (englisch, 24.12.2026) von Mathias P.R. Hinkel, Entwickler von UDiSCo: was verlustfreie Kompression von
> Modellgewichten wirklich spart und wie man eine Kopie Byte für Byte prüft. Die Messwerte sind eigene Messungen von ThreadCore.

![UDiSCo 1.47.3](assets/udisco-de.jpg)

# UDiSCo

[English](README.md) · [threadcore.de/udisco](https://threadcore.de/udisco/) · Version 1.47.3

**UDiSCo komprimiert Dateien verlustfrei, indem es nach Strukturen darin sucht.** Es untersucht die Daten, wählt umkehrbare Transformationen und
einen Codec und legt beides samt Rückweg in einem `.uds7`-Archiv ab. Jede Datei kommt bitgenau zurück und wird gegen ihre SHA-256 geprüft.

## Download

| System | Datei |
|---|---|
| Windows (64 Bit) | **[Setup als ZIP](https://github.com/mathiasprhinkel-svg/udisco/releases/download/v1.47.3/udisco-uds7-1.47.3-setup.zip)** · [direkt als .exe](https://github.com/mathiasprhinkel-svg/udisco/releases/download/v1.47.3/udisco-uds7-1.47.3-setup.exe) |
| Linux (x86-64) | **[Setup als ZIP](https://github.com/mathiasprhinkel-svg/udisco/releases/download/v1.47.3/udisco-uds7-1.47.3-setup-linux.zip)** · [direkt als .sh](https://github.com/mathiasprhinkel-svg/udisco/releases/download/v1.47.3/udisco-uds7-1.47.3-setup.sh) |

Linux braucht glibc ab 2.34. Die C++-Laufzeit ist eingebaut.

Probleme beim Download? Nimm die ZIP: Manche Browser und Virenscanner halten einzelne `.exe`- oder `.sh`-Dateien an. Jede ZIP enthält genau dasselbe Setup; entpacken und starten.

Prüfsummen: `SHA256SUMS` im [Release](https://github.com/mathiasprhinkel-svg/udisco/releases/tag/v1.47.3). Die Setups sind dieselben wie auf [threadcore.de](https://threadcore.de/udisco/).
Das Windows-Setup ist mit dem eigenen Zertifikat von ThreadCore signiert, das Windows nicht kennt. Windows kann deshalb warnen; vergleiche vorher die Prüfsumme.

## Was es kann

- Fensterprogramm und Kommandozeile für Windows und Linux, deutsch und englisch
- `.uds7`-Archive packen, auflisten, prüfen und entpacken
- Stufen `min` (am schnellsten), `mod` (ausgewogen), `max` (klein, langsam) und `ultra` (alle Kandidaten)
- Liest und wandelt zip, tar, tar.gz, tar.bz2, tar.xz, tar.zst, gz, bz2, xz, zst, lzma und 7z
- Eigene Packziele für Gewichte von KI-Modellen (`model`, `gchunk`)
- Legt viele fertige Dateien unverändert in einer Datei ab, direkt nutzbar ohne Entpacken (`buendeln`), und führt stückweise gepackte Archive zusammen (`zusammenfuehren`)

```text
udisco-uds7 pack   <Ordner> archiv.uds7 --stufe mod
udisco-uds7 verify archiv.uds7
udisco-uds7 extract archiv.uds7 <Zielordner>
```

## Messungen

### Gegen 7-Zip, Zstandard, RAR und ZIP

Alle Dateien eines Korpus zu einer Datei zusammengefügt und als Ganzes gepackt. Das kleinste Archiv steht oben.

**Calgary · 3.251.493 B.** Bei Calgary liegt UDiSCo auf Platz 1 von fünf Programmen: 14,2 % kleiner als 7-Zip PPMd, 24,4 % kleiner als Zstandard, 27,3 % kleiner als RAR, 36,4 % kleiner als ZIP.

| Verfahren | Archiv (B) | Packen | Entpacken |
|---|---:|---:|---:|
| **UDS7 research + ultra** | 674.190 | 158,17 s | 46,10 s |
| **UDS7 ultra** | 679.542 | 164,84 s | 42,70 s |
| **UDS7 max** | 740.237 | 63,14 s | 18,74 s |
| 7-Zip PPMd | 785.677 | 0,60 s | 0,55 s |
| 7-Zip PPMd, Ordnung 16 | 787.303 | 1,95 s | 2,04 s |
| **UDS7 mod** | 787.338 | 1,35 s | 0,96 s |
| 7-Zip LZMA2 optimiert | 850.281 | 2,29 s | 0,18 s |
| 7-Zip LZMA2 max | 852.805 | 0,48 s | 0,05 s |
| **UDS7 research** | 853.567 | 5,55 s | 0,23 s |
| Zstandard ultra 22 | 892.370 | 5,88 s | 0,03 s |
| RAR 7.30 max | 927.949 | 0,43 s | 0,04 s |
| ZIP max | 1.059.441 | 0,31 s | 0,03 s |

**Silesia · 211.938.580 B.** Bei Silesia liegt UDiSCo vorläufig auf Platz 2 hinter 7-Zip, das Archiv ist 0,7 % größer. Die Messungen mit ultra und research + ultra stehen dort noch aus, frühere Versuche wurden abgebrochen.

| Verfahren | Archiv (B) | Packen | Entpacken |
|---|---:|---:|---:|
| 7-Zip PPMd, Ordnung 16 | 48.040.540 | 51,40 s | 52,09 s |
| 7-Zip PPMd | 48.055.953 | 58,69 s | 57,88 s |
| 7-Zip LZMA2 optimiert | 48.318.900 | 106,79 s | 4,83 s |
| **UDS7 max** | 48.380.806 | 1.001,31 s | 3,44 s |
| **UDS7 mod** | 48.638.266 | 37,55 s | 5,70 s |
| 7-Zip LZMA2 max | 48.687.915 | 112,38 s | 4,42 s |
| **UDS7 research** | 49.212.295 | 242,99 s | 3,41 s |
| Zstandard ultra 22 | 52.292.631 | 246,28 s | 0,50 s |
| RAR 7.30 max | 53.123.773 | 30,57 s | 1,10 s |
| ZIP max | 67.651.401 | 26,84 s | 1,59 s |

UDS7-Größen mit UDiSCo 1.47.1 vom 27.12.2026. Alle Zeiten und die Größen der anderen Programme stammen aus der gemeinsamen Reihe vom 26.12.2026 mit UDiSCo 1.46.6, 7-Zip 26.01, Zstandard 1.5.7, RAR 7.30 und Info-ZIP 3.0 unter Debian 13. Jede Rückgabe per SHA-256 geprüft. Zeiten sind Einzelläufe neben anderer Last und keine Tempo-Rangliste. Die Größen sind nicht mit der nächsten Tabelle vergleichbar, dort zählen einzeln gepackte Dateien.

Einzelwerte: [messungen/2026-12-27-windows-1.47.1](messungen/2026-12-27-windows-1.47.1/README.md) (1.47.1) · [messungen/2026-12-27-windows](messungen/2026-12-27-windows/README.md) (1.47.0) · [messungen/2026-12-26-linux](messungen/2026-12-26-linux/README.md)

### Einzeln gepackte Dateien gegen 7-Zip 26.01

In 12 von 13 Tests war das UDS7-Archiv kleiner als das kleinste von drei 7z-Archiven. Alle Dateien kamen beim Entpacken mit gleicher SHA-256 zurück.

| Daten | UDS7 gegen 7z | UDS7 (B) | Bestes 7z (B) | Profil |
|---|---:|---:|---:|---|
| Calgary (14 Dateien) | −9,8 % | 684.335 | 758.849 (PPMd, o16) | research + ultra |
| Canterbury (11 Dateien) | −24,4 % | 374.116 | 494.641 (LZMA2) | research + ultra |
| Silesia (12 Dateien) | −10,0 % | 42.932.393 | 47.684.484 (PPMd) | mod |
| Bibel | −11,2 % | 641.161 | 721.954 (PPMd, o16) | research + ultra |
| CIA World Factbook | −9,7 % | 339.372 | 375.886 (PPMd, o16) | research + ultra |
| E. coli | −5,6 % | 1.119.162 | 1.185.035 (LZMA2) | ultra |
| enwik8 (Wikipedia, 100 MB) | −4,4 % | 21.882.977 | 22.894.516 (PPMd, o16) | mod |
| Pi, 1 Mio. Stellen | −4,3 % | 416.214 | 435.075 (PPMd, o16) | research + ultra |
| ThreadCore 1.2.1 (8 Dateien), UDiSCo 1.46.6 | −28,3 % | 97.336 | 135.666 (LZMA2) | ultra |
| Zufall | −2,4 % | 75.146 | 77.010 (LZMA2) | ultra |
| Alphabet | −17,9 % | 160 | 195 (PPMd, o16) | mod |
| Wiederholungen | −10,1 % | 134 | 149 (PPMd, o16) | mod |
| Einzelzeichen | +14,0 % | 122 | 107 (LZMA2) | mod |

Der Preis ist Zeit: Für ThreadCore 1.2.1 (333.255 Byte) brauchte ultra 43,6 s zum Packen und 2,8 s zum Entpacken, 7-Zip mit LZMA2 je unter 0,1 s. Das Archiv ist dafür 28,3 % kleiner als bei 7-Zip und 58,1 % kleiner als das mitgelieferte ZIP. Bei der Datei mit einem einzelnen Zeichen ist 7-Zip kleiner, weil ein UDS7-Archiv rund 120 Byte Grundgröße hat. Bis 1.46.6 waren es rund 300 Byte, deshalb gewinnen jetzt auch die beiden gleichförmigen Dateien.

UDS7-Werte mit UDiSCo 1.47.1 unter Windows vom 27.12.2026. Einzelne Textdateien (bib, asyoulik.txt, progl, paper1 und andere), gepackt mit max oder ultra, öffnet erst UDiSCo ab Version 1.47.1. Der Schalter `--alter-kopf` packt für ältere Versionen. 7-Zip-Werte, die ThreadCore-Zeile und die Zeiten gemessen am 25.12.2026 unter Debian 13 (AMD EPYC, 9 logische CPUs), automatisiert mit ChatGPT im Auftrag von ThreadCore, keine unabhängige Zertifizierung. 7-Zip mit -mx=9 -ms=on -mf=off, jeweils LZMA2, PPMd und PPMd mit Ordnung 16 und 256 MB. Calgary, Canterbury und Silesia sind Summen einzeln gepackter Dateien. Für UDS7 steht das kleinste geprüfte Profil, Silesia und enwik8 nur mit mod.

Einzelwerte, Prüfsummen und Befehle: [messungen/2026-12-27-windows-1.47.1](messungen/2026-12-27-windows-1.47.1/README.md) (1.47.1) · [messungen/2026-12-27-windows](messungen/2026-12-27-windows/README.md) (1.47.0) · [messungen/2026-12-25-linux](messungen/2026-12-25-linux/README.md)

## Demo

[![Film zur UDS7-Demo](assets/udisco-demo-poster.jpg)](https://github.com/mathiasprhinkel-svg/udisco/releases/download/demo/udisco-demo-720p.mp4)

- **Film**, 2:38 Minuten: [HD, 99,9 MB](https://github.com/mathiasprhinkel-svg/udisco/releases/download/demo/udisco-demo-720p.mp4) · [Full HD, 318,3 MB](https://github.com/mathiasprhinkel-svg/udisco/releases/download/demo/udisco-demo-1080p.mp4)
- **UDS7 156K Demo**: derselbe Film als eine HTML-Datei mit 150.637 Bytes. Sie enthält kein Video, der Browser berechnet Bild, Musik und Stimme beim
  Abspielen selbst. [Im Browser starten](https://threadcore.de/udisco/udisco-uds7-156k-demo-2d.html) oder [die Datei](demo/udisco-uds7-156k-demo-2d.html) herunterladen und öffnen. Am besten am Computer mit aktueller Grafikkarte.

Der Film veranschaulicht das Prinzip und ist keine Messung von UDiSCo.

## Update-Suche

Bei der Suche nach Updates sendet das Fensterprogramm eine zufällige Kennung der Installation, die Programmversion und die Plattform an threadcore.de. Beim Start
geschieht das, solange die automatische Suche eingeschaltet ist. Einzelheiten: Ziffer 6 der [Lizenz](LICENSE).

## Forschung

[H2I – How to Influence Inference](https://github.com/mathiasprhinkel-svg/h2i) ist ein Forschungsprogramm von KAI ZENITH zur Steuerung einer laufenden Inferenz
bei unveränderten Gewichten. Eine seiner Fragen nutzt UDiSCo: ob die Komprimierbarkeit interner Aktivierungen als Signal
für den Zustand einer Inferenz taugt. Es ist ein Programm aus Fragen und Versuchsaufbauten und enthält noch keine
Messergebnisse.

## Lizenz

> License: Proprietary – Free to Use  
> Copyright © 2026 Mathias Hinkel – ThreadCore  
> Free for personal and commercial use. Source code is not publicly available. Subject to the UDS7 License.  

Der vollständige Text steht in [LICENSE](LICENSE), verbindlich ist die deutsche Fassung. Bestandteile Dritter: [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).
Dieses Repository enthält Beschreibung und Releases, keinen Quelltext. Fehler bitte unter [Issues](https://github.com/mathiasprhinkel-svg/udisco/issues) melden.
