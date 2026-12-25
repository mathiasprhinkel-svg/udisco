> **Artikel:** [Can AI model weights be compressed without losing information?](https://buildforpeople.dev/articles/compress-ai-model-weights-without-losing-information)  
> Gastbeitrag auf BuildForPeople (englisch, 24.12.2026) von Mathias P.R. Hinkel, Entwickler von UDiSCo: was verlustfreie Kompression von
> Modellgewichten wirklich spart und wie man eine Kopie Byte für Byte prüft. Die Messwerte sind eigene Messungen von ThreadCore.

![UDiSCo 1.46.6](assets/udisco-de.jpg)

# UDiSCo

[English](README.md) · [threadcore.de/udisco](https://threadcore.de/udisco/) · Version 1.46.6

**UDiSCo komprimiert Dateien verlustfrei, indem es nach Strukturen darin sucht.** Es untersucht die Daten, wählt umkehrbare Transformationen und
einen Codec und legt beides samt Rückweg in einem `.uds7`-Archiv ab. Jede Datei kommt bitgenau zurück und wird gegen ihre SHA-256 geprüft.

## Download

| System | Datei |
|---|---|
| Windows (64 Bit) | **[Setup als ZIP](https://github.com/mathiasprhinkel-svg/udisco/releases/download/v1.46.6/udisco-uds7-1.46.6-setup.zip)** · [direkt als .exe](https://github.com/mathiasprhinkel-svg/udisco/releases/download/v1.46.6/udisco-uds7-1.46.6-setup.exe) |
| Linux (x86-64) | **[Setup als ZIP](https://github.com/mathiasprhinkel-svg/udisco/releases/download/v1.46.6/udisco-uds7-1.46.6-setup-linux.zip)** · [direkt als .sh](https://github.com/mathiasprhinkel-svg/udisco/releases/download/v1.46.6/udisco-uds7-1.46.6-setup.sh) |

Probleme beim Download? Nimm die ZIP: Manche Browser und Virenscanner halten einzelne `.exe`- oder `.sh`-Dateien an. Jede ZIP enthält genau dasselbe Setup; entpacken und starten.

Prüfsummen: `SHA256SUMS` im [Release](https://github.com/mathiasprhinkel-svg/udisco/releases/tag/v1.46.6). Die Setups sind dieselben wie auf [threadcore.de](https://threadcore.de/udisco/).
Das Windows-Setup ist mit dem eigenen Zertifikat von ThreadCore signiert, das Windows nicht kennt. Windows kann deshalb warnen; vergleiche vorher die Prüfsumme.

## Was es kann

- Fensterprogramm und Kommandozeile für Windows und Linux, deutsch und englisch
- `.uds7`-Archive packen, auflisten, prüfen und entpacken
- Stufen `min` (am schnellsten), `mod` (ausgewogen), `max` (klein, langsam) und `ultra` (alle Kandidaten)
- Liest und wandelt zip, tar, tar.gz, tar.bz2, tar.xz, tar.zst, gz, bz2, xz, zst, lzma und 7z
- Eigene Packziele für Gewichte von KI-Modellen (`model`, `gchunk`)

```text
udisco-uds7 pack   <Ordner> archiv.uds7 --stufe mod
udisco-uds7 verify archiv.uds7
udisco-uds7 extract archiv.uds7 <Zielordner>
```

## Messungen

**Nachmessung unter Linux: UDiSCo 1.46.6 gegen 7-Zip 26.01**

In 10 von 13 Tests war das UDS7-Archiv kleiner als das kleinste von drei 7z-Archiven. Alle Dateien kamen beim Entpacken mit gleicher SHA-256 zurück.

| Daten | UDS7 gegen 7z | UDS7 (B) | Bestes 7z (B) | Profil |
|---|---:|---:|---:|---|
| Calgary (14 Dateien) | −9,5 % | 687.042 | 758.849 (PPMd, o16) | research + ultra |
| Canterbury (11 Dateien) | −23,9 % | 376.200 | 494.641 (LZMA2) | research + ultra |
| Silesia (12 Dateien) | −10,0 % | 42.934.498 | 47.684.484 (PPMd) | mod |
| Bibel | −11,2 % | 641.346 | 721.954 (PPMd, o16) | research + ultra |
| CIA World Factbook | −9,7 % | 339.558 | 375.886 (PPMd, o16) | research + ultra |
| E. coli | −5,5 % | 1.119.350 | 1.185.035 (LZMA2) | ultra |
| enwik8 (Wikipedia, 100 MB) | −4,4 % | 21.883.139 | 22.894.516 (PPMd, o16) | mod |
| Pi, 1 Mio. Stellen | −4,3 % | 416.402 | 435.075 (PPMd, o16) | research + ultra |
| ThreadCore 1.2.1 (8 Dateien) | −28,3 % | 97.336 | 135.666 (LZMA2) | ultra |
| Zufall | −2,2 % | 75.334 | 77.010 (LZMA2) | ultra |
| Alphabet | +77,4 % | 346 | 195 (PPMd, o16) | mod |
| Wiederholungen | +115,4 % | 321 | 149 (PPMd, o16) | mod |
| Einzelzeichen | +186,9 % | 307 | 107 (LZMA2) | mod |

Der Preis ist Zeit: Für ThreadCore 1.2.1 (333.255 Byte) brauchte ultra 43,6 s zum Packen und 2,8 s zum Entpacken, 7-Zip mit LZMA2 je unter 0,1 s. Das Archiv ist dafür 28,3 % kleiner als bei 7-Zip und 58,1 % kleiner als das mitgelieferte ZIP. Bei sehr kleinen oder rein künstlichen Dateien ist 7-Zip kleiner, weil ein UDS7-Archiv einige Hundert Byte Grundgröße hat.

Gemessen am 25.12.2026 unter Debian 13 (AMD EPYC, 9 logische CPUs), automatisiert mit ChatGPT im Auftrag von ThreadCore, keine unabhängige Zertifizierung. 7-Zip mit -mx=9 -ms=on -mf=off, jeweils LZMA2, PPMd und PPMd mit Ordnung 16 und 256 MB. Calgary, Canterbury und Silesia sind Summen einzeln gepackter Dateien. Für UDS7 steht das kleinste geprüfte Profil, Silesia und enwik8 nur mit mod.

Einzelwerte, Prüfsummen und Befehle: [messungen/2026-12-25-linux](messungen/2026-12-25-linux/README.md)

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
