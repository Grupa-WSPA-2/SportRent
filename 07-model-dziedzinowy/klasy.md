# Model dziedzinowy — klasy (SportRent)

> **Uwaga dotycząca zakresu wersji 1 (v1):** Zgodnie z decyzją w `docs/03-wymagania.md` (część 6) klasy `Rezerwacja` i `Kaucja` (wraz z powiązanymi enumami i relacjami) są oznaczone jako **Won't w wersji 1**. Model uwzględnia również zmiany z **CR-01** (`stanTechniczny`) oraz **CR-02** (`Blokada`).

## Tabela kandydatów na klasy

| Lp. | Kandydat | Decyzja | Uzasadnienie |
|---|---|---|---|
| 1 | Sprzęt sportowy (`SprzetSportowy`) | **klasa** | Kluczowe pojęcie dziedziny z atrybutami (nazwa, opis, status, stan techniczny, cena wypożyczenia) oraz cyklem życia |
| 2 | Kategoria sprzętu (`KategoriaSprzetu`) | **klasa** | Grupuje sprzęt o podobnym przeznaczeniu |
| 3 | Klient (`Klient`) | **klasa** | Osoba korzystająca z usług wypożyczalni, dokonująca wypożyczeń; może podlegać blokadzie (`Blokada`) |
| 4 | Pracownik (`Pracownik`) | **klasa** | Osoba obsługująca system i realizująca operacje wypożyczeń, zwrotów, uszkodzeń oraz obsługi blokad |
| 5 | Administrator (`Administrator`) | **klasa** | Zarządza konfiguracją, kontami użytkowników oraz bazą sprzętu |
| 6 | Wypożyczenie (`Wypozyczenie`) | **klasa** | Centralne pojęcie łączące klienta ze sprzętem w określonym terminie |
| 7 | Zwrot (`Zwrot`) | **klasa** | Zdarzenie/rekord oddania sprzętu z datą rejestracji i uwagami |
| 8 | Uszkodzenie (`Uszkodzenie`) | **klasa** | Opis usterki/wady stwierdzonej przy sprzęcie |
| 9 | Blokada (`Blokada`) | **klasa** | Blokada konta klienta (np. za opóźnienie zwrotu > 3 dni wg CR-02) wraz z datami, odnotowaniem i ewentualnym zdjęciem blokady |
| 10 | Rezerwacja (`Rezerwacja`) | **Won't w wersji 1** | Funkcjonalność wyłączona z zakresu pierwszej wersji systemu |
| 11 | Kaucja (`Kaucja`) | **Won't w wersji 1** | Funkcjonalność wyłączona z zakresu pierwszej wersji systemu |
| 12 | Dostępność | **atrybut** | Wynika ze statusu sprzętu oraz aktualnych wypożyczeń |
| 13 | Cena wypożyczenia | **atrybut** | Kwota przypisana do sprzętu lub oferty wypożyczenia |
| 14 | Termin wypożyczenia / Termin zwrotu | **atrybut** | Daty/okresy powiązane z wypożyczeniem |
| 15 | Historia wypożyczeń | **odrzucony** | Zestawienie zakończonych i wcześniejszych wypożyczeń, a nie osobna klasa dziedzinowa |
| 16 | Katalog sprzętu | **odrzucony** | Zbiór informacji o sprzęcie dla użytkownika, a nie osobna klasa |
| 17 | Formularz / Interfejs użytkownika | **odrzucony** | Element interfejsu (UI), nie pojęcie dziedziny |
| 18 | Baza danych / Rekord / Walidacja danych | **odrzucony** | Pojęcia techniczne i implementacyjne, nie model dziedziny |
| 19 | System płatności online | **odrzucony** | System zewnętrzny / aktor poza modelem dziedzinowym |

## Diagram klas (model dziedzinowy — zakres v1)

```mermaid
classDiagram
    direction TB

    class KategoriaSprzetu {
        +String nazwa
        +String opis
    }

    class SprzetSportowy {
        +String numerEwidencyjny
        +String nazwa
        +String opis
        +Kwota cenaWypozyczenia
        +StatusSprzetu status
        +StanTechniczny stanTechniczny
    }

    class Klient {
        +String imie
        +String nazwisko
        +String kontakt
    }

    class Pracownik {
        +String imie
        +String nazwisko
        +String login
    }

    class Administrator {
        +String imie
        +String nazwisko
        +String login
    }

    class Wypozyczenie {
        +DateTime dataRozpoczecia
        +DateTime planowanyTerminZwrotu
        +DateTime dataZwrotu
        +StatusWypozyczenia status
    }

    class Zwrot {
        +DateTime dataRejestracji
        +String uwagi
    }

    class Uszkodzenie {
        +String opis
        +DateTime dataZgloszenia
        +Boolean uznaneZaSprawne
    }

    class Blokada {
        +DateTime dataOd
        +DateTime dataDo
        +DateTime dataZdjeia
        +String powodZdjeia
    }

    class StatusSprzetu {
        <<enumeration>>
        DOSTEPNY
        WYPOZYCZONY
        USZKODZONY
        NIEDOSTEPNY
    }

    class StanTechniczny {
        <<enumeration>>
        DOBRY
        USZKODZONY
        WYMAGA_KONTROLI
    }

    class StatusWypozyczenia {
        <<enumeration>>
        AKTYWNE
        ZAKONCZONE
        PRZETERMINOWANE
    }

    KategoriaSprzetu "1" -- "0..*" SprzetSportowy : grupuje
    Klient "1" -- "0..*" Wypozyczenie : dokonuje
    SprzetSportowy "1" -- "0..*" Wypozyczenie : obejmuje
    Pracownik "1" -- "0..*" Wypozyczenie : rejestruje
    Wypozyczenie "0..1" -- "0..1" Zwrot : konczy_sie
    Pracownik "1" -- "0..*" Zwrot : przyjmuje
    SprzetSportowy "1" -- "0..*" Uszkodzenie : posiada
    Pracownik "1" -- "0..*" Uszkodzenie : odnotowuje
    Klient "1" -- "0..*" Blokada : podlega
    Wypozyczenie "0..1" -- "0..*" Blokada : powoduje
    Pracownik "0..1" -- "0..*" Blokada : zdejmuje
    Administrator "1" -- "0..*" SprzetSportowy : zarzadza
