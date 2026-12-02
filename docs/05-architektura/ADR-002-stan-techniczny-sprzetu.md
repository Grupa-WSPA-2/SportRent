# ADR-001 — Sposób przechowywania stanu technicznego sprzętu

## Status
Proponowany — do zatwierdzenia.

## Kontekst
W ramach zmiany CR-01 system SportRent zostaje rozszerzony o informację dotyczącą stanu technicznego sprzętu.

System musi umożliwiać przechowywanie i aktualizowanie informacji o stanie technicznym każdego egzemplarza sprzętu.

## Decyzja
Proponuje się przechowywanie stanu technicznego jako pola `stan_techniczny` w tabeli sprzętu.

Pole będzie przyjmowało jedną z wartości:
- DOBRY
- USZKODZONY
- WYMAGA_KONTROLI

## Uzasadnienie
Takie rozwiązanie pozwala:
- łatwo sprawdzać stan techniczny sprzętu;
- aktualizować stan przez pracownika;
- ograniczyć możliwość wypożyczenia uszkodzonego sprzętu;
- zachować spójność danych.

## Konsekwencje
- Konieczna jest aktualizacja modelu danych.
- Konieczna jest walidacja dozwolonych wartości.
- Logika wypożyczania musi uwzględniać stan techniczny.
- Interfejs użytkownika powinien prezentować stan sprzętu;

## Powiązanie
CR-01 — Dodanie informacji o stanie technicznym sprzętu.
