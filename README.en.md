<!-- Ten plik tworzy SQ2KRR/standard/zbuduj.py. Zmieniaj dane w SQ2KRR/standard/projekty/EU1KY-Analyzer-2026.json. -->
<p align="center"><img src="grafiki/naglowek.webp" width="100%" alt="EU1KY Analyzer 2026"></p>

# EU1KY Analyzer 2026 2.2.1

[Polski](README.md) · **English** · [Русский](README.ru.md)

**Extended firmware for the EU1KY antenna analyzer.**

A new interface and extra measurements for analyzers based on the STM32F746G-DISCO board. Menus in Polish, English, German and Russian.

| Version | Status | Requires | Licence |
|:---:|:---:|:---:|:---:|
| 2.2.1 | stable | STM32F746G-DISCO | [GPL v3](LICENSE) |

### [⬇ Download version 2.2.1](https://github.com/SQ2KRR/EU1KY-Analyzer-2026/raw/main/firmware/EU1KY-PL_2026_V2.2.1.bin)

<table>
<tr>
<td width="33%" align="center"><img src="images/screenshots/01-main-menu-v21.png" alt="Main menu"><br><sub>Main menu</sub></td>
<td width="33%" align="center"><img src="images/screenshots/03-swr-graph-v21.png" alt="SWR graph"><br><sub>SWR graph</sub></td>
<td width="33%" align="center"><img src="images/screenshots/04-rf-components-v21.png" alt="Inductance measurement"><br><sub>Inductance measurement</sub></td>
</tr>
</table>

## Features

- Impedance, SWR, Smith chart and antenna tuning
- Scalar S21 measurement with filter analysis
- TDR: cable length and impedance discontinuities
- RF scanner, and L, C, R and crystal measurements
- Signal generator, WSPR and FT8

## Installation

1. Download the BIN file.
2. Connect the STM32F746G-DISCO board over USB and copy the file to its drive.
3. After start-up, check the calibration status before taking precise measurements.

## First steps

1. Run the OSL calibration at the end of the test cable: OPEN, SHORT and LOAD.
2. Connect the antenna, choose a band and run the SWR graph.
3. To measure a cable, choose **Analysis → TDR**. For a cable of known length, set and save its Vf.
4. For S21, first run the THRU calibration, then calibrate with a 30 dB attenuator.

## Before you use it

- **Transmitter power must never reach the analyzer input.** Disconnect the transmitter from the antenna before measuring.
- S21 needs the Si5351 CLK2 output wired to an extra connector. Many analyzers do not have one.
- This is an amateur instrument. S21 phase is not measured.

## Documentation

- [Analysis: S21, scanner, TDR (Polish)](docs/EU1KY-PL_2026_V2.2_ANALIZA_Rozdzialy_6-7.pdf)
- [Measurements (Polish)](docs/EU1KY-PL_2026_V2.1_Manual_Part_1_Measurement.pdf)
- [Measurements (Russian)](docs/EU1KY-RU_2026_V2.1_Manual_Part_1_Measurement.pdf)
- [Previous versions](https://github.com/SQ2KRR/EU1KY-Analyzer-2026/releases)
- [Detailed description (Polish)](docs/OPIS_SZCZEGOLOWY.md)
- [Report a problem](https://github.com/SQ2KRR/EU1KY-Analyzer-2026/issues)

## Licence

Project code and documentation: [GPL v3](LICENSE). Third-party libraries and materials keep their own licences.

This project builds on firmware created by Yury Kuchura EU1KY, Wolfgang Kiefer DH1AKF, Ian Lee KD8CEC and other contributors. That is why the GPL v3 licence applies.

---

<p align="center"><a href="https://github.com/SQ2KRR">All projects</a> · <a href="https://github.com/SQ2KRR/SQ2KRR/blob/main/KONSTYTUCJA.md">Project standard (Polish)</a></p>
