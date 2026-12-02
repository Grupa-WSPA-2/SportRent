```mermaid
sequenceDiagram
    actor Pracownik
    participant System as System SportRent
    participant Sprzet as SprzetSportowy
    participant Wyp as Wypozyczenie

    Pracownik->>System: rejestrujWypozyczenie(klient, sprzet, terminZwrotu)
    System->>Sprzet: sprawdzDostepnosc()
    alt sprzęt dostępny
        Sprzet-->>System: DOSTEPNY
        System->>Wyp: utworzWypozyczenie(dataWydania, terminZwrotu)
        Wyp-->>System: stan = AKTYWNE
        System->>Sprzet: zmienStatus(WYPOZYCZONY)
        System-->>Pracownik: potwierdzenie wypożyczenia
    else sprzęt niedostępny lub brak warunków
        Sprzet-->>System: WYPOZYCZONY / USZKODZONY
        System-->>Pracownik: komunikat o odmowie wypożyczenia
    end
```
