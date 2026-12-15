# Schemat bazy danych — SportRent

**Projekt:** System wypożyczalni sprzętu sportowego  
**Wersja:** 1.0

## 1. Cel dokumentu

Dokument przedstawia strukturę relacyjnej bazy danych systemu SportRent, w tym tabele, klucze główne, klucze obce, ograniczenia oraz powiązania z regułami biznesowymi.

## 2. Tabela UZYTKOWNIK

| Kolumna | Typ | Ograniczenia | Opis |
|---|---|---|---|
| id_uzytkownika | INT | PK, NOT NULL | Identyfikator użytkownika |
| imie | VARCHAR(50) | NOT NULL | Imię użytkownika |
| nazwisko | VARCHAR(80) | NOT NULL | Nazwisko użytkownika |
| email | VARCHAR(150) | UNIQUE, NOT NULL | Adres e-mail |
| haslo_hash | VARCHAR(255) | NOT NULL | Hash hasła |
| rola | VARCHAR(20) | NOT NULL | Rola użytkownika |
| status | VARCHAR(20) | NOT NULL | Status konta |
| data_utworzenia | TIMESTAMP | NOT NULL | Data utworzenia konta |

### Ograniczenia

- Adres e-mail musi być unikalny.
- Rola użytkownika musi należeć do dozwolonego zbioru wartości.
- Status konta musi należeć do dozwolonego zbioru wartości.
- Hasło nie może być przechowywane w postaci jawnej.

**Powiązanie z BR:** BR-03, BR-07 oraz proponowana reguła BR-08 dotycząca blokady użytkownika.

## 3. Tabela SPRZET

| Kolumna | Typ | Ograniczenia | Opis |
|---|---|---|---|
| id_sprzetu | INT | PK, NOT NULL | Identyfikator sprzętu |
| nazwa | VARCHAR(100) | NOT NULL | Nazwa sprzętu |
| opis | TEXT | NULL | Opis sprzętu |
| cena | DECIMAL(10,2) | CHECK cena >= 0 | Cena wypożyczenia |
| status | VARCHAR(20) | NOT NULL | Status dostępności |
| stan_techniczny | VARCHAR(30) | NOT NULL | Stan techniczny sprzętu |
| data_dodania | TIMESTAMP | NOT NULL | Data dodania sprzętu |

### Ograniczenia

- Każdy egzemplarz sprzętu posiada unikalny identyfikator.
- Cena nie może być wartością ujemną.
- Status sprzętu musi należeć do określonego zbioru wartości.
- Sprzęt uszkodzony lub wymagający kontroli nie może być udostępniony do wypożyczenia.

**Powiązanie z BR:** BR-01, BR-02, BR-05, BR-06.

## 4. Tabela WYPOZYCZENIE

| Kolumna | Typ | Ograniczenia | Opis |
|---|---|---|---|
| id_wypozyczenia | INT | PK, NOT NULL | Identyfikator wypożyczenia |
| id_uzytkownika | INT | FK, NOT NULL | Użytkownik wypożyczający sprzęt |
| id_sprzetu | INT | FK, NOT NULL | Wypożyczany sprzęt |
| data_wypozyczenia | DATE | NOT NULL | Data rozpoczęcia wypożyczenia |
| termin_zwrotu | DATE | NOT NULL | Planowana data zwrotu |
| data_zwrotu | DATE | NULL | Rzeczywista data zwrotu |
| status | VARCHAR(20) | NOT NULL | Status wypożyczenia |
| opis_uszkodzenia | TEXT | NULL | Informacja o uszkodzeniu |

### Klucze obce

- `id_uzytkownika` → `UZYTKOWNIK.id_uzytkownika`
- `id_sprzetu` → `SPRZET.id_sprzetu`

### Ograniczenia

- Wypożyczenie musi dotyczyć istniejącego użytkownika.
- Wypożyczenie musi dotyczyć istniejącego sprzętu.
- Termin zwrotu nie może być wcześniejszy niż data wypożyczenia.
- Data zwrotu nie może być wcześniejsza niż data wypożyczenia.
- Sprzęt nie może posiadać więcej niż jednego aktywnego wypożyczenia w tym samym czasie.
- Każde wypożyczenie musi być powiązane z konkretnym użytkownikiem i egzemplarzem sprzętu.

**Powiązanie z BR:** BR-01, BR-03, BR-04, BR-05, BR-07.

## 5. Reguły biznesowe a ograniczenia bazy danych

| Reguła biznesowa | Implementacja |
|---|---|
| BR-01 — sprzęt nie może być wypożyczony ponownie | Kontrola aktywnego wypożyczenia oraz statusu sprzętu |
| BR-02 — każdy sprzęt posiada unikalny identyfikator | PRIMARY KEY |
| BR-03 — wypożyczenie tylko dla istniejącego klienta | FOREIGN KEY |
| BR-04 — wypożyczenie posiada datę rozpoczęcia i termin zwrotu | NOT NULL oraz CHECK |
| BR-05 — po zwrocie aktualizowany jest status | Transakcja aktualizująca wypożyczenie i sprzęt |
| BR-06 — sprzęt uszkodzony nie może być dostępny | CHECK/logika transakcyjna |
| BR-07 — wypożyczenie jest przypisane do użytkownika i sprzętu | FOREIGN KEY |

## 6. Integralność danych

Baza danych powinna zapewniać:

- integralność encji poprzez klucze główne;
- integralność referencyjną poprzez klucze obce;
- integralność domenową poprzez ograniczenia CHECK;
- integralność transakcyjną podczas wypożyczania i zwrotu sprzętu;
- ochronę przed równoczesnym wypożyczeniem tego samego egzemplarza.

## 7. Uwagi

Szczegóły implementacji ograniczeń zależą od wybranego silnika bazy danych PostgreSQL.

Reguły dotyczące blokowania użytkownika wymagają uzgodnienia z CR-02 i zatwierdzenia przez zespół.
