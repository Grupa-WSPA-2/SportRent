# CR-01 — Dodanie informacji o stanie technicznym sprzętu

## 1. Informacje podstawowe

- **Identyfikator:** CR-01
- **Nazwa zmiany:** Dodanie informacji o stanie technicznym sprzętu
- **Projekt:** SportRent
- **Status:** Proponowana
- **Typ zmiany:** Zmiana funkcjonalna
- **Priorytet:** Średni

## 2. Opis zmiany

Zmiana polega na rozszerzeniu informacji przechowywanych o sprzęcie sportowym o jego stan techniczny.

System powinien umożliwiać pracownikowi określenie i aktualizowanie stanu technicznego sprzętu. Klient powinien mieć możliwość sprawdzenia informacji o stanie sprzętu przed wypożyczeniem.

Przykładowe wartości stanu technicznego:
- Dobry
- Uszkodzony
- Wymaga kontroli

## 3. Powód wprowadzenia zmiany

Celem zmiany jest zwiększenie bezpieczeństwa i przejrzystości procesu wypożyczania sprzętu.

Obecne wymagania przewidują możliwość zapisywania informacji o uszkodzeniach, jednak dodatkowe określenie stanu technicznego pozwoli lepiej kontrolować sprzęt i ograniczyć ryzyko wypożyczenia uszkodzonego wyposażenia.

## 4. Analiza wpływu zmiany

### 4.1. Wpływ na wymagania

Zmiana wpływa na następujące wymagania:

- **N-02** — klient potrzebuje informacji o sprzęcie.
- **N-03** — pracownik potrzebuje możliwości zarządzania sprzętem.
- **N-07** — pracownik potrzebuje możliwości zapisywania informacji o uszkodzeniach.

Proponowane nowe wymaganie funkcjonalne:

**FR-16:** System umożliwia pracownikowi określanie i aktualizowanie stanu technicznego sprzętu oraz prezentuje tę informację klientowi.

### 4.2. Wpływ na procesy

Zmiana wpływa na procesy związane z wypożyczaniem i zwrotem sprzętu:

- **P-01 — Wypożyczenie sprzętu:** pracownik i klient mogą sprawdzić stan techniczny sprzętu przed wypożyczeniem.
- **P-02 — Zwrot sprzętu:** pracownik może zaktualizować stan techniczny po zwrocie sprzętu.

### 4.3. Wpływ na przypadki użycia

Zmiana wpływa na następujące przypadki użycia:

- **PU-01 — Przeglądanie dostępnego sprzętu:** klient widzi stan techniczny sprzętu.
- **PU-04 — Zarządzanie sprzętem:** pracownik może zmieniać stan techniczny sprzętu.
- **PU-03 — Zwrot sprzętu:** pracownik może zaktualizować stan techniczny po zwrocie.

### 4.4. Wpływ na model dziedzinowy

W modelu klas należy uwzględnić informację o stanie technicznym w klasie reprezentującej sprzęt.

Proponowany atrybut:

- `stanTechniczny`

Możliwe wartości:
- `DOBRY`
- `USZKODZONY`
- `WYMAGA_KONTROLI`

W diagramie stanów należy uwzględnić odpowiednie przejścia związane ze zmianą stanu technicznego sprzętu.

### 4.5. Wpływ na bazę danych

Tabela przechowująca informacje o sprzęcie powinna zostać rozszerzona o pole `stan_techniczny`.

Pole powinno przechowywać aktualny stan techniczny danego egzemplarza sprzętu.

## 5. Ryzyka i ograniczenia

- Konieczność aktualizacji modelu klas i diagramu stanów.
- Konieczność dostosowania struktury bazy danych.
- Możliwość nieprawidłowego określenia stanu przez pracownika.
- Konieczność uwzględnienia stanu technicznego podczas wypożyczania sprzętu.

Sprzęt oznaczony jako uszkodzony lub wymagający kontroli nie powinien być dostępny do wypożyczenia.

## 6. Kryteria akceptacji

1. Pracownik może określić stan techniczny sprzętu.
2. Pracownik może zmienić wcześniej zapisany stan techniczny.
3. System zapisuje aktualny stan techniczny sprzętu.
4. Klient może zobaczyć informację o stanie technicznym.
5. Sprzęt uszkodzony lub wymagający kontroli nie może zostać wypożyczony.
6. Zmiana jest uwzględniona w dokumentacji projektu.

## 7. Podsumowanie

Zmiana CR-01 rozszerza funkcjonalność systemu SportRent o zarządzanie stanem technicznym sprzętu. Pozwoli to poprawić kontrolę nad wyposażeniem oraz zwiększyć bezpieczeństwo procesu wypożyczania.

**Status końcowy:** Do zatwierdzenia przez zespół.
