# Operacje systemu — SportRent

| ID | Operacja | Kto wywołuje | Dane wejściowe | Wynik | Błędy | PU |
|---|---|---|---|---|---|---|
| OP-01 | wyszukajDostępnySprzęt | Użytkownik | nazwa, kategoria, termin | Lista dostępnego sprzętu | BRAK_WYNIKÓW | PU-01 |
| OP-02 | utwórzRezerwację | Użytkownik | sprzęt, dataOd, dataDo | Potwierdzenie rezerwacji | SPRZĘT_NIEDOSTĘPNY | PU-02 |
| OP-03 | zarejestrujPłatność | Użytkownik | rezerwacja, kwota, metoda | Potwierdzenie płatności | PŁATNOŚĆ_ODRZUCONA | PU-03 |
| OP-04 | wydajSprzęt | Pracownik | użytkownik, sprzęt, terminZwrotu | Potwierdzenie wydania | SPRZĘT_NIEDOSTĘPNY | PU-04 |
| OP-05 | zarejestrujZwrot | Pracownik | wypożyczenie, dataZwrotu, stanTechniczny | Potwierdzenie zwrotu | WYPOŻYCZENIE_NIEAKTYWNE | PU-05 |
| OP-06 | sprawdźBlokadęUżytkownika | System | użytkownik | Status blokady | UŻYTKOWNIK_ZABLOKOWANY | PU-02 / PU-04 |
| OP-07 | nałóżBlokadę | System | użytkownik, dataZwrotu, terminZwrotu | Blokada na 30 dni | BLOKADA_JUŻ_AKTYWNA | PU-05 |
| OP-08 | zdejmijBlokadę | Pracownik | użytkownik, uzasadnienie | Potwierdzenie zdjęcia blokady | BRAK_UZASADNIENIA, BLOKADA_NIEAKTYWNA | Nowy PU |
| OP-09 | pobierzHistorięWypożyczeń | Użytkownik, Pracownik | użytkownik | Historia wypożyczeń | UŻYTKOWNIK_NIEZNANY | PU-01 |

## Uwagi

Operacje opisują zachowanie systemu z perspektywy aktorów. Nazwy operacji są czasownikowe. Każda operacja powinna być powiązana z odpowiednim przypadkiem użycia.
