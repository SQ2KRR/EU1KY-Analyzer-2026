<!-- Ten plik tworzy SQ2KRR/standard/zbuduj.py. Zmieniaj dane w SQ2KRR/standard/projekty/EU1KY-Analyzer-2026.json. -->
<p align="center"><img src="grafiki/naglowek.webp" width="100%" alt="EU1KY Analyzer 2026"></p>

# EU1KY Analyzer 2026 2.2.1

[Polski](README.md) · [English](README.en.md) · **Русский**

**Расширенная прошивка для антенного анализатора EU1KY.**

Новый интерфейс и дополнительные измерения для анализатора на плате STM32F746G-DISCO. Меню на польском, английском, немецком и русском языках.

| Версия | Состояние | Требования | Лицензия |
|:---:|:---:|:---:|:---:|
| 2.2.1 | стабильная | STM32F746G-DISCO | [GPL v3](LICENSE) |

### [⬇ Скачать версию 2.2.1](https://github.com/SQ2KRR/EU1KY-Analyzer-2026/raw/main/firmware/EU1KY-PL_2026_V2.2.1.bin)

<table>
<tr>
<td width="33%" align="center"><img src="images/screenshots/01-main-menu-v21.png" alt="Главное меню"><br><sub>Главное меню</sub></td>
<td width="33%" align="center"><img src="images/screenshots/03-swr-graph-v21.png" alt="График КСВ"><br><sub>График КСВ</sub></td>
<td width="33%" align="center"><img src="images/screenshots/04-rf-components-v21.png" alt="Измерение индуктивности"><br><sub>Измерение индуктивности</sub></td>
</tr>
</table>

## Возможности

- Импеданс, КСВ, диаграмма Смита и настройка антенн
- Скалярное измерение S21 с анализом фильтров
- TDR: длина кабеля и места неоднородностей
- ВЧ-сканер, измерение L, C, R и кварцев
- Генератор сигналов, WSPR и FT8

## Установка

1. Скачайте файл BIN.
2. Подключите плату STM32F746G-DISCO по USB и скопируйте файл на её диск.
3. После запуска проверьте состояние калибровки перед точными измерениями.

## Первые шаги

1. Выполните калибровку OSL на конце измерительного кабеля: OPEN, SHORT и LOAD.
2. Подключите антенну, выберите диапазон и запустите график КСВ.
3. Чтобы измерить кабель, выберите **Анализ → TDR**. Для кабеля известной длины задайте и сохраните Vf.
4. Для S21 сначала выполните калибровку THRU, затем калибровку с аттенюатором 30 дБ.

## Перед использованием

- **Мощность передатчика не должна попадать на вход анализатора.** Перед измерением отключите передатчик от антенны.
- Для S21 выход CLK2 микросхемы Si5351 нужно вывести на дополнительный разъём. На многих анализаторах его нет.
- Это любительский прибор. Фаза S21 не измеряется.

## Документация

- [Анализ: S21, сканер, TDR (на польском)](docs/EU1KY-PL_2026_V2.2_ANALIZA_Rozdzialy_6-7.pdf)
- [Измерения (на польском)](docs/EU1KY-PL_2026_V2.1_Manual_Part_1_Measurement.pdf)
- [Измерения](docs/EU1KY-RU_2026_V2.1_Manual_Part_1_Measurement.pdf)
- [Предыдущие версии](https://github.com/SQ2KRR/EU1KY-Analyzer-2026/releases)
- [Подробное описание (на польском)](docs/OPIS_SZCZEGOLOWY.md)
- [Сообщить об ошибке](https://github.com/SQ2KRR/EU1KY-Analyzer-2026/issues)

## Лицензия

Код и документация проекта: [GPL v3](LICENSE). Библиотеки и материалы других авторов сохраняют свои лицензии.

Проект развивает прошивку, которую создали Yury Kuchura EU1KY, Wolfgang Kiefer DH1AKF, Ian Lee KD8CEC и другие участники. Поэтому действует лицензия GPL v3.

---

<p align="center"><a href="https://github.com/SQ2KRR">Все проекты</a> · <a href="https://github.com/SQ2KRR/SQ2KRR/blob/main/KONSTYTUCJA.md">Правила проектов (на польском)</a></p>
