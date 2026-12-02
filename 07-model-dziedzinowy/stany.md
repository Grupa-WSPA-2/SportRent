
# Diagram stanów — Wypożyczenie (`Wypozyczenie`)

Diagram przedstawia cykl życia obiektu **Wypożyczenie** w systemie SportRent — od momentu wydania sprzętu klientowi, przez okres trwania wypożyczenia, aż do zwrotu sprzętu i zakończenia całego procesu.

## Diagram

```mermaid
stateDiagram-v2
    direction TB

    [*] --> Aktywne : Wydanie sprzętu klientowi

    Aktywne --> OczekujeNaZwrot : Rozpoczęcie procedury zwrotu

    OczekujeNaZwrot --> WeryfikacjaStanu : Przyjęcie sprzętu przez pracownika

    WeryfikacjaStanu --> Rozliczenie : Sprzęt uszkodzony lub niekompletny
    WeryfikacjaStanu --> ZwrotKaucji : Sprzęt sprawny i kompletny

    Rozliczenie --> ZwrotKaucji : Zakończenie rozliczenia

    ZwrotKaucji --> Zakończone : Zwrot lub rozliczenie kaucji

    Zakończone --> [*]
```

## Opis stanów

1. **Aktywne** — sprzęt został wydany klientowi i wypożyczenie trwa.
2. **OczekujeNaZwrot** — klient zgłosił zwrot sprzętu.
3. **WeryfikacjaStanu** — pracownik sprawdza stan techniczny i kompletność sprzętu.
4. **Rozliczenie** — konieczne jest rozliczenie ewentualnych uszkodzeń lub brakujących elementów.
5. **ZwrotKaucji** — następuje zwrot lub odpowiednie rozliczenie kaucji.
6. **Zakończone** — wypożyczenie zostało całkowicie zakończone.


