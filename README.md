# Stock Market Predictions — EDA

Projekt studencki z przedmiotu **Eksploracyjna Analiza Danych (EDA)**.

## Cel

Klasyfikacja sygnału **BUY / HOLD / SELL** w horyzoncie 5 dni handlowych dla 25 największych spółek USA z 5 sektorów (IT, Communication Services, Consumer Discretionary, Financials, Health Care).

To **nie jest** przewidywanie ceny — etykieta to przyszły 5-dniowy zwrot względem progu zależnego od zmienności.

## Dane

- Źródło: [yfinance](https://pypi.org/project/yfinance/), dane dzienne 2014–2025.
- `dane/<sektor>.csv` — ceny per sektor (format szeroki).
- `dane/all_stocks.csv` — wszystkie spółki w jednym pliku (format długi).

## Struktura

```
dane/
  pobieranie_danych.ipynb          # pobieranie danych z yfinance
  *.csv                            # dane per sektor + all_stocks.csv

sprawdzenie i przygotowanie danych/
  wyswieltanie_danych.ipynb        # wczytanie danych, braki, log-zwroty, wstępne statystyki
  czyszczenie_danych.ipynb         # czyszczenie i przygotowanie danych
  raport_profilowanie.html         # automatyczny raport profilujący dane
```

## Stan projektu

- [x] Pobranie i wstępna eksploracja danych
- [x] Analiza korelacji między spółkami/sektorami
- [ ] Budowa zmiennej celu i cech (zwroty, zmienność, RSI, itd.)
- [ ] Modelowanie (baseline, regresja logistyczna, LightGBM)
- [ ] Walidacja chronologiczna + backtest

## Uwaga

Projekt edukacyjny — nie stanowi porady inwestycyjnej.
