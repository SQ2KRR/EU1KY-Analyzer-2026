<!-- Ten plik tworzy SQ2KRR/standard/zbuduj.py. Zmieniaj dane w SQ2KRR/standard/projekty/EU1KY-Analyzer-2026.json. -->
<p align="center"><img src="grafiki/naglowek.webp" width="100%" alt="EU1KY Analyzer 2026"></p>

# EU1KY Analyzer 2026 2.2.1

**Polski** · [English](README.en.md) · [Русский](README.ru.md)

**Rozbudowane oprogramowanie analizatora antenowego EU1KY.**

Nowy interfejs i dodatkowe pomiary dla analizatora na płytce STM32F746G-DISCO. Menu po polsku, angielsku, niemiecku i rosyjsku.

| Wersja | Stan | Wymagania | Licencja |
|:---:|:---:|:---:|:---:|
| 2.2.1 | stabilna | STM32F746G-DISCO | [GPL v3](LICENSE) |

### [⬇ Pobierz wersję 2.2.1](https://github.com/SQ2KRR/EU1KY-Analyzer-2026/raw/main/firmware/EU1KY-PL_2026_V2.2.1.bin)

<table>
<tr>
<td width="33%" align="center"><img src="images/screenshots/01-main-menu-v21.png" alt="Menu główne"><br><sub>Menu główne</sub></td>
<td width="33%" align="center"><img src="images/screenshots/03-swr-graph-v21.png" alt="Wykres SWR"><br><sub>Wykres SWR</sub></td>
<td width="33%" align="center"><img src="images/screenshots/04-rf-components-v21.png" alt="Pomiar indukcyjności"><br><sub>Pomiar indukcyjności</sub></td>
</tr>
</table>

## Możliwości

- Impedancja, SWR, wykres Smitha i strojenie anten
- Skalarny pomiar S21 z analizą filtrów
- TDR: długość kabla i miejsca nieciągłości
- Skaner RF, pomiar elementów L, C, R i kwarców
- Generator sygnału, WSPR i FT8

## Instalacja

1. Pobierz plik BIN.
2. Podłącz płytkę STM32F746G-DISCO przez USB i skopiuj plik na jej dysk.
3. Po uruchomieniu sprawdź stan kalibracji przed dokładnymi pomiarami.

## Pierwsze kroki

1. Wykonaj kalibrację OSL na końcu przewodu pomiarowego: OPEN, SHORT i LOAD.
2. Podłącz antenę, wybierz pasmo i uruchom wykres SWR.
3. Aby zmierzyć kabel, wybierz **Analiza → TDR**. Dla kabla o znanej długości ustaw Vf i zapisz go.
4. Do pomiaru S21 wykonaj najpierw kalibrację THRU, a potem kalibrację z tłumikiem 30 dB.

## Zanim użyjesz

- **Na wejściu analizatora nie może być mocy nadajnika.** Przed pomiarem odłącz nadajnik od anteny.
- S21 wymaga wyprowadzenia wyjścia CLK2 z Si5351 na dodatkowe złącze. Wiele analizatorów go nie ma.
- To przyrząd amatorski. Pomiar S21 nie obejmuje fazy.

## Dokumentacja

- [Analiza: S21, skaner, TDR](docs/EU1KY-PL_2026_V2.2_ANALIZA_Rozdzialy_6-7.pdf)
- [Pomiary](docs/EU1KY-PL_2026_V2.1_Manual_Part_1_Measurement.pdf)
- [Pomiary po rosyjsku](docs/EU1KY-RU_2026_V2.1_Manual_Part_1_Measurement.pdf)
- [Wcześniejsze wersje](https://github.com/SQ2KRR/EU1KY-Analyzer-2026/releases)
- [Szczegółowy opis](docs/OPIS_SZCZEGOLOWY.md)
- [Zgłoś błąd](https://github.com/SQ2KRR/EU1KY-Analyzer-2026/issues)

## Licencja

Kod i dokumentacja projektu: [GPL v3](LICENSE). Biblioteki i materiały innych autorów zachowują własne licencje.

Projekt rozwija oprogramowanie, które stworzyli Yury Kuchura EU1KY, Wolfgang Kiefer DH1AKF, Ian Lee KD8CEC i inni współtwórcy. Dlatego obowiązuje licencja GPL v3.

---

<p align="center"><a href="https://github.com/SQ2KRR">Wszystkie projekty</a> · <a href="https://github.com/SQ2KRR/SQ2KRR/blob/main/KONSTYTUCJA.md">Zasady projektów</a></p>
