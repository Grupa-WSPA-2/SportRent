# Diagram przepływu danych DFD — SportRent

**Projekt:** System wypożyczalni sprzętu sportowego  
**Wersja:** 1.0

## 1. Cel dokumentu

Celem dokumentu jest przedstawienie przepływu danych pomiędzy użytkownikami, systemem SportRent oraz bazą danych.

Dokument zawiera diagram kontekstowy DFD poziomu 0 oraz diagram poziomu 1.

## 2. DFD poziom 0 — diagram kontekstowy

```mermaid
flowchart LR
    K[Klient]
    P[Pracownik]
    A[Administrator]
    S((System SportRent))

    K -->|Zapytania o sprzęt| S
    S -->|Informacje o sprzęcie| K
    K -->|Dane użytkownika| S

    P -->|Operacje wypożyczenia i zwrotu| S
    S -->|Informacje o wypożyczeniach| P

    A -->|Zarządzanie użytkownikami| S
    S -->|Informacje administracyjne| A
```

## 3. Opis DFD poziomu 0

System SportRent współpracuje z trzema głównymi aktorami:

- Klient — przegląda sprzęt i korzysta z funkcjonalności systemu.
- Pracownik — obsługuje wypożyczenia, zwroty i zarządzanie sprzętem.
- Administrator — zarządza użytkownikami i uprawnieniami.

System przetwarza dane i udostępnia odpowiednie informacje zgodnie z rolą użytkownika.

## 4. DFD poziom 1

```mermaid
flowchart TB
    K[Klient]
    P[Pracownik]
    A[Administrator]

    P1((1.0 Przeglądanie sprzętu))
    P2((2.0 Obsługa wypożyczeń))
    P3((3.0 Obsługa zwrotów))
    P4((4.0 Zarządzanie sprzętem))
    P5((5.0 Zarządzanie użytkownikami))

    D1[(D1 UZYTKOWNIK)]
    D2[(D2 SPRZET)]
    D3[(D3 WYPOZYCZENIE)]

    K --> P1
    P1 <--> D2
    P1 --> K

    P --> P2
    P2 <--> D1
    P2 <--> D2
    P2 <--> D3

    P --> P3
    P3 <--> D2
    P3 <--> D3

    P --> P4
    P4 <--> D2

    A --> P5
    P5 <--> D1
```

## 5. Opis procesów

### 1.0 Przeglądanie sprzętu

System pobiera informacje o sprzęcie z bazy danych i udostępnia klientowi listę dostępnych pozycji oraz ich szczegóły.

### 2.0 Obsługa wypożyczeń

System weryfikuje użytkownika, dostępność sprzętu i możliwość dokonania wypożyczenia. Następnie zapisuje dane wypożyczenia i aktualizuje status sprzętu.

### 3.0 Obsługa zwrotów

Pracownik rejestruje zwrot sprzętu. System aktualizuje datę zwrotu, status wypożyczenia oraz dostępność sprzętu zgodnie z jego stanem technicznym.

### 4.0 Zarządzanie sprzętem

Pracownik może dodawać sprzęt, edytować informacje oraz aktualizować jego status i stan techniczny.

### 5.0 Zarządzanie użytkownikami

Administrator zarządza kontami użytkowników oraz ich uprawnieniami.

## 6. Magazyny danych

- D1 — UZYTKOWNIK
- D2 — SPRZET
- D3 — WYPOZYCZENIE

## 7. Uwagi

Diagram przedstawia logiczny przepływ danych w systemie. Szczegóły procesów powinny być zgodne z przypadkami użycia i procesami biznesowymi projektu.
