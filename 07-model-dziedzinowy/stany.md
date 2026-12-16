
# Diagram stanów — Wypożyczenie (`Wypozyczenie`)

> **Uwaga dotycząca zakresu wersji 1 (v1):** Zgodnie z decyzją w `docs/03-wymagania.md` (część 6) w wersji 1 nie ma kaucji, dlatego usunięto stan `ZwrotKaucji` oraz rozliczenie kaucji. Model uwzględnia również status `Przeterminowane` (zgodny z `klasy.md` oraz obsługą przekroczenia terminu zwrotu w `CR-02`).

Diagram przedstawia cykl życia obiektu **Wypożyczenie** w systemie SportRent — od momentu wydania sprzętu klientowi, przez okres trwania wypożyczenia, aż do zwrotu sprzętu i zakończenia procesu.

## Diagram

```mermaid
stateDiagram-v2
    direction TB

    [*] --> Aktywne : Wydanie sprzętu klientowi

    Aktywne --> Przeterminowane : Przekroczenie planowanego terminu zwrotu

    Aktywne --> OczekujeNaZwrot : Rozpoczęcie procedury zwrotu
    Przeterminowane --> OczekujeNaZwrot : Rozpoczęcie procedury zwrotu

    OczekujeNaZwrot --> WeryfikacjaStanu : Przyjęcie sprzętu przez pracownika

    WeryfikacjaStanu --> Rozliczenie : Sprzęt uszkodzony lub niekompletny
    WeryfikacjaStanu --> Zakończone : Sprzęt sprawny i kompletny

    Rozliczenie --> Zakończone : Zakończenie odnotowania uwag/uszkodzeń

    Zakończone --> [*]


