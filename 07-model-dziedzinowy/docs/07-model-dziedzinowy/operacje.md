markdown
# Lista operacji systemu (SportRent)

| ID | Operacja | Kto wywołuje | Dane wejściowe | Wynik | Błędy | PU / Wymagania |
|---|---|---|---|---|---|---|
| OP-01 | `pobierzDostepnySprzet` | Klient, Pracownik | filtr nazwy / kategorii (opcjonalnie) | lista dostępnego sprzętu i jego cen | `BLAD_POBRANIA_DANYCH` | PU-01, FR-01, FR-02, FR-04, US-01 |
| OP-02 | `pobierzSzczegolySprzetu` | Klient, Pracownik | identyfikator/numer sprzętu | szczegółowe dane sprzętu i status | `NIE_ZNALEZIONO_SPRZETU` | PU-01, FR-03, US-02 |
| OP-03 | `utworzRezerwacje` | Klient | klient, sprzęt, odKiedy, doKiedy | utworzona rezerwacja | `TERMIN_NIEDOSTEPNY` (BR-01), `NIEPRAWIDLOWE_DANE` (NFR-05) | PU-02, PU-03, PU-07 |
| OP-04 | `zarejestrujWypozyczenie` | Pracownik | klient, sprzęt, data rozpoczęcia, planowany termin zwrotu | aktywne wypożyczenie, status `WYPOZYCZONY` | `SPRZET_NIEDOSTEPNY` (BR-01, BR-06), `NIEPRAWIDLOWE_DANE` (BR-03, BR-04, BR-07, NFR-05) | PU-04, FR-08, FR-09, FR-10, US-06, US-07 |
| OP-05 | `zarejestrujZwrot` | Pracownik | wypożyczenie, informacja o uszkodzeniu, opis | zamknięte wypożyczenie, zaktualizowany status sprzętu | `NIEPRAWIDLOWY_STATUS_WYPOZYCZENIA`, `NIEPRAWIDLOWE_DANE` | PU-05, FR-11, FR-12, FR-13, BR-05, BR-06, US-08..US-10 |
| OP-06 | `pobierzAktywneWypozyczenia` | Pracownik | filtr (klient / nazwa sprzętu — opcjonalnie) | lista aktywnych/przeterminowanych wypożyczeń z terminami zwrotu | — | PU-04, FR-15, US-11 |
| OP-07 | `pobierzHistorieWypozyczen` | Pracownik | filtry wyszukiwania/okresu | historia zakończonych wypożyczeń | — | FR-14 |
| OP-08 | `dodajSprzet` | Pracownik, Administrator | dane nowego sprzętu (numer, nazwa, opis, kategoria, cena) | nowy egzemplarz sprzętu | `DUPLIKAT_NUMERU` (BR-02), `BRAK_UPRAWNIEN` (NFR-03), `BLEDNE_DANE` (NFR-05) | PU-06, FR-05, US-03 |
| OP-09 | `edytujSprzet` | Pracownik, Administrator | sprzęt, zaktualizowane dane | zaktualizowany sprzęt | `NIE_ZNALEZIONO_SPRZETU`, `BRAK_UPRAWNIEN` (NFR-03), `BLEDNE_DANE` (NFR-05) | PU-06, FR-06, US-04 |
| OP-10 | `zmienStatusSprzetu` | Pracownik, Administrator | sprzęt, nowy status | zaktualizowany status sprzętu | `NIEDOZWOLONA_ZMIANA_STATUSU` (BR-01, BR-06), `BRAK_UPRAWNIEN` (NFR-03) | PU-06, FR-07, US-05 |
| OP-11 | `wyszukajDostępnySprzęt` | Użytkownik | nazwa, kategoria, termin | Lista dostępnego sprzętu | BRAK_WYNIKÓW | PU-01 |
| OP-12 | `utwórzRezerwację` | Użytkownik | sprzęt, dataOd, dataDo | Potwierdzenie rezerwacji | SPRZĘT_NIEDOSTĘPNY | PU-02 |
| OP-13 | `zarejestrujPłatność` | Użytkownik | rezerwacja, kwota, metoda | Potwierdzenie płatności | PŁATNOŚĆ_ODRZUCONA | PU-03 |
| OP-14 | `wydajSprzęt` | Pracownik | użytkownik, sprzęt, terminZwrotu | Potwierdzenie wydania | SPRZĘT_NIEDOSTĘPNY | PU-04 |
| OP-15 | `zarejestrujZwrot` | Pracownik | wypożyczenie, dataZwrotu, stanTechniczny | Potwierdzenie zwrotu | WYPOŻYCZENIE_NIEAKTYWNE | PU-05 |
| OP-16 | `sprawdźBlokadęUżytkownika` | System | użytkownik | Status blokady | UŻYTKOWNIK_ZABLOKOWANY | PU-02 / PU-04 |
| OP-17 | `nałóżBlokadę` | System | użytkownik, dataZwrotu, terminZwrotu | Blokada na 30 dni | BLOKADA_JUŻ_AKTYWNA | PU-05 |
| OP-18 | `zdejmijBlokadę` | Pracownik | użytkownik, uzasadnienie | Potwierdzenie zdjęcia blokady | BRAK_UZASADNIENIA, BLOKADA_NIEAKTYWNA | Nowy PU |
| OP-19 | `pobierzHistorięWypożyczeń` | Użytkownik, Pracownik | użytkownik | Historia wypożyczeń | UŻYTKOWNIK_NIEZNANY | PU-01 |

## Uwagi

Operacje opisują zachowanie systemu z perspektywy aktorów. Nazwy operacji są czasownikowe. Każda operacja powinna być powiązana z odpowiednim przypadkiem użycia.

