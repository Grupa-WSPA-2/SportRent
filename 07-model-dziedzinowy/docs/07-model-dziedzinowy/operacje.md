# Lista operacji systemu (SportRent)

> **Uwaga dotycząca zakresu wersji 1 (v1):** Zgodnie z decyzją w `docs/03-wymagania.md` (część 6) operacje **OP-03**, **OP-12** oraz **OP-13** (dotyczące rezerwacji oraz płatności/kaucji) są oznaczone jako **Won't w wersji 1**. Lista uwzględnia również zmiany z **CR-01** (stan techniczny sprzętu) oraz **CR-02** / **BR-08** / **BR-09** (obsługa blokady konta przy zwrocie > 3 dni po terminie oraz zdejmowanie blokady).

| ID | Operacja | Status w v1 | Kto wywołuje | Dane wejściowe | Wynik | Błędy | PU / Wymagania / Reguły |
|---|---|---|---|---|---|---|---|
| OP-01 | `pobierzDostepnySprzet` | W zakresie v1 | Klient, Pracownik | filtr nazwy / kategorii (opcjonalnie) | lista dostępnego sprzętu i jego cen | `BLAD_POBRANIA_DANYCH` | PU-01, FR-01, FR-02, FR-04, US-01 |
| OP-02 | `pobierzSzczegolySprzetu` | W zakresie v1 | Klient, Pracownik | identyfikator/numer sprzętu | szczegółowe dane sprzętu, status oraz stan techniczny (`CR-01`) | `NIE_ZNALEZIONO_SPRZETU` | PU-01, FR-03, US-02, CR-01 |
| OP-03 | `utworzRezerwacje` | **Won't w wersji 1** | Klient *(poza zakresem v1)* | klient, sprzęt, odKiedy, doKiedy | *poza zakresem v1* | *poza zakresem v1* | PU-02, PU-03, PU-07 *(Won't w wersji 1)* |
| OP-04 | `zarejestrujWypozyczenie` | W zakresie v1 | Pracownik | klient, sprzęt, data rozpoczęcia, planowany termin zwrotu | aktywne wypożyczenie, status `WYPOZYCZONY` | `SPRZET_NIEDOSTEPNY` (BR-01, BR-06), `UZYTKOWNIK_ZABLOKOWANY` (BR-08, CR-02), `NIEPRAWIDLOWE_DANE` (BR-03, BR-04, BR-07, NFR-05) | PU-04, FR-08, FR-09, FR-10, US-06, US-07, CR-01, CR-02 |
| OP-05 | `zarejestrujZwrot` | W zakresie v1 | Pracownik | wypożyczenie, informacja o uszkodzeniu, stan techniczny (`CR-01`), opis | zamknięte wypożyczenie, zaktualizowany status i stan techniczny sprzętu | `NIEPRAWIDLOWY_STATUS_WYPOZYCZENIA`, `NIEPRAWIDLOWE_DANE` | PU-05, FR-11, FR-12, FR-13, BR-05, BR-06, BR-08, US-08..US-10, CR-01, CR-02 |
| OP-06 | `pobierzAktywneWypozyczenia` | W zakresie v1 | Pracownik | filtr (klient / nazwa sprzętu — opcjonalnie) | lista aktywnych/przeterminowanych wypożyczeń z terminami zwrotu | — | PU-04, FR-15, US-11 |
| OP-07 | `pobierzHistorieWypozyczen` | W zakresie v1 | Pracownik | filtry wyszukiwania/okresu | historia zakończonych wypożyczeń | — | FR-14 |
| OP-08 | `dodajSprzet` | W zakresie v1 | Pracownik, Administrator | dane nowego sprzętu (numer, nazwa, opis, kategoria, cena) | nowy egzemplarz sprzętu | `DUPLIKAT_NUMERU` (BR-02), `BRAK_UPRAWNIEN` (NFR-03), `BLEDNE_DANE` (NFR-05) | PU-06, FR-05, US-03 |
| OP-09 | `edytujSprzet` | W zakresie v1 | Pracownik, Administrator | sprzęt, zaktualizowane dane | zaktualizowany sprzęt | `NIE_ZNALEZIONO_SPRZETU`, `BRAK_UPRAWNIEN` (NFR-03), `BLEDNE_DANE` (NFR-05) | PU-06, FR-06, US-04 |
| OP-10 | `zmienStatusSprzetu` | W zakresie v1 | Pracownik, Administrator | sprzęt, nowy status / stan techniczny (`CR-01`) | zaktualizowany status / stan techniczny sprzętu | `NIEDOZWOLONA_ZMIANA_STATUSU` (BR-01, BR-06), `BRAK_UPRAWNIEN` (NFR-03) | PU-06, FR-07, US-05, CR-01 |
| OP-11 | `wyszukajDostępnySprzęt` | W zakresie v1 | Użytkownik | nazwa, kategoria, termin | Lista dostępnego sprzętu | `BRAK_WYNIKÓW` | PU-01 |
| OP-12 | `utwórzRezerwację` | **Won't w wersji 1** | Użytkownik *(poza zakresem v1)* | sprzęt, dataOd, dataDo | *poza zakresem v1* | *poza zakresem v1* | PU-02 *(Won't w wersji 1)* |
| OP-13 | `zarejestrujPłatność` | **Won't w wersji 1** | Użytkownik *(poza zakresem v1)* | rezerwacja, kwota, metoda | *poza zakresem v1* | *poza zakresem v1* | PU-03 *(Won't w wersji 1)* |
| OP-14 | `wydajSprzęt` | W zakresie v1 | Pracownik | użytkownik, sprzęt, terminZwrotu | Potwierdzenie wydania w punkcie wypożyczalni | `SPRZĘT_NIEDOSTĘPNY`, `UZYTKOWNIK_ZABLOKOWANY` (BR-08) | PU-04, CR-02, BR-08 |
| OP-15 | `zarejestrujZwrot` | W zakresie v1 | Pracownik | wypożyczenie, dataZwrotu, stanTechniczny (`CR-01`) | Potwierdzenie zwrotu i aktualizacja stanu sprzętu | `WYPOŻYCZENIE_NIEAKTYWNE` | PU-05, CR-01, CR-02 |
| OP-16 | `sprawdźBlokadęUżytkownika` | W zakresie v1 | System | użytkownik | Status blokady | `UŻYTKOWNIK_ZABLOKOWANY` | PU-04, CR-02, BR-08 |
| OP-17 | `nałóżBlokadę` | W zakresie v1 | System | użytkownik, wypożyczenie, dataZwrotu, terminZwrotu | Blokada na 30 dni (gdy zwrot > 3 dni po terminie) | `BLOKADA_JUŻ_AKTYWNA` | PU-05, CR-02, BR-08 |
| OP-18 | `zdejmijBlokadę` | W zakresie v1 | Pracownik / Uprawniony operator | użytkownik, uzasadnienie, dataZdjęcia | Potwierdzenie zdjęcia blokady | `BRAK_UZASADNIENIA`, `BLOKADA_NIEAKTYWNA` | CR-02, BR-09 |
| OP-19 | `pobierzHistorięWypożyczeń` | W zakresie v1 | Użytkownik, Pracownik | użytkownik | Historia wypożyczeń | `UŻYTKOWNIK_NIEZNANY` | PU-01 |

## Uwagi

Operacje opisują zachowanie systemu z perspektywy aktorów. Nazwy operacji są czasownikowe. Każda operacja powinna być powiązana z odpowiednim przypadkiem użycia, regułą biznesową oraz zakresem wersji 1.
