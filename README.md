# SportRent
## Opis projektu
SportRent to system informatyczny wspomagający zarządzanie wypożyczalnią sprzętu sportowego.

## Cel projektu
Celem systemu jest ułatwienie sprawdzania dostępności sprzętu oraz obsługi wypożyczeń i zwrotów.

## Główne funkcje
- Rejestracja i logowanie użytkowników.
- Przeglądanie dostępnego sprzętu.
- Sprawdzanie dostępności sprzętu.
- Rejestrowanie wypożyczeń i zwrotów.
- Zarządzanie informacjami o sprzęcie.
- Przeglądanie historii wypożyczeń.

## Technologie
- Frontend: HTML, CSS, JavaScript.
- Backend: Java Spring Boot.
- Baza danych: PostgreSQL.
- Kontrola wersji i współpraca: GitHub.

## Zespół
- Nazar Ostapenko (`NzDDD`) — Koordynator.
- Bohdan Poderiako (`dzxzxx`) — Baza danych / Analiza wymagań.
- Kyrylo Skliarov (`skliarovkyrylo-ops`) — Backend.
- Andriy Rushchak (`Andrusha0500`) — Frontend / UI/UX.
- Rostyslav Svistelnytskyi (`rostik88afk`) — Testowanie.

## 2. Lista przypadków użycia

| ID | Nazwa przypadku użycia | Aktor główny | Powiązane wymagania | Plik ze scenariuszem |
| :--- | :--- | :--- | :--- | :--- |
| **PU-01** | Przeglądanie katalogu i sprawdzanie dostępności sprzętu | Klient, Pracownik | FR-01–FR-03 | [scenariusze.md](docs/05-przypadki-uzycia/scenariusze.md#pu-01) |
| **PU-02** | Rezerwacja sprzętu sportowego online *(Won't w wersji 1)* | Klient | *Poza zakresem v1* | [scenariusze.md](docs/05-przypadki-uzycia/scenariusze.md#pu-02) |
| **PU-03** | Opłacenie rezerwacji i blokada kaucji *(Won't w wersji 1)* | Klient, System płatności | *Poza zakresem v1* | [scenariusze.md](docs/05-przypadki-uzycia/scenariusze.md#pu-03) |
| **PU-04** | Wydanie sprzętu w punkcie wypożyczalni | Pracownik | FR-08–FR-10, NFR-02 | [scenariusze.md](docs/05-przypadki-uzycia/scenariusze.md#pu-04) |
| **PU-05** | Zwrot sprzętu i weryfikacja stanu | Pracownik | FR-11–FR-13, CR-01, CR-02 | [scenariusze.md](docs/05-przypadki-uzycia/scenariusze.md#pu-05) |

## Spis dokumentacji
- `docs/karta-projektu.md` — karta projektu, cele, zakres i zespół.
- `docs/03-wymagania.md` — wymagania funkcjonalne (FR), niefunkcjonalne (NFR), reguły biznesowe (BR) i historyjki użytkownika.
- `docs/04-macierz-sledzenia.md` — macierz śledzenia wymagań.
- `docs/05-przypadki-uzycia/scenariusze.md` — szczegółowe scenariusze przypadków użycia.
- `docs/07-model-dziedzinowy/` — klasy, stany, sekwencje i operacje.
- `docs/08-baza-danych/` — ERD, schemat logiczny, DFD, polityka danych i bezpieczeństwo.
- `docs/09-interfejs/ekrany-kandydaci.md` — zestawienie ekranów systemu.
- `docs/Wywiad.md` oraz `docs/Pytania otwarte.md` — notatki z wywiadu i odpowiedzi klienta.
