
# Diagram ERD — SportRent

**Projekt:** System wypożyczalni sprzętu sportowego  
**Wersja:** 1.1 (z uwzględnieniem CR-01 oraz CR-02)

## 1. Cel dokumentu

Celem dokumentu jest przedstawienie struktury danych systemu SportRent oraz relacji pomiędzy głównymi encjami w zakresie wersji 1 (`v1`).

Model obejmuje użytkowników (w tym pracowników i klientów), sprzęt sportowy, wypożyczenia oraz blokady kont użytkowników (`CR-02`).

## 2. Diagram ERD

```mermaid
erDiagram
    UZYTKOWNIK ||--o{ WYPOZYCZENIE : realizuje
    UZYTKOWNIK ||--o{ WYPOZYCZENIE : obsluguje
    SPRZET ||--o{ WYPOZYCZENIE : dotyczy
    UZYTKOWNIK ||--o{ BLOKADA : podlega
    WYPOZYCZENIE ||--o{ BLOKADA : powoduje
    UZYTKOWNIK ||--o{ BLOKADA : zdejmuje

    UZYTKOWNIK {
        int id_uzytkownika PK
        string imie
        string nazwisko
        string email UK
        string haslo_hash
        string rola
        string status
        datetime data_utworzenia
    }

    SPRZET {
        int id_sprzetu PK
        string nazwa
        string opis
        decimal cena
        string status
        string stan_techniczny
        datetime data_dodania
    }

    WYPOZYCZENIE {
        int id_wypozyczenia PK
        int id_uzytkownika FK
        int id_sprzetu FK
        int id_pracownika FK
        date data_wypozyczenia
        date termin_zwrotu
        date data_zwrotu
        string status
        string opis_uszkodzenia
    }

    BLOKADA {
        int id_blokady PK
        int id_uzytkownika FK
        int id_wypozyczenia FK
        date data_od
        date data_do
        date data_zdjecia
        int zdjeta_przez FK
        string powod_zdjecia
    }
