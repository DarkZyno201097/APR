<div align="center">

<img src="assets/logo.svg" width="112" alt="Avionics PCB Reverse logo">

# Avionics PCB Reverse (APR)

**Rebuild a netlist from a real circuit board: photograph it, place the parts, probe continuity, export to KiCad or Altium.**

### [⬇ Download for Windows](https://github.com/DarkZyno201097/APR/releases/latest)

[Tiếng Việt](README.md) · English

</div>

![Measurement tab with the finished MB60 example board](assets/do-kiem-toi.jpg)

## What it does

You have a board but no schematic. APR takes you from photos to a netlist and keeps the measurement behind every connection. It runs entirely on your computer and needs no network. The interface is in Vietnamese.

- **True-scale photos.** Straighten each photo from the board corners and its measured size, then align TOP and BOTTOM.
- **Parts placed on the photo.** Click two pins and the whole footprint snaps into place.
- **New parts in about a minute.** Outline the body and click a few pins: pins, footprint and symbol are made for you.
- **More than 3,900 parts included**, with pinouts, symbols and footprints. Import more from Altium or KiCad.
- **Pin-by-pin measurements.** See what is done, what is missing and what looks wrong.
- **Nets inferred and checked.** Export a KiCad netlist, `netlist.json` and BoardView (GenCAD).
- **Board next to schematic PDF.** Click a pin on either side to find it on the other.
- **Side faces.** Add up to five faces besides TOP and BOTTOM.
- **Repair guides next to the board.** Read HTML or PDF guides part by part in the PCB Doctor tab.
- **Illustrated help in the app.** Press `F1` on any tab.

## Install

Requires 64-bit Windows 10 or 11 and about 2 GB of free space. Importing Altium libraries also needs [KiCad](https://www.kicad.org/download/).

1. Download the setup file from [Releases](https://github.com/DarkZyno201097/APR/releases/latest) and run it. Do not use **Run as administrator**.
2. Copy the install code shown by the setup and send it to your seller.
3. Open the setup again, choose the `.pcbrkey` file you receive and finish.

The setup is not code-signed yet, so Windows may show a warning. Compare its SHA-256 with `SHA256SUMS.txt` in the same release before you continue.

## Licence

APR is commercial software, © 2026 Chanh Dinh. The download is free, but installing and using it needs a key, and each key works on one computer. Contact your seller for a key. Never post an install code or key file here, because everything on this page is public.

Copying, sharing, cracking or reverse engineering is forbidden without the author's written consent. The full terms, in Vietnamese, are in [LICENSE.txt](LICENSE.txt). Bundled open-source components keep their own licences: [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt).

This repository holds releases and documentation only. The source code is not public.

## Author

**Chanh Dinh** · [@DarkZyno201097](https://github.com/DarkZyno201097)
