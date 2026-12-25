> **Article:** [Can AI model weights be compressed without losing information?](https://buildforpeople.dev/articles/compress-ai-model-weights-without-losing-information)  
> Guest post on BuildForPeople (24 December 2026) by Mathias P.R. Hinkel, developer of UDiSCo: what lossless compression of model weights
> really saves, and how to check a copy byte by byte. The benchmark figures are ThreadCore's own measurements.

![UDiSCo 1.46.6](assets/udisco-en.jpg)

# UDiSCo

[Deutsch](README.de.md) · [threadcore.de/udisco](https://threadcore.de/udisco/) · Version 1.46.6

**UDiSCo compresses files losslessly by looking for structure in them.** It analyses the data, picks reversible transformations and a codec,
and stores both together with the way back in a `.uds7` archive. Every file is restored bit for bit and checked against its SHA-256.

## Download

| System | File |
|---|---|
| Windows (64 bit) | **[Setup as ZIP](https://github.com/mathiasprhinkel-svg/udisco/releases/download/v1.46.6/udisco-uds7-1.46.6-setup.zip)** · [directly as .exe](https://github.com/mathiasprhinkel-svg/udisco/releases/download/v1.46.6/udisco-uds7-1.46.6-setup.exe) |
| Linux (x86-64) | **[Setup as ZIP](https://github.com/mathiasprhinkel-svg/udisco/releases/download/v1.46.6/udisco-uds7-1.46.6-setup-linux.zip)** · [directly as .sh](https://github.com/mathiasprhinkel-svg/udisco/releases/download/v1.46.6/udisco-uds7-1.46.6-setup.sh) |

Trouble with the download? Take the ZIP: some browsers and virus scanners stop single `.exe` or `.sh` files. Each ZIP holds exactly the same setup; unpack it and start it.

Checksums: `SHA256SUMS` in the [release](https://github.com/mathiasprhinkel-svg/udisco/releases/tag/v1.46.6). The setups are identical to those on [threadcore.de](https://threadcore.de/udisco/).
The Windows setup is signed with ThreadCore's own certificate, which Windows does not know. Windows may therefore show a warning; compare the checksum first.

## What it does

- Window program and command line for Windows and Linux, in English and German
- Packs, lists, verifies and extracts `.uds7` archives
- Levels `min` (fastest), `mod` (balanced), `max` (small, slow) and `ultra` (all candidates)
- Reads and converts zip, tar, tar.gz, tar.bz2, tar.xz, tar.zst, gz, bz2, xz, zst, lzma and 7z
- Own packing targets for AI model weights (`model`, `gchunk`)

```text
udisco-uds7 pack   <folder> archive.uds7 --stufe mod
udisco-uds7 verify archive.uds7
udisco-uds7 extract archive.uds7 <target>
```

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
