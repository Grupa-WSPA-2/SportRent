# Schemat bazy danych — SportRent

**Projekt:** System wypożyczalni sprzętu sportowego  
**Wersja:** 1.1 (z uwzględnieniem CR-01 oraz CR-02)

## 1. Cel dokumentu

Dokument przedstawia strukturę relacyjnej bazy danych systemu SportRent dla zakresu wersji 1 (`v1`), w tym tabele, klucze główne, klucze obce, ograniczenia `CHECK` oraz powiązania z regułami biznesowymi (w tym zmianą **CR-02**).

## 2. Tabela UZYTKOWNIK

| Kolumna | Typ | Ograniczenia | Opis |
|---|---|---|---|
| id_uzytkownika | INT | PK, NOT NULL | Identyfikator użytkownika |
| imie | VARCHAR(50) | NOT NULL | Imię użytkownika |
| nazwisko | VARCHAR(80) | NOT NULL | Nazwisko użytkownika |
| email | VARCHAR(150) | UNIQUE, NOT NULL | Adres e-mail |
| haslo_hash | VARCHAR(255) | NOT NULL | Hash hasła |
| rola | VARCHAR(20) | NOT NULL, CHECK (`rola IN ('KLIENT', 'PRACOWNIK', 'ADMINISTRATOR')`) | Rola użytkownika |
| status | VARCHAR(20) | NOT NULL, CHECK (`status IN ('AKTYWNY', 'ZABLOKOWANY', 'NIEAKTYWNY')`) | Status konta użytkownika |
| data_utworzenia | TIMESTAMP | NOT NULL | Data utworzenia konta |

### Ograniczenia

- Adres e-mail musi być unikalny (`UNIQUE`).
- Rola użytkownika musi należeć do dozwolonego zbioru wartości (`KLIENT`, `PRACOWNIK`, `ADMINISTRATOR`).
- Status konta musi należeć do dozwolonego zbioru wartości (`AKTYWNY`, `ZABLOKOWANY`, `NIEAKTYWNY`).
- Hasło nie może być przechowywane w postaci jawnej.

**Powiązanie z BR:** BR-03, BR-07, BR-08, BR-09 (CR-02).

## 3. Tabela SPRZET

| Kolumna | Typ | Ograniczenia | Opis |
|---|---|---|---|
| id_sprzetu | INT | PK, NOT NULL | Identyfikator sprzętu |
| nazwa | VARCHAR(100) | NOT NULL | Nazwa sprzętu |
| opis | TEXT | NULL | Opis sprzętu |
| cena | DECIMAL(10,2) | NOT NULL, CHECK (`cena >= 0`) | Cena wypożyczenia |
| status | VARCHAR(20) | NOT NULL, CHECK (`status IN ('DOSTEPNY', 'WYPOZYCZONY', 'USZKODZONY', 'NIEDOSTEPNY')`) | Status dostępności sprzętu |
| stan_techniczny | VARCHAR(30) | NOT NULL, CHECK (`stan_techniczny IN ('DOBRY', 'USZKODZONY', 'WYMAGA_KONTROLI')`) | Stan techniczny sprzętu (CR-01) |
| data_dodania | TIMESTAMP | NOT NULL | Data dodania sprzętu |

### Ograniczenia

- Każdy egzemplarz sprzętu posiada unikalny identyfikator (`PRIMARY KEY`).
- Cena nie może być wartością ujemną (`CHECK cena >= 0`).
- Status sprzętu musi należeć do zbioru `('DOSTEPNY', 'WYPOZYCZONY', 'USZKODZONY', 'NIEDOSTEPNY')`.
- Stan techniczny sprzętu musi należeć do zbioru `('DOBRY', 'USZKODZONY', 'WYMAGA_KONTROLI')` (CR-01).
- Sprzęt uszkodzony lub wymagający kontroli nie może być udostępniony do wypożyczenia.

**Powiązanie z BR:** BR-01, BR-02, BR-05, BR-06 (CR-01).

## 4. Tabela WYPOZYCZENIE

| Kolumna | Typ | Ograniczenia | Opis |
|---|---|---|---|
| id_wypozyczenia | INT | PK, NOT NULL | Identyfikator wypożyczenia |
| id_uzytkownika | INT | FK, NOT NULL | Użytkownik wypożyczający sprzęt |
| id_sprzetu | INT | FK, NOT NULL | Wypożyczany sprzęt |
| id_pracownika | INT | FK, NULL | Pracownik obsługujący wypożyczenie / zwrot |
| data_wypozyczenia | DATE | NOT NULL | Data rozpoczęcia wypożyczenia |
| termin_zwrotu | DATE | NOT NULL | Planowana data zwrotu |
| data_zwrotu | DATE | NULL | Rzeczywista data zwrotu |
| status | VARCHAR(20) | NOT NULL, CHECK (`status IN ('AKTYWNE', 'ZAKONCZONE', 'PRZETERMINOWANE')`) | Status wypożyczenia |
| opis_uszkodzenia | TEXT | NULL | Informacja o uszkodzeniu |

### Klucze obce

- `id_uzytkownika` → `UZYTKOWNIK.id_uzytkownika`
- `id_sprzetu` → `SPRZET.id_sprzetu`
- `id_pracownika` → `UZYTKOWNIK.id_uzytkownika`

### Ograniczenia

- Wypożyczenie musi dotyczyć istniejącego użytkownika oraz sprzętu (i opcjonalnie pracownika).
- Status wypożyczenia musi należeć do zbioru `('AKTYWNE', 'ZAKONCZONE', 'PRZETERMINOWANE')`.
- Termin zwrotu nie może być wcześniejszy niż data wypożyczenia (`termin_zwrotu >= data_wypozyczenia`).
- Data zwrotu nie może być wcześniejsza niż data wypożyczenia (`data_zwrotu IS NULL OR data_zwrotu >= data_wypozyczenia`).
- Sprzęt nie może posiadać więcej niż jednego aktywnego wypożyczenia w tym samym czasie.

**Powiązanie z BR:** BR-01, BR-03, BR-04, BR-05, BR-07, BR-08 (CR-02).

## 5. Tabela BLOKADA (CR-02)

| Kolumna | Typ | Ograniczenia | Opis |
|---|---|---|---|
| id_blokady | INT | PK, NOT NULL | Identyfikator blokady |
| id_uzytkownika | INT | FK, NOT NULL | Zablokowany użytkownik |
| id_wypozyczenia | INT | FK, NULL | Wypożyczenie, które wywołało blokadę (np. opóźnienie zwrotu > 3 dni) |
| data_od | DATE | NOT NULL | Data rozpoczęcia blokady |
| data_do | DATE | NOT NULL | Planowana data zakończenia blokady (np. `data_od + 30 dni` dla BR-08) |
| data_zdjecia | DATE | NULL | Data przedterminowego zdjęcia blokady (BR-09) |
| zdjeta_przez | INT | FK, NULL | Identyfikator użytkownika/operatora zdejmującego blokadę (BR-09) |
| powod_zdjecia | TEXT | NULL | Uzasadnienie zdjęcia blokady (BR-09) |

### Klucze obce

- `id_uzytkownika` → `UZYTKOWNIK.id_uzytkownika`
- `id_wypozyczenia` → `WYPOZYCZENIE.id_wypozyczenia`
- `zdjeta_przez` → `UZYTKOWNIK.id_uzytkownika`

### Ograniczenia

- Data zakończenia blokady nie może być wcześniejsza niż data jej rozpoczęcia (`CHECK (data_do >= data_od)`).
- Jeśli podano datę zdjęcia blokady (`data_zdjecia`), muszą być również wypełnione `zdjeta_przez` oraz `powod_zdjecia`:
  `CHECK (data_zdjecia IS NULL OR (zdjeta_przez IS NOT NULL AND powod_zdjecia IS NOT NULL AND length(trim(powod_zdjecia)) > 0))`
- Jeśli podano `data_zdjecia`, nie powinna być wcześniejsza niż `data_od` (`CHECK (data_zdjecia IS NULL OR data_zdjecia >= data_od)`).

**Powiązanie z BR:** BR-08, BR-09 (CR-02).

## 6. Reguły biznesowe a ograniczenia bazy danych

| Reguła biznesowa | Implementacja |
|---|---|
| BR-01 — sprzęt nie może być wypożyczony ponownie | Kontrola aktywnego wypożyczenia oraz statusu sprzętu (`DOSTEPNY`) |
| BR-02 — każdy sprzęt posiada unikalny identyfikator | `PRIMARY KEY` na `SPRZET.id_sprzetu` |
| BR-03 — wypożyczenie tylko dla istniejącego klienta | `FOREIGN KEY` (`WYPOZYCZENIE.id_uzytkownika` → `UZYTKOWNIK.id_uzytkownika`) |
| BR-04 — wypożyczenie posiada datę rozpoczęcia i termin zwrotu | `NOT NULL` oraz `CHECK (termin_zwrotu >= data_wypozyczenia)` |
| BR-05 — po zwrocie aktualizowany jest status | Transakcja aktualizująca `WYPOZYCZENIE` oraz `SPRZET` (`status`, `stan_techniczny`) |
| BR-06 — sprzęt uszkodzony lub wymagający kontroli nie może być dostępny | `CHECK` na `status` i `stan_techniczny` (`CR-01`) oraz logika transakcyjna |
| BR-07 — wypożyczenie jest przypisane do użytkownika i sprzętu | `FOREIGN KEY` oraz `NOT NULL` na `id_uzytkownika` i `id_sprzetu` |
| BR-08 — blokada konta na 30 dni przy zwrocie > 3 dni po terminie (CR-02) | Rekord w `BLOKADA` (`data_od`, `data_do`, `id_wypozyczenia`), aktualizacja `UZYTKOWNIK.status` (`'ZABLOKOWANY'`) oraz weryfikacja aktywnej blokady w logice aplikacji / transakcji |
| BR-09 — zdjęcie blokady wyłącznie z podaniem przyczyny i osoby zdejmującej (CR-02) | `CHECK` wymagający `zdjeta_przez` i `powod_zdjecia` przy wypełnionym `data_zdjecia` oraz walidacja uprawnień i aktualizacja statusu konta w logice/transakcji |

## 7. Integralność danych

Baza danych w silniku PostgreSQL powinna zapewniać:

- integralność encji poprzez klucze główne (`PRIMARY KEY`);
- integralność referencyjną poprzez klucze obce (`FOREIGN KEY`);
- integralność domenową poprzez ograniczenia `CHECK` (w tym zbiory wartości ról, statusów, stanów technicznych oraz spójność pól zdjęcia blokady);
- integralność transakcyjną podczas wydawania sprzętu, przyjmowania zwrotu, nakładania blokady (`BR-08`) oraz jej zdejmowania (`BR-09`);
- ochronę przed równoczesnym wypożyczeniem tego samego egzemplarza sprzętu.

## 8. Uwagi

- Szczegóły implementacji ograniczeń odnoszą się do silnika bazodanowego PostgreSQL.
- Zmiany wynikające z **CR-01** (stan techniczny sprzętu) oraz **CR-02** (tabela `BLOKADA`, reguły `BR-08` i `BR-09`) zostały uwzględnione w strukturze schematu.
