# Model dziedzinowy — klasy (SportRent)

## Tabela kandydatów na klasy

| Lp. | Kandydat | Decyzja | Uzasadnienie |
|---|---|---|---|
| 1 | Sprzęt sportowy (`SprzetSportowy`) | **klasa** | Kluczowe pojęcie dziedziny z atrybutami (nazwa, opis, status, cena wypożyczenia) oraz cyklem życia |
| 2 | Kategoria sprzętu (`KategoriaSprzetu`) | **klasa** | Grupuje sprzęt o podobnym przeznaczeniu |
| 3 | Klient (`Klient`) | **klasa** | Osoba korzystająca z usług wypożyczalni, powiązana z wypożyczeniem i rezerwacją |
| 4 | Pracownik (`Pracownik`) | **klasa** | Osoba obsługująca system i realizująca operacje wypożyczeń, zwrotów oraz uszkodzeń |
| 5 | Administrator (`Administrator`) | **klasa** | Zarządza konfiguracją, kontami użytkowników oraz bazą sprzętu |
| 6 | Wypożyczenie (`Wypozyczenie`) | **klasa** | Centralne pojęcie łączące klienta ze sprzętem w określonym terminie |
| 7 | Zwrot (`Zwrot`) | **klasa** | Zdarzenie/rekord oddania sprzętu z datą rejestracji i uwagami |
| 8 | Uszkodzenie (`Uszkodzenie`) | **klasa** | Opis usterki/wady stwierdzonej przy sprzęcie |
| 9 | Rezerwacja (`Rezerwacja`) | **klasa** | Zgłoszenie chęci wypożyczenia sprzętu w określonym terminie |
| 10 | Kaucja (`Kaucja`) | **klasa** | Kwota zabezpieczająca wypożyczalnię rozliczana przy wypożyczeniu lub zwrocie |
| 11 | Dostępność | **atrybut** | Wynika ze statusu sprzętu oraz aktualnych wypożyczeń |
| 12 | Cena wypożyczenia | **atrybut** | Kwota przypisana do sprzętu lub oferty wypożyczenia |
| 13 | Termin wypożyczenia / Termin zwrotu | **atrybut** | Daty/okresy powiązane z wypożyczeniem |
| 14 | Historia wypożyczeń | **odrzucony** | Zestawienie zakończonych i wcześniejszych wypożyczeń, a nie osobna klasa dziedzinowa |
| 15 | Katalog sprzętu | **odrzucony** | Zbiór informacji o sprzęcie dla użytkownika, a nie osobna klasa |
| 16 | Formularz / Interfejs użytkownika | **odrzucony** | Element interfejsu (UI), nie pojęcie dziedziny |
| 17 | Baza danych / Rekord / Walidacja danych | **odrzucony** | Pojęcia techniczne i implementacyjne, nie model dziedziny |
| 18 | System płatności online | **odrzucony** | System zewnętrzny / aktor poza modelem dziedzinowym |

## Diagram klas (model dziedzinowy)

```mermaid
classDiagram
    direction LR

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

    class Rezerwacja {
        +DateTime odKiedy
        +DateTime doKiedy
        +StatusRezerwacji status
    }

    class Kaucja {
        +Kwota kwota
        +StatusKaucji status
    }

    class StatusSprzetu {
        <<enumeration>>
        DOSTEPNY
        WYPOZYCZONY
        USZKODZONY
        NIEDOSTEPNY
    }

    class StatusWypozyczenia {
        <<enumeration>>
        AKTYWNE
        ZAKONCZONE
        PRZETERMINOWANE
    }

    class StatusRezerwacji {
        <<enumeration>>
        OCZEKUJACA
        POTWIERDZONA
        ANULOWANA
        WYGASLA
    }

    class StatusKaucji {
        <<enumeration>>
        POBRANA
        ZWROCONA
        ZATRZYMANA
    }

    KategoriaSprzetu "1" -- "0..*" SprzetSportowy : grupuje
    Klient "1" -- "0..*" Wypozyczenie : zawiera
    SprzetSportowy "1" -- "0..*" Wypozyczenie : obejmuje
    Pracownik "1" -- "0..*" Wypozyczenie : rejestruje
    Wypozyczenie "0..1" -- "0..1" Zwrot : konczy_sie
    Pracownik "1" -- "0..*" Zwrot : przyjmuje
    SprzetSportowy "1" -- "0..*" Uszkodzenie : posiada
    Pracownik "1" -- "0..*" Uszkodzenie : odnotowuje
    Klient "1" -- "0..*" Rezerwacja : sklada
    SprzetSportowy "1" -- "0..*" Rezerwacja : dotyczy
    Wypozyczenie "0..1" -- "0..1" Kaucja : zabezpiecza
    Administrator "1" -- "0..*" SprzetSportowy : zarzadza
