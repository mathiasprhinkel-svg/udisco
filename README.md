> **Article:** [Can AI model weights be compressed without losing information?](https://buildforpeople.dev/articles/compress-ai-model-weights-without-losing-information)  
> Guest post on BuildForPeople (24 December 2026) by Mathias P.R. Hinkel, developer of UDiSCo: what lossless compression of model weights
> really saves, and how to check a copy byte by byte. The benchmark figures are ThreadCore's own measurements.

![UDiSCo 1.47.3](assets/udisco-en.jpg)

# UDiSCo

[Deutsch](README.de.md) · [threadcore.de/udisco](https://threadcore.de/udisco/) · Version 1.47.3

**UDiSCo compresses files losslessly by looking for structure in them.** It analyses the data, picks reversible transformations and a codec,
and stores both together with the way back in a `.uds7` archive. Every file is restored bit for bit and checked against its SHA-256.

## Download

| System | File |
|---|---|
| Windows (64 bit) | **[Setup as ZIP](https://github.com/mathiasprhinkel-svg/udisco/releases/download/v1.47.3/udisco-uds7-1.47.3-setup.zip)** · [directly as .exe](https://github.com/mathiasprhinkel-svg/udisco/releases/download/v1.47.3/udisco-uds7-1.47.3-setup.exe) |
| Linux (x86-64) | **[Setup as ZIP](https://github.com/mathiasprhinkel-svg/udisco/releases/download/v1.47.3/udisco-uds7-1.47.3-setup-linux.zip)** · [directly as .sh](https://github.com/mathiasprhinkel-svg/udisco/releases/download/v1.47.3/udisco-uds7-1.47.3-setup.sh) |

Linux needs glibc 2.34 or newer. The C++ runtime is built in.

Trouble with the download? Take the ZIP: some browsers and virus scanners stop single `.exe` or `.sh` files. Each ZIP holds exactly the same setup; unpack it and start it.

Checksums: `SHA256SUMS` in the [release](https://github.com/mathiasprhinkel-svg/udisco/releases/tag/v1.47.3). The setups are identical to those on [threadcore.de](https://threadcore.de/udisco/).
The Windows setup is signed with ThreadCore's own certificate, which Windows does not know. Windows may therefore show a warning; compare the checksum first.

## What it does

- Window program and command line for Windows and Linux, in English and German
- Packs, lists, verifies and extracts `.uds7` archives
- Levels `min` (fastest), `mod` (balanced), `max` (small, slow) and `ultra` (all candidates)
- Reads and converts zip, tar, tar.gz, tar.bz2, tar.xz, tar.zst, gz, bz2, xz, zst, lzma and 7z
- Own packing targets for AI model weights (`model`, `gchunk`)
- Stores many finished files in one file, unchanged and usable without extracting (`buendeln`), and merges archives packed in pieces (`zusammenfuehren`)

```text
udisco-uds7 pack   <folder> archive.uds7 --stufe mod
udisco-uds7 verify archive.uds7
udisco-uds7 extract archive.uds7 <target>
```

## Measurements

### Against 7-Zip, Zstandard, RAR and ZIP

All files of a corpus joined into one file and packed as a whole. Smallest archive first.

**Calgary · 3,251,493 B.** On Calgary, UDiSCo ranks 1st of five programs: 14.2% smaller than 7-Zip PPMd, 24.4% smaller than Zstandard, 27.3% smaller than RAR, 36.4% smaller than ZIP.

| Method | Archive (B) | Pack | Extract |
|---|---:|---:|---:|
| **UDS7 research + ultra** | 674,190 | 158.17 s | 46.10 s |
| **UDS7 ultra** | 679,542 | 164.84 s | 42.70 s |
| **UDS7 max** | 740,237 | 63.14 s | 18.74 s |
| 7-Zip PPMd | 785,677 | 0.60 s | 0.55 s |
| 7-Zip PPMd, order 16 | 787,303 | 1.95 s | 2.04 s |
| **UDS7 mod** | 787,338 | 1.35 s | 0.96 s |
| 7-Zip LZMA2 optimised | 850,281 | 2.29 s | 0.18 s |
| 7-Zip LZMA2 max | 852,805 | 0.48 s | 0.05 s |
| **UDS7 research** | 853,567 | 5.55 s | 0.23 s |
| Zstandard ultra 22 | 892,370 | 5.88 s | 0.03 s |
| RAR 7.30 max | 927,949 | 0.43 s | 0.04 s |
| ZIP max | 1,059,441 | 0.31 s | 0.03 s |

**Silesia · 211,938,580 B.** On Silesia, UDiSCo is provisionally 2nd behind 7-Zip; its archive is 0.7% larger. The runs with ultra and research + ultra are still pending there; earlier attempts were aborted.

| Method | Archive (B) | Pack | Extract |
|---|---:|---:|---:|
| 7-Zip PPMd, order 16 | 48,040,540 | 51.40 s | 52.09 s |
| 7-Zip PPMd | 48,055,953 | 58.69 s | 57.88 s |
| 7-Zip LZMA2 optimised | 48,318,900 | 106.79 s | 4.83 s |
| **UDS7 max** | 48,380,806 | 1,001.31 s | 3.44 s |
| **UDS7 mod** | 48,638,266 | 37.55 s | 5.70 s |
| 7-Zip LZMA2 max | 48,687,915 | 112.38 s | 4.42 s |
| **UDS7 research** | 49,212,295 | 242.99 s | 3.41 s |
| Zstandard ultra 22 | 52,292,631 | 246.28 s | 0.50 s |
| RAR 7.30 max | 53,123,773 | 30.57 s | 1.10 s |
| ZIP max | 67,651,401 | 26.84 s | 1.59 s |

UDS7 sizes with UDiSCo 1.47.1 of 2026-12-27. All times and the sizes of the other programs come from the joint series of 2026-12-26 with UDiSCo 1.46.6, 7-Zip 26.01, Zstandard 1.5.7, RAR 7.30 and Info-ZIP 3.0 on Debian 13. Every round trip checked by SHA-256. Times are single runs beside other load, not a speed ranking. Sizes are not comparable with the next table, which counts individually packed files.

Individual values: [messungen/2026-12-27-windows-1.47.1](messungen/2026-12-27-windows-1.47.1/README.md) (1.47.1) · [messungen/2026-12-27-windows](messungen/2026-12-27-windows/README.md) (1.47.0) · [messungen/2026-12-26-linux](messungen/2026-12-26-linux/README.md)

### Individually packed files vs. 7-Zip 26.01

In 12 of 13 tests the UDS7 archive was smaller than the smallest of three 7z archives. All files came back with the same SHA-256 when extracted.

| Data | UDS7 vs. 7z | UDS7 (B) | Best 7z (B) | Profile |
|---|---:|---:|---:|---|
| Calgary (14 files) | −9.8% | 684,335 | 758,849 (PPMd, o16) | research + ultra |
| Canterbury (11 files) | −24.4% | 374,116 | 494,641 (LZMA2) | research + ultra |
| Silesia (12 files) | −10.0% | 42,932,393 | 47,684,484 (PPMd) | mod |
| Bible | −11.2% | 641,161 | 721,954 (PPMd, o16) | research + ultra |
| CIA World Factbook | −9.7% | 339,372 | 375,886 (PPMd, o16) | research + ultra |
| E. coli | −5.6% | 1,119,162 | 1,185,035 (LZMA2) | ultra |
| enwik8 (Wikipedia, 100 MB) | −4.4% | 21,882,977 | 22,894,516 (PPMd, o16) | mod |
| Pi, 1 million digits | −4.3% | 416,214 | 435,075 (PPMd, o16) | research + ultra |
| ThreadCore 1.2.1 (8 files), UDiSCo 1.46.6 | −28.3% | 97,336 | 135,666 (LZMA2) | ultra |
| Random | −2.4% | 75,146 | 77,010 (LZMA2) | ultra |
| Alphabet | −17.9% | 160 | 195 (PPMd, o16) | mod |
| Repetitions | −10.1% | 134 | 149 (PPMd, o16) | mod |
| Single character | +14.0% | 122 | 107 (LZMA2) | mod |

The price is time: for ThreadCore 1.2.1 (333,255 bytes) ultra took 43.6 s to pack and 2.8 s to extract, 7-Zip with LZMA2 less than 0.1 s each. In return the archive is 28.3% smaller than with 7-Zip and 58.1% smaller than the supplied ZIP. For the file with a single character 7-Zip is smaller, because a UDS7 archive has a base size of about 120 bytes. Up to 1.46.6 it was about 300 bytes, which is why the two repetitive files now also win.

UDS7 values with UDiSCo 1.47.1 on Windows, 2026-12-27. Some single text files (bib, asyoulik.txt, progl, paper1 and others) packed with max or ultra need UDiSCo 1.47.1 or newer to open. The switch `--alter-kopf` packs for older versions. 7-Zip values, the ThreadCore row and the times measured on 2026-12-25 on Debian 13 (AMD EPYC, 9 logical CPUs), automated with ChatGPT on behalf of ThreadCore, not an independent certification. 7-Zip with -mx=9 -ms=on -mf=off, using LZMA2, PPMd and PPMd with order 16 and 256 MB. Calgary, Canterbury and Silesia are sums of individually packed files. UDS7 shows the smallest profile tested; Silesia and enwik8 were tested with mod only.

Individual values, checksums and commands: [messungen/2026-12-27-windows-1.47.1](messungen/2026-12-27-windows-1.47.1/README.md) (1.47.1) · [messungen/2026-12-27-windows](messungen/2026-12-27-windows/README.md) (1.47.0) · [messungen/2026-12-25-linux](messungen/2026-12-25-linux/README.md)

## Demo

[![UDS7 demo film](assets/udisco-demo-poster.jpg)](https://github.com/mathiasprhinkel-svg/udisco/releases/download/demo/udisco-demo-720p.mp4)

- **Film**, 2:38 minutes: [HD, 99.9 MB](https://github.com/mathiasprhinkel-svg/udisco/releases/download/demo/udisco-demo-720p.mp4) · [Full HD, 318.3 MB](https://github.com/mathiasprhinkel-svg/udisco/releases/download/demo/udisco-demo-1080p.mp4)
- **UDS7 156K Demo**: the same film as one HTML file of 150,637 bytes. It contains no video; the browser computes picture, music and voice itself
  while playing. [Start in the browser](https://threadcore.de/udisco/udisco-uds7-156k-demo-2d.html) or download [the file](demo/udisco-uds7-156k-demo-2d.html) and open it. A computer with a current graphics card is best.

The film illustrates the principle and is not a measurement of UDiSCo.

## Update check

When looking for updates, the window program sends a random installation ID, the program version and the platform to threadcore.de. It does so at start
unless the automatic check is switched off. Details: section 6 of the [license](LICENSE).

## Research

[H2I – How to Influence Inference](https://github.com/mathiasprhinkel-svg/h2i) is a research programme of KAI ZENITH on steering a running inference without
changing the trained weights. One of its questions uses UDiSCo: whether the compressibility of internal activations can
serve as a signal for the state of an inference. It is a programme of questions and experiment designs; it holds no
measurements yet.

## License

> License: Proprietary – Free to Use  
> Copyright © 2026 Mathias Hinkel – ThreadCore  
> Free for personal and commercial use. Source code is not publicly available. Subject to the UDS7 License.  

The full text is in [LICENSE](LICENSE); the German version prevails. Components of third parties: [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).
This repository holds the description and the releases, no source code. Bug reports are welcome under [Issues](https://github.com/mathiasprhinkel-svg/udisco/issues).
