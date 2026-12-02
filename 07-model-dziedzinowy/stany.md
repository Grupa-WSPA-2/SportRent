```markdown
# Diagram stanów — Wypożyczenie (`Wypozyczenie`)

Kluczowym obiektem z wyraźnym cyklem życia w obsłudze wypożyczalni jest **Wypożyczenie** (od wydania sprzętu do jego zwrotu i zakończenia).

```mermaid
stateDiagram-v2
    [*] --> AKTYWNE : rejestracja wypożyczenia [sprzęt DOSTEPNY, klient istnieje]

    AKTYWNE --> PRZETERMINOWANE : upłynął planowany termin zwrotu [brak zwrotu]
    AKTYWNE --> ZAKONCZONE : rejestracja zwrotu sprzętu

    PRZETERMINOWANE --> ZAKONCZONE : rejestracja zwrotu sprzętu

    ZAKONCZONE --> [*]
