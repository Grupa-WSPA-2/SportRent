# Polityka danych — SportRent

**Projekt:** System wypożyczalni sprzętu sportowego  
**Wersja:** 1.0

## 1. Cel dokumentu

Celem polityki danych jest określenie zasad przechowywania, przetwarzania, ochrony i udostępniania danych w systemie SportRent.

## 2. Rodzaje danych

System SportRent przetwarza następujące kategorie danych:

### Dane użytkowników

- Imię.
- Nazwisko.
- Adres e-mail.
- Dane uwierzytelniające w postaci bezpiecznego hasha.
- Rola i status konta.

### Dane sprzętu

- Identyfikator sprzętu.
- Nazwa.
- Opis.
- Cena wypożyczenia.
- Status dostępności.
- Stan techniczny.

### Dane wypożyczeń

- Identyfikator wypożyczenia.
- Użytkownik.
- Wypożyczony sprzęt.
- Data wypożyczenia.
- Termin zwrotu.
- Data zwrotu.
- Status wypożyczenia.
- Informacje o uszkodzeniach.

## 3. Minimalizacja danych

System powinien przetwarzać wyłącznie dane niezbędne do realizacji funkcjonalności wypożyczalni.

Nie należy gromadzić dodatkowych informacji osobowych, które nie są wymagane do obsługi konta, wypożyczeń lub realizacji obowiązków systemowych.

## 4. Ochrona danych

- Hasła użytkowników muszą być przechowywane w postaci bezpiecznych hashy.
- Dostęp do danych powinien być kontrolowany na podstawie ról.
- Dane osobowe nie powinny być udostępniane osobom nieuprawnionym.
- Komunikacja z systemem powinna być zabezpieczona.
- Dostęp do operacji administracyjnych powinien być ograniczony.

## 5. Integralność danych

System powinien zapewniać:

- Unikalność identyfikatorów.
- Spójność relacji pomiędzy użytkownikami, sprzętem i wypożyczeniami.
- Kontrolę poprawności dat.
- Ochronę przed nieautoryzowaną zmianą danych.
- Spójność operacji wypożyczenia i zwrotu.

## 6. Dostęp do danych

Dostęp do danych jest określany na podstawie roli użytkownika.

Klient może przeglądać informacje publiczne o sprzęcie oraz dane dotyczące własnych wypożyczeń.

Pracownik może obsługiwać wypożyczenia, zwroty i dane sprzętu w zakresie przyznanych uprawnień.

Administrator może zarządzać kontami i uprawnieniami użytkowników.

## 7. Retencja danych

Dane powinny być przechowywane przez okres niezbędny do realizacji celów systemu oraz zgodnie z obowiązującymi wymaganiami prawnymi i zasadami organizacji.

Usuwanie lub anonimizacja danych powinny uwzględniać historię wypożyczeń oraz konieczność zachowania integralności danych.

## 8. Kopie zapasowe

Baza danych powinna być regularnie zabezpieczana poprzez tworzenie kopii zapasowych.

Kopie powinny być chronione przed nieautoryzowanym dostępem oraz okresowo sprawdzane pod kątem możliwości odtworzenia.

## 9. Incydenty bezpieczeństwa

W przypadku wykrycia nieautoryzowanego dostępu lub naruszenia danych należy:

- ograniczyć dostęp do zagrożonych zasobów;
- ustalić zakres incydentu;
- zabezpieczyć informacje potrzebne do analizy;
- podjąć działania naprawcze;
- udokumentować incydent.

## 10. Podsumowanie

Polityka danych SportRent określa podstawowe zasady ochrony, integralności i dostępności danych systemowych.

Dokument powinien być aktualizowany wraz ze zmianami wymagań, architektury i modelu danych.
