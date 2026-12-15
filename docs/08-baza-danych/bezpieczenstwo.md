# Bezpieczeństwo systemu — SportRent

**Projekt:** System wypożyczalni sprzętu sportowego  
**Wersja:** 1.0

## 1. Cel dokumentu

Celem dokumentu jest określenie zasad kontroli dostępu do funkcjonalności systemu SportRent na podstawie ról użytkowników.

## 2. Role użytkowników

### Klient

Użytkownik korzystający z systemu w celu przeglądania sprzętu oraz informacji o wypożyczeniach.

### Pracownik

Osoba odpowiedzialna za obsługę wypożyczeń, zwrotów oraz zarządzanie sprzętem.

### Administrator

Osoba odpowiedzialna za zarządzanie kontami, rolami i uprawnieniami.

## 3. Macierz rola–operacja

| Operacja | Klient | Pracownik | Administrator |
|---|---|---|---|
| Przeglądanie dostępnego sprzętu | ✓ | ✓ | ✓ |
| Wyszukiwanie sprzętu | ✓ | ✓ | ✓ |
| Wyświetlanie szczegółów sprzętu | ✓ | ✓ | ✓ |
| Wyświetlanie ceny | ✓ | ✓ | ✓ |
| Dodawanie sprzętu | ✗ | ✓ | ✓ |
| Edycja danych sprzętu | ✗ | ✓ | ✓ |
| Zmiana statusu sprzętu | ✗ | ✓ | ✓ |
| Rejestrowanie wypożyczenia | ✗ | ✓ | ✓ |
| Rejestrowanie zwrotu | ✗ | ✓ | ✓ |
| Kontrola terminów zwrotu | Własne informacje | ✓ | ✓ |
| Rejestrowanie uszkodzeń | ✗ | ✓ | ✓ |
| Przeglądanie historii wypożyczeń | Własna historia | ✓ | ✓ |
| Zarządzanie kontami użytkowników | ✗ | ✗ | ✓ |
| Zarządzanie rolami i uprawnieniami | ✗ | ✗ | ✓ |
| Blokowanie użytkowników | ✗ | Zgodnie z uprawnieniami | ✓ |

## 4. Zasady bezpieczeństwa

### Uwierzytelnianie

System powinien umożliwiać identyfikację użytkownika przed udostępnieniem funkcji wymagających zalogowania.

### Autoryzacja

Każda operacja powinna być weryfikowana pod kątem roli i uprawnień użytkownika.

### Ochrona danych

Dane osobowe i informacje dotyczące wypożyczeń powinny być dostępne wyłącznie dla uprawnionych osób.

### Ochrona haseł

Hasła powinny być przechowywane w postaci bezpiecznych hashy z wykorzystaniem odpowiedniego algorytmu.

### Bezpieczeństwo operacji

Operacje wypożyczenia, zwrotu i aktualizacji statusu sprzętu powinny być wykonywane w sposób zapewniający spójność danych.

## 5. Podsumowanie

Macierz rola–operacja określa podstawowy model kontroli dostępu w systemie SportRent.

Uprawnienia powinny być weryfikowane po stronie backendu, a nie wyłącznie poprzez ukrywanie elementów interfejsu.

Dokument należy aktualizować wraz ze zmianami przypadków użycia oraz wymagań bezpieczeństwa.
