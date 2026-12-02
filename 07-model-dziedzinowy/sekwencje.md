
# Diagramy sekwencji (SportRent)

## 1. Wydanie sprzętu / rejestracja wypożyczenia (PU-04, FR-08..FR-10, BR-01..BR-07)

Diagram przedstawia proces wydania sprzętu klientowi i rejestracji nowego wypożyczenia w systemie SportRent.

### Diagram

```mermaid
sequenceDiagram
    actor Klient
    participant Pracownik
    participant System as System SportRent
    participant DB as Baza danych

    Klient->>Pracownik: Prośba o wypożyczenie sprzętu
    Pracownik->>System: Wybór sprzętu i wprowadzenie danych wypożyczenia
    System->>DB: Sprawdzenie dostępności sprzętu
    DB-->>System: Informacja o dostępności

    alt Sprzęt jest dostępny
        System->>System: Walidacja danych wypożyczenia
        System->>DB: Zapisanie nowego wypożyczenia
        DB-->>System: Potwierdzenie zapisu
        System->>DB: Aktualizacja statusu sprzętu
        DB-->>System: Potwierdzenie aktualizacji
        System-->>Pracownik: Potwierdzenie rejestracji wypożyczenia
        Pracownik-->>Klient: Wydanie sprzętu i potwierdzenie
    else Sprzęt jest niedostępny
        System-->>Pracownik: Informacja o braku dostępności
        Pracownik-->>Klient: Informacja o niedostępności sprzętu
    end
```

### Opis procesu

1. Klient zgłasza pracownikowi chęć wypożyczenia sprzętu.
2. Pracownik wybiera sprzęt i wprowadza dane wypożyczenia do systemu.
3. System sprawdza dostępność wybranego sprzętu w bazie danych.
4. Jeśli sprzęt jest dostępny, system przeprowadza walidację danych.
5. System zapisuje nowe wypożyczenie i aktualizuje status sprzętu.
6. Pracownik otrzymuje potwierdzenie poprawnej rejestracji.
7. Sprzęt zostaje wydany klientowi.
8. Jeśli sprzęt jest niedostępny, klient otrzymuje odpowiednią informację.

