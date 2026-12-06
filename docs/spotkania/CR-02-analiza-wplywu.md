# CR-02 — analiza wpływu

## 1. Opis zmiany

Użytkownik, który zwróci sprzęt ponad 3 dni po terminie, otrzymuje blokadę możliwości wypożyczania sprzętu na 30 dni.

Pracownik działu może ręcznie zdjąć blokadę, ale musi podać uzasadnienie.

## 2. Punkt wyjścia

Procesy:
- zwrot sprzętu,
- wypożyczenie sprzętu.

Przypadki użycia:
- PU-05 — zwrot sprzętu,
- przypadek użycia dotyczący wypożyczenia sprzętu.

## 3. Analiza wpływu

| Artefakt | Element | Rodzaj zmiany |
|---|---|---|
| docs/03-wymagania.md | Nowa reguła biznesowa: opóźnienie ponad 3 dni i blokada na 30 dni | Nowy |
| docs/03-wymagania.md | Wymaganie: pracownik może zdjąć blokadę z uzasadnieniem | Nowy |
| docs/04-procesy/ | Proces zwrotu — sprawdzenie opóźnienia i nałożenie blokady | Zmiana |
| docs/04-procesy/ | Proces wypożyczenia — sprawdzenie aktywnej blokady | Zmiana |
| docs/05-przypadki-uzycia/ | PU wypożyczenia — alternatywa: użytkownik zablokowany | Zmiana |
| docs/05-przypadki-uzycia/ | Nowy PU: Zdejmij blokadę | Nowy |
| docs/07-model-dziedzinowy/klasy.md | Klasa Blokada | Zmiana |
| docs/07-model-dziedzinowy/stany.md | Stan konta: Aktywne / Zablokowane | Zmiana |
| docs/07-model-dziedzinowy/sekwencje.md | Zwrot sprzętu z naliczeniem blokady | Nowy |
| docs/07-model-dziedzinowy/operacje.md | nałóżBlokadę, zdejmijBlokadę | Nowy |
| docs/macierz-sledzenia.md | Powiązania nowych BR i FR z PU, procesami i klasami | Zmiana |
| docs/CHANGELOG.md | Informacja o CR-02 | Nowy wpis |

## 4. Pytania do klienta

1. Czy okres 30 dni liczymy od dnia zwrotu sprzętu, czy od dnia przekroczenia terminu?
2. Czy blokada obejmuje również użytkowników, którzy już obecnie przetrzymują sprzęt?

## 5. Ryzyka

- Niejasny moment rozpoczęcia okresu blokady.
- Możliwość sporu dotyczącego daty rzeczywistego zwrotu.
- Konieczność zapisania pracownika i uzasadnienia przy ręcznym zdjęciu blokady.

## 6. Testy

- Zwrot dokładnie 3 dni po terminie — blokada nie powinna zostać nałożona.
- Zwrot 4 dni po terminie — blokada powinna zostać nałożona.
- Próba wypożyczenia podczas aktywnej blokady — operacja powinna zostać odrzucona.
- Ręczne zdjęcie blokady bez uzasadnienia — operacja powinna zostać odrzucona.

## 7. Decyzja

Do uzupełnienia po uzyskaniu odpowiedzi klienta.
