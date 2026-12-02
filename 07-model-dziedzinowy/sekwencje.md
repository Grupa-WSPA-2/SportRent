markdown
# Diagramy sekwencji (SportRent)

## 1. Wydanie sprzętu / rejestracja wypożyczenia (PU-04, FR-08..FR-10, BR-01..BR-07)

mermaid
sequenceDiagram
    autonumber
    actor P as Pracownik wypożyczalni
    participant UI as Aplikacja webowa
    participant API as Backend API
    participant DB as Baza danych

  P->>UI: wybiera klienta, sprzęt, termin zwrotu i klika „Zarejestruj wypożyczenie”
    UI->>API: zarejestrujWypozyczenie(klientId, numerEwidencyjny, dataStart, terminZwrotu)
    API->>DB: pobierz klienta, egzemplarz sprzętu oraz aktywne wypożyczenia
    DB-->>API: dane klienta, status sprzętu i lista wypożyczeń

  alt sprzęt niedostępny lub już wypożyczony (BR-01, BR-06)
        API-->>UI: błąd SPRZET_NIEDOSTEPNY
        UI-->>P: komunikat o braku dostępności sprzętu
    else klient nie istnieje lub brak wymaganych dat (BR-03, BR-04)
        API-->>UI: błąd NIEPRAWIDLOWE_DANE
        UI-->>P: komunikat walidacji (NFR-05)
    else dane poprawne i sprzęt dostępny
        API->>DB: utwórz Wypożyczenie (AKTYWNE) i zmień status sprzętu na WYPOZYCZONY
        DB-->>API: potwierdzenie zapisu
        API-->>UI: wypożyczenie zarejestrowane
        UI-->>P: potwierdzenie wydania sprzętu i terminu zwrotu
    end
