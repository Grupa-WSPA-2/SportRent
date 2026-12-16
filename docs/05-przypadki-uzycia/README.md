# Przypadki użycia (PU) — System SportRent

## 1. Diagram przypadków użycia (UML)

```mermaid
flowchart LR
    subgraph Aktorzy
        K([Klient])
        P([Pracownik wypożyczalni])
        A([Administrator])
    end

    subgraph System_SportRent [System wypożyczalni sprzętu sportowego SportRent]
        PU01((PU-01: Przeglądanie katalogu i dostępności))
        PU02((PU-02: Rezerwacja sprzętu online [Won't w wersji 1]))
        PU03((PU-03: Płatność i kaucja [Won't w wersji 1]))
        PU04((PU-04: Wydanie sprzętu klientowi))
        PU05((PU-05: Zwrot sprzętu i weryfikacja stanu))
        PU06((PU-06: Zarządzanie bazą sprzętu i cennikiem))
        PU07((PU-07: Przedłużenie rezerwacji [Won't w wersji 1]))
    end

    K --> PU01

    P --> PU04
    P --> PU05
    P --> PU06
    P --> PU01

    A --> PU06
    A --> PU01
