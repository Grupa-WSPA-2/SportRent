# Macierz śledzenia wymagań — SportRent

**Projekt:** System wypożyczalni sprzętu sportowego  
**Wersja:** 0.6 (z uwzględnieniem CR-01 oraz CR-02)

## 1. Cel dokumentu

Celem macierzy śledzenia wymagań jest przedstawienie powiązań pomiędzy potrzebami użytkowników, wymaganiami systemowymi, historyjkami użytkownika, procesami biznesowymi, przypadkami użycia, klasami/stanami modelu dziedzinowego oraz tabelami i ograniczeniami bazy danych.

Macierz umożliwia sprawdzenie, czy wszystkie wymagania zostały uwzględnione w projekcie SportRent i powiązane z odpowiednimi elementami dokumentacji.

## 2. Legenda procesów

| ID procesu | Nazwa procesu | Opis |
|---|---|---|
| P-01 | Wypożyczenie sprzętu | Proces sprawdzania dostępności i rejestrowania wypożyczenia sprzętu. |
| P-02 | Zwrot sprzętu | Proces przyjmowania zwracanego sprzętu i aktualizacji jego statusu. |
| P-03 | Zarządzanie sprzętem | Proces dodawania, edytowania i aktualizacji informacji o sprzęcie. |
| P-04 | Obsługa blokad kont | Proces weryfikacji, nakładania i zdejmowania blokad kont użytkowników (CR-02). |

## 3. Macierz śledzenia wymagań funkcjonalnych

| Potrzeba | Wymaganie | Historyjka użytkownika | MoSCoW | Proces | PU | Klasa / stan | Tabela / ograniczenie |
|---|---|---|---|---|---|---|---|
| N-01 | FR-01 | US-01 | Must | P-01 | PU-01 | Sprzęt / Dostępny | `SPRZET` — status dostępności (`DOSTEPNY`) |
| N-01 | FR-02 | — | Should | P-01 | PU-01 | Sprzęt | `SPRZET` — nazwa, wyszukiwanie/filtrowanie |
| N-02 | FR-03 | US-02 | Must | P-01 | PU-01 | Sprzęt | `SPRZET` — opis, szczegóły egzemplarza |
| N-02 | FR-04 | — | Should | P-01 | PU-01 | Sprzęt | `SPRZET` — cena (`CHECK cena >= 0`) |
| N-03 | FR-05 | US-03 | Must | P-03 | PU-06 | Sprzęt | `SPRZET` — `PK id_sprzetu`, dodanie sprzętu |
| N-03 | FR-06 | US-04 | Must | P-03 | PU-06 | Sprzęt | `SPRZET` — aktualizacja danych sprzętu |
| N-01, N-03 | FR-07 | US-05 | Must | P-01, P-02, P-03 | PU-04, PU-05, PU-06 | Sprzęt / Dostępny, Wypożyczony | `SPRZET` — `status`, kontrola aktywnego wypożyczenia |
| N-04 | FR-08 | US-06 | Must | P-01 | PU-02, PU-04 | Wypożyczenie / Aktywne | `WYPOZYCZENIE` — `FK id_uzytkownika`, `FK id_sprzetu` |
| N-04 | FR-09 | US-07 | Must | P-01 | PU-02, PU-04 | Wypożyczenie | `WYPOZYCZENIE` — `data_wypozyczenia NOT NULL` |
| N-06 | FR-10 | US-07 | Must | P-01 | PU-02, PU-04 | Wypożyczenie / Aktywne | `WYPOZYCZENIE` — `termin_zwrotu NOT NULL`, `CHECK (termin_zwrotu >= data_wypozyczenia)` |
| N-05 | FR-11 | US-08 | Must | P-02 | PU-05 | Wypożyczenie / Zwrócone | `WYPOZYCZENIE` — `data_zwrotu`, `CHECK (data_zwrotu >= data_wypozyczenia)` |
| N-01, N-05 | FR-12 | US-09 | Must | P-02 | PU-05 | Sprzęt / Dostępny | `WYPOZYCZENIE`, `SPRZET` — aktualizacja statusu po zwrocie |
| N-07 | FR-13 | US-10 | Must | P-02 | PU-05 | Sprzęt / Uszkodzony | `WYPOZYCZENIE` — `opis_uszkodzenia`, `SPRZET` — `stan_techniczny` |
| N-08 | FR-14 | — | Should | P-02 | PU-05 | Wypożyczenie / Zwrócone | `WYPOZYCZENIE` — `FK id_uzytkownika`, historia wypożyczeń |
| N-04, N-06 | FR-15 | US-11 | Must | P-01, P-02 | PU-04, PU-05 | Wypożyczenie / Aktywne | `WYPOZYCZENIE` — `status`, `termin_zwrotu` |
| N-02, N-03, N-07 | FR-16 | US-12 | Should | P-01, P-02, P-03 | PU-01, PU-05, PU-06 | Sprzęt / Dobry, Uszkodzony, Wymaga kontroli | `SPRZET` — `stan_techniczny` (`CHECK` na wartości CR-01) |
| N-11 | FR-17 | US-13 | Must | P-02, P-04 | PU-05 | Wypożyczenie / Blokada | `WYPOZYCZENIE` (`termin_zwrotu`, `data_zwrotu`), `BLOKADA` (`data_od`, `data_do`) — sprawdzenie opóźnienia i nałożenie blokady przy zwrocie ponad 3 dni po terminie |
| N-11 | FR-18 | US-14 | Must | P-01, P-04 | PU-04 | Użytkownik / Blokada | `BLOKADA` (`id_uzytkownika`, `data_od`, `data_do`), `UZYTKOWNIK` — sprawdzenie aktywnej blokady przed utworzeniem wypożyczenia i odrzucenie próby (BR-08) |
| N-11 | FR-19 | US-15 | Must | P-04 | — | Blokada / Użytkownik / Pracownik | `BLOKADA` (`data_zdjecia`, `zdjeta_przez`, `powod_zdjecia`) — zdjęcie aktywnej blokady przez pracownika po podaniu uzasadnienia (BR-09) |

## 4. Macierz śledzenia wymagań niefunkcjonalnych

| Potrzeba | Wymaganie | Kategoria ISO/IEC 25010 | MoSCoW |
|---|---|---|---|
| N-09 | NFR-01 | Użyteczność (Usability) | Must |
| N-09 | NFR-02 | Wydajność (Performance Efficiency) | Should |
| N-10 | NFR-03 | Bezpieczeństwo (Security) | Must |
| N-10 | NFR-04 | Bezpieczeństwo (Security) | Must |
| N-10 | NFR-05 | Niezawodność (Reliability) | Must |
| N-09 | NFR-06 | Elastyczność (Flexibility) | Should |
| N-09 | NFR-07 | Łatwość utrzymania (Maintainability) | Should |
| N-10 | NFR-08 | Niezawodność (Reliability) | Should |

Wymagania niefunkcjonalne dotyczą jakości i sposobu działania całego systemu, dlatego nie są przypisane do pojedynczego procesu biznesowego ani konkretnego stanu obiektu.

## 5. Powiązania reguł biznesowych

| Reguła biznesowa | Powiązane wymagania | Ograniczenie / realizacja |
|---|---|---|
| BR-01 | FR-07, FR-08 | Kontrola statusu `SPRZET.status` (`DOSTEPNY`) oraz brak równoległego aktywnego wypożyczenia |
| BR-02 | FR-05, FR-06 | `PRIMARY KEY` na `SPRZET.id_sprzetu` (unikalny identyfikator egzemplarza) |
| BR-03 | FR-08 | `FOREIGN KEY` (`WYPOZYCZENIE.id_uzytkownika` → `UZYTKOWNIK.id_uzytkownika`) |
| BR-04 | FR-09, FR-10 | `NOT NULL` oraz `CHECK (termin_zwrotu >= data_wypozyczenia)` |
| BR-05 | FR-11, FR-12 | Transakcyjna aktualizacja `WYPOZYCZENIE` oraz `SPRZET` (`status`, `stan_techniczny`) przy zwrocie |
| BR-06 | FR-07, FR-13, FR-16 | `CHECK` na `SPRZET.stan_techniczny` (`DOBRY`, `USZKODZONY`, `WYMAGA_KONTROLI`) oraz blokada wydania niesprawnego sprzętu |
| BR-07 | FR-08, FR-14 | `FOREIGN KEY` i `NOT NULL` na `WYPOZYCZENIE.id_uzytkownika` oraz `WYPOZYCZENIE.id_sprzetu` |
| BR-08 | FR-17, FR-18 | Blokada na 30 dni przy zwrocie > 3 dni po terminie (`BLOKADA.data_do`, `UZYTKOWNIK.status = 'ZABLOKOWANY'`, weryfikacja przy wydaniu) |
| BR-09 | FR-19 | `CHECK` na `BLOKADA`: wypełnienie `data_zdjecia` wymaga podania `zdjeta_przez` (`FK`) oraz `powod_zdjecia` |

## 6. Powiązania historyjek użytkownika

| ID | Historyjka użytkownika | Powiązane wymagania |
|---|---|---|
| US-01 | Jako klient chcę przeglądać dostępny sprzęt, aby wybrać interesujący mnie produkt. | FR-01 |
| US-02 | Jako klient chcę zobaczyć szczegółowe informacje o sprzęcie, aby poznać jego właściwości. | FR-03 |
| US-03 | Jako pracownik chcę dodawać nowy sprzęt, aby aktualizować ofertę wypożyczalni. | FR-05 |
| US-04 | Jako pracownik chcę edytować dane sprzętu, aby utrzymywać aktualne informacje. | FR-06 |
| US-05 | Jako pracownik chcę zmieniać status sprzętu, aby kontrolować jego dostępność. | FR-07 |
| US-06 | Jako pracownik chcę rejestrować wypożyczenia, aby zapisywać informacje o wynajmie sprzętu. | FR-08 |
| US-07 | Jako pracownik chcę zapisywać datę rozpoczęcia i planowaną datę zwrotu, aby kontrolować okres wypożyczenia. | FR-09, FR-10 |
| US-08 | Jako pracownik chcę rejestrować zwroty sprzętu, aby aktualizować informacje o wypożyczeniach. | FR-11 |
| US-09 | Jako pracownik chcę aktualizować dostępność sprzętu po jego zwrocie, aby inni klienci mogli go wypożyczyć. | FR-12 |
| US-10 | Jako pracownik chcę zapisywać informacje o uszkodzeniach sprzętu, aby kontrolować jego stan techniczny. | FR-13 |
| US-11 | Jako pracownik chcę przeglądać aktualne wypożyczenia i terminy zwrotu, aby kontrolować wypożyczony sprzęt. | FR-15 |
| US-12 | Jako pracownik chcę określać i aktualizować stan techniczny sprzętu, aby kontrolować jego sprawność i bezpieczeństwo użytkowania. | FR-16 |
| US-13 | Jako pracownik chcę, aby system sprawdzał opóźnienie przy rejestrowaniu zwrotu i nakładał blokadę po przekroczeniu 3 dni opóźnienia, aby egzekwować zasady wypożyczalni. | FR-17 |
| US-14 | Jako pracownik chcę, aby system sprawdzał aktywną blokadę klienta przed utworzeniem wypożyczenia, aby nie wypożyczać sprzętu osobie z zablokowanym kontem. | FR-18 |
| US-15 | Jako pracownik chcę móc zdjąć aktywną blokadę po podaniu uzasadnienia, aby obsłużyć uzasadnione wyjątki i zachować historię decyzji. | FR-19 |

## 7. Powiązanie zmian CR-01 oraz CR-02

### CR-01 — Dodanie informacji o stanie technicznym sprzętu

Zmiana CR-01 rozszerza wymagania systemu o możliwość określania i aktualizowania stanu technicznego sprzętu (`DOBRY`, `USZKODZONY`, `WYMAGA_KONTROLI`).

Zmiana obejmuje:
- dodanie wymagania FR-16 oraz historyjki US-12;
- aktualizację reguły biznesowej BR-06;
- uwzględnienie stanów technicznych sprzętu w modelu dziedzinowym oraz kolumnie `stan_techniczny` w bazie danych;
- aktualizację powiązań w macierzy śledzenia wymagań.

### CR-02 — Blokada konta użytkownika przy opóźnieniu zwrotu > 3 dni oraz zdejmowanie blokady

Zmiana CR-02 wprowadza mechanizm blokowania konta użytkownika na 30 dni w przypadku zwrotu sprzętu ponad 3 dni po terminie oraz rejestrowanie zdjęcia blokady z uzasadnieniem.

Zmiana obejmuje:
- dodanie wymagań FR-17, FR-18 oraz FR-19 i powiązanych historyjek US-13, US-14 oraz US-15 do macierzy śledzenia;
- dodanie reguł biznesowych BR-08 oraz BR-09 wraz z powiązaniami i ograniczeniami;
- dodanie encji/tabeli `BLOKADA` oraz powiązanych ograniczeń w `erd.md` i `schemat.md`;
- przeniesienie kolumny powiązań z tabelami i ograniczeniami bezpośrednio do głównej macierzy wymagań funkcjonalnych.

## 8. Podsumowanie

Macierz śledzenia wymagań przedstawia powiązania pomiędzy potrzebami użytkowników, wymaganiami funkcjonalnymi i niefunkcjonalnymi, regułami biznesowymi, historyjkami użytkownika, przypadkami użycia (PU), procesami biznesowymi, klasami/stanami modelu dziedzinowego oraz strukturą bazy danych.

Dzięki macierzy możliwe jest sprawdzenie kompletności wymagań oraz kontrolowanie ich realizacji na kolejnych etapach projektu SportRent.

Powiązania z procesami P-01, P-02, P-03 i P-04 mają charakter roboczy i powinny zostać zweryfikowane po przeglądzie dokumentacji oraz diagramów BPMN.

## Historia zmian

- Przeniesienie kolumny z tabelami i ograniczeniami do głównej macierzy wymagań funkcjonalnych, dodanie FR-17–FR-19 oraz reguł BR-08–BR-09 (CR-02).
- Uzupełnienie powiązań wymagań z przypadkami użycia.
- Uzupełnienie historyjek US-13–US-15 dla FR-17–FR-19 oraz korekta powiązań procesów, przypadków użycia i reguły BR-09.
