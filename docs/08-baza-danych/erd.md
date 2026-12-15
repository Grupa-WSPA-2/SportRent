# Diagram ERD — SportRent

**Projekt:** System wypożyczalni sprzętu sportowego  
**Wersja:** 1.0

## 1. Cel dokumentu

Celem dokumentu jest przedstawienie struktury danych systemu SportRent oraz relacji pomiędzy głównymi encjami.

Model obejmuje użytkowników, sprzęt sportowy oraz wypożyczenia.

## 2. Diagram ERD

```mermaid
erDiagram
    UZYTKOWNIK ||--o{ WYPOZYCZENIE : realizuje
    SPRZET ||--o{ WYPOZYCZENIE : dotyczy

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
        date data_wypozyczenia
        date termin_zwrotu
        date data_zwrotu
        string status
        string opis_uszkodzenia
    }
```

## 3. Opis encji

### Użytkownik

Encja przechowuje dane użytkowników systemu oraz informacje niezbędne do uwierzytelniania i określania uprawnień.

### Sprzęt

Encja przechowuje informacje o wyposażeniu sportowym dostępным w systemie, jego cenie, statusie dostępności oraz stanie technicznym.

### Wypożyczenie

Encja przechowuje informacje o wypożyczeniu sprzętu przez użytkownika, terminie zwrotu oraz rzeczywistej dacie zwrotu.

## 4. Relacje

- Jeden użytkownik może posiadać wiele wypożyczeń.
- Jedno wypożyczenie należy do jednego użytkownika.
- Jeden sprzęt może występować w wielu wypożyczeniach w różnych okresach.
- Jedno wypożyczenie dotyczy jednego egzemplarza sprzętu.

## 5. Uwagi

Model przedstawia podstawową strukturę danych systemu SportRent.

Nazwy encji i atrybutów powinny być zgodne z diagramem klas oraz dokumentacją modelu dziedzinowego projektu.
