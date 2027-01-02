<div align="center">

<img src="assets/logo.svg" width="112" alt="Avionics PCB Reverse logo">

# Avionics PCB Reverse (APR)

**Rebuild a netlist from a real circuit board: photograph it, place the parts, probe continuity, export to KiCad or Altium.**

### [⬇ Download for Windows](https://github.com/DarkZyno201097/APR/releases/latest)

[Tiếng Việt](README.md) · English

</div>

![Measurement tab of APR 1.5.1 with the finished MB60 example board](assets/trang-dau.jpg)

## What it does

You have a board but no schematic. APR takes you from photos to a netlist, keeps the measurement behind every connection, and then helps you find your way around the board while repairing it. It runs entirely on your computer and needs no network. The interface is in Vietnamese, with light and dark themes.

| Tab | What you do there |
| --- | --- |
| **01 Photos** | Load both sides, set the board corners and real size; add up to five side faces |
| **02 Parts** | Outline parts, take pins from the library or make a new part on the photo |
| **03 Library** | Search, import and approve more than 3,900 parts |
| **04 Measure** | Probe continuity and record which pins connect |
| **05 Netlist** | Name nets, check for problems, export |
| **06 TraceView** | See the board next to a schematic PDF and click either side to find the other |
| **07 PCB Doctor** | Read HTML or PDF repair guides part by part |

- **New parts without Altium or KiCad skills.** Outline the body and click a few pins: pins, symbol and footprint are made and saved for the next board.
- **Rows follow your outline.** If pin 1 is in the wrong place, press `K` and click the real pin 1.
- **Measurements with evidence.** Colours show what is done, missing or doubtful, and the history stays.
- **Exports** a KiCad netlist, `netlist.json`, the board's libraries and BoardView (GenCAD). Libraries import from Altium or KiCad.
- **Illustrated help in the app.** Press `F1` on any tab.

![New-part guide: the pin to click is red](assets/tao-linh-kien.png)

<table>
<tr>
<td width="50%"><img src="assets/02-linh-kien.jpg" alt="Parts tab"><br><b>02 Parts</b></td>
<td width="50%"><img src="assets/04-do-kiem.jpg" alt="Measure tab"><br><b>04 Measure</b></td>
</tr>
<tr>
<td><img src="assets/05-netlist.jpg" alt="Netlist tab"><br><b>05 Netlist</b></td>
<td><img src="assets/06-traceview.jpg" alt="TraceView with a sample schematic"><br><b>06 TraceView</b> (sample schematic)</td>
</tr>
</table>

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
