# CR-02 — Blokada użytkownika za przetrzymanie sprzętu

**Projekt:** SportRent  
**Numer zmiany:** CR-02   

## 1. Opis zmiany

Zmiana CR-02 polega na wprowadzeniu mechanizmu blokowania użytkownika, który nie zwrócił wypożyczonego sprzętu w wyznaczonym terminie.

Celem zmiany jest zwiększenie kontroli nad wypożyczeniami oraz ograniczenie możliwości dokonywania kolejnych wypożyczeń przez użytkowników posiadających zaległy zwrot sprzętu.

## 2. Uzasadnienie zmiany

Obecna dokumentacja systemu SportRent uwzględnia kontrolowanie terminów zwrotu sprzętu, jednak nie określa mechanizmu blokowania użytkowników, którzy przekroczyli termin zwrotu.

Wprowadzenie takiego rozwiązania pozwoli ograniczyć ryzyko kolejnych wypożyczeń przez użytkowników, którzy nie zwrócili wcześniej wypożyczonego sprzętu.

## 3. Analiza wpływu

### Wymagania

- Rozszerzenie wymagań funkcjonalnych dotyczących kontroli terminów zwrotu.
- Dodanie reguły biznesowej dotyczącej blokowania użytkownika.
- Określenie warunków blokowania i odblokowywania użytkownika.

### Procesy

- Proces wypożyczenia sprzętu.
- Proces zwrotu sprzętu.
- Kontrola terminów zwrotu.

### Model dziedzinowy

- Klasa Użytkownik — uwzględnienie statusu blokady.
- Klasa Wypożyczenie — uwzględnienie terminu zwrotu.
- Relacja pomiędzy użytkownikiem a jego wypożyczeniami.

### Przypadki użycia

- Rejestrowanie wypożyczenia.
- Kontrola terminów zwrotu.
- Zarządzanie użytkownikiem.

### Macierz śledzenia wymagań

Macierz wymaga aktualizacji o nowe wymagania, reguły biznesowe oraz powiązania z procesami, przypadkami użycia, klasami i stanami.

## 4. Proponowane reguły biznesowe

- Użytkownik, który przekroczył termin zwrotu sprzętu, może zostać zablokowany.
- Zablokowany użytkownik nie może rozpocząć nowego wypożyczenia.
- Status blokady użytkownika powinien być widoczny dla pracownika.
- Odblokowanie użytkownika następuje zgodnie z zasadami ustalonymi przez administratora systemu.

## 5. Ryzyka

- Nieprawidłowe określenie warunków blokowania użytkownika.
- Brak jednoznacznych zasad odblokowania użytkownika.
- Możliwość zablokowania użytkownika mimo zwrotu sprzętu.
- Konieczność aktualizacji wielu dokumentów projektowych.

## 7. Kryteria akceptacji

- Użytkownik z przekroczonym terminem zwrotu może zostać zablokowany.
- Zablokowany użytkownik nie może rozpocząć nowego wypożyczenia.
- Pracownik może sprawdzić status blokady użytkownika.
- Możliwe jest odblokowanie użytkownika zgodnie z przyjętymi zasadami.
- Dokumentacja projektu została zaktualizowana.

## 8. Podsumowanie

Zmiana CR-02 rozszerza funkcjonalność systemu SportRent o mechanizm blokowania użytkowników za przetrzymanie sprzętu. Wpływa na wymagania funkcjonalne, reguły biznesowe, procesy wypożyczenia i zwrotu oraz model dziedzinowy systemu.

Zmiana wymaga zatwierdzenia przez zespół projektowy przed uznaniem jej za obowiązującą.
