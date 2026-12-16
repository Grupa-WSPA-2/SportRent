# Macierz śledzenia wymagań — SportRent

**Projekt:** System wypożyczalni sprzętu sportowego  
**Wersja:** 0.5

## 1. Cel dokumentu

Celem macierzy śledzenia wymagań jest przedstawienie powiązań pomiędzy potrzebami użytkowników, wymaganiami systemowymi, historyjkami użytkownika, procesami biznesowymi, przypadkami użycia oraz klasami i stanami modelu dziedzinowego.

Macierz umożliwia sprawdzenie, czy wszystkie wymagania zostały uwzględnione w projekcie SportRent i powiązane z odpowiednimi elementami dokumentacji.

## 2. Legenda procesów

| ID procesu | Nazwa procesu | Opis |
|---|---|---|
| P-01 | Wypożyczenie sprzętu | Proces sprawdzania dostępności i rejestrowania wypożyczenia sprzętu. |
| P-02 | Zwrot sprzętu | Proces przyjmowania zwracanego sprzętu i aktualizacji jego statusu. |
| P-03 | Zarządzanie sprzętem | Proces dodawania, edytowania i aktualizacji informacji o sprzęcie. |

## 3. Macierz śledzenia wymagań funkcjonalnych

| Potrzeba | Wymaganie | Historyjka użytkownika | MoSCoW | Proces | PU | Klasa / stan |
|---|---|---|---|---|---|---|
| N-01 | FR-01 | US-01 | Must | P-01 | PU-01 | Sprzęt / Dostępny |
| N-01 | FR-02 | — | Should | P-01 | PU-01 | Sprzęt |
| N-02 | FR-03 | US-02 | Must | P-01 | PU-01 | Sprzęt |
| N-02 | FR-04 | — | Should | P-01 | PU-01 | Sprzęt |
| N-03 | FR-05 | US-03 | Must | P-03 | PU-06 | Sprzęt |
| N-03 | FR-06 | US-04 | Must | P-03 | PU-06 | Sprzęt |
| N-01, N-03 | FR-07 | US-05 | Must | P-01, P-02, P-03 | PU-04, PU-05, PU-06 | Sprzęt / Dostępny, Wypożyczony |
| N-04 | FR-08 | US-06 | Must | P-01 | PU-02, PU-04 | Wypożyczenie / Aktywne |
| N-04 | FR-09 | US-07 | Must | P-01 | PU-02, PU-04 | Wypożyczenie |
| N-06 | FR-10 | US-07 | Must | P-01 | PU-02, PU-04 | Wypożyczenie / Aktywne |
| N-05 | FR-11 | US-08 | Must | P-02 | PU-05 | Wypożyczenie / Zwrócone |
| N-01, N-05 | FR-12 | US-09 | Must | P-02 | PU-05 | Sprzęt / Dostępny |
| N-07 | FR-13 | US-10 | Must | P-02 | PU-05 | Sprzęt / Uszkodzony |
| N-08 | FR-14 | — | Should | P-02 | PU-05 | Wypożyczenie / Zwrócone |
| N-04, N-06 | FR-15 | US-11 | Must | P-01, P-02 | PU-04, PU-05 | Wypożyczenie / Aktywne |
| N-02, N-03, N-07 | FR-16 | US-12 | Should | P-01, P-02, P-03 | PU-01, PU-05, PU-06 | Sprzęt / Dobry, Uszkodzony, Wymaga kontroli |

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

| Reguła biznesowa | Powiązane wymagania |
|---|---|
| BR-01 | FR-07, FR-08 |
| BR-02 | FR-05, FR-06 |
| BR-03 | FR-08 |
| BR-04 | FR-09, FR-10 |
| BR-05 | FR-11, FR-12 |
| BR-06 | FR-07, FR-13, FR-16 |
| BR-07 | FR-08, FR-14 |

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

## 7. Powiązanie zmiany CR-01

**CR-01 — Dodanie informacji o stanie technicznym sprzętu**

Zmiana CR-01 rozszerza wymagania systemu o możliwość określania i aktualizowania stanu technicznego sprzętu.

Zmiana obejmuje:
- dodanie wymagania FR-16;
- dodanie historyjki użytkownika US-12;
- aktualizację reguły biznesowej BR-06;
- uwzględnienie stanów technicznych sprzętu w modelu dziedzinowym;
- aktualizację powiązań w macierzy śledzenia wymagań.

Proponowane wartości stanu technicznego:
- Dobry;
- Uszkodzony;
- Wymaga kontroli.

Zmiana CR-01 wymaga zatwierdzenia przez zespół i powinna zostać uwzględniona w dokumentacji po zakończeniu przeglądu Pull Request.

## Powiązanie wymagań z tabelami i ograniczeniami

| Wymaganie | Tabela / ograniczenie |
|---|---|
| FR-01 | SPRZET — status dostępności |
| FR-02 | SPRZET — nazwa, wyszukiwanie |
| FR-03 | SPRZET — opis |
| FR-04 | SPRZET — cena, CHECK cena >= 0 |
| FR-05 | SPRZET — PK id_sprzetu |
| FR-06 | SPRZET — aktualizacja danych |
| FR-07 | SPRZET — status, kontrola aktywnego wypożyczenia |
| FR-08 | WYPOZYCZENIE — FK id_uzytkownika, FK id_sprzetu |
| FR-09 | WYPOZYCZENIE — data_wypozyczenia NOT NULL |
| FR-10 | WYPOZYCZENIE — termin_zwrotu NOT NULL, CHECK dat |
| FR-11 | WYPOZYCZENIE — data_zwrotu |
| FR-12 | WYPOZYCZENIE, SPRZET — aktualizacja statusu |
| FR-13 | WYPOZYCZENIE — opis_uszkodzenia |
| FR-14 | WYPOZYCZENIE — FK id_uzytkownika |
| FR-15 | WYPOZYCZENIE — status, termin_zwrotu |
| FR-16 | SPRZET — stan_techniczny, ograniczenie dostępności |
| FR-17* | UZYTKOWNIK — status konta, ograniczenie możliwości wypożyczania |

\* FR-17 dotyczy CR-02 i powinno zostać dodane do macierzy dopiero po formalnym zatwierdzeniu oraz aktualizacji wymagań.

## 8. Podsumowanie

Macierz śledzenia wymagań przedstawia powiązania pomiędzy potrzebami użytkowników, wymaganiami funkcjonalnymi i niefunkcjonalnymi, regułami biznesowymi, historyjkami użytkownika, przypadkami użycia (PU), procesami biznesowymi oraz klasami i stanami modelu dziedzinowego.

Dzięki macierzy możliwe jest sprawdzenie kompletności wymagań oraz kontrolowanie ich realizacji na kolejnych etapach projektu SportRent.

Powiązania z procesami P-01, P-02 i P-03 mają charakter wstępny i powinny zostać zweryfikowane po przygotowaniu oraz przeglądzie diagramów BPMN.

## Historia zmian

- Uzupełnienie powiązań wymagań z przypadkami użycia.
- Aktualizacja macierzy śledzenia wymagań.
