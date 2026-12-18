# Wymagania systemu SportRent

**Wersja:** 0.4

## 1. Lista potrzeb klienta

| ID | Potrzeba | Źródło |
|---|---|---|
| N-01 | Klient potrzebuje sprawdzać dostępność sprzętu sportowego. | Wywiad 1 |
| N-02 | Klient potrzebuje przeglądać informacje o sprzęcie i jego cenie. | Wywiad 1 |
| N-03 | Pracownik potrzebuje dodawać i aktualizować sprzęt. | Wywiad 1 |
| N-04 | Pracownik potrzebuje rejestrować wypożyczenia. | Wywiad 1 |
| N-05 | Pracownik potrzebuje rejestrować zwroty sprzętu. | Wywiad 1 |
| N-06 | Pracownik potrzebuje kontrolować terminy zwrotów. | Wywiad 1 |
| N-07 | Pracownik potrzebuje zapisywać informacje o uszkodzeniach sprzętu. | Wywiad 1 |
| N-08 | Pracownik potrzebuje przeglądać historię wypożyczeń. | Wywiad 1 |
| N-09 | Użytkownik potrzebuje łatwego i zrozumiałego interfejsu. | Założenie zespołu |
| N-10 | Użytkownik potrzebuje ochrony swoich danych. | Założenie zespołu |
| N-11 | Wypożyczalnia potrzebuje egzekwować zasady terminowego zwrotu sprzętu oraz kontrolować blokady użytkowników. | Założenie zespołu (CR-02; do potwierdzenia) |

## 2. Wymagania funkcjonalne (FR)

Priorytety według metody MoSCoW:

- Must – wymaganie niezbędne do działania podstawowej wersji systemu.
- Should – ważne wymaganie, ale system może działać bez niego.
- Could – dodatkowa funkcjonalność, którą można zrealizować, jeśli wystarczy czasu.
- Won't – funkcjonalność wyłączona z aktualnej wersji projektu.

| ID | Wymaganie | Potrzeba | Priorytet |
|---|---|---|---|
| FR-01 | System powinien wyświetlać listę dostępnego sprzętu sportowego. | N-01 | Must |
| FR-02 | System powinien umożliwiać wyszukiwanie sprzętu według nazwy. | N-01 | Should |
| FR-03 | System powinien wyświetlać szczegółowe informacje o wybranym sprzęcie. | N-02 | Must |
| FR-04 | System powinien wyświetlać cenę wypożyczenia, jeśli została określona. | N-02 | Should |
| FR-05 | System powinien umożliwiać pracownikowi dodawanie nowego sprzętu. | N-03 | Must |
| FR-06 | System powinien umożliwiać pracownikowi edycję danych sprzętu. | N-03 | Must |
| FR-07 | System powinien umożliwiać pracownikowi zmianę statusu sprzętu. | N-01, N-03 | Must |
| FR-08 | System powinien umożliwiać pracownikowi rejestrowanie wypożyczenia sprzętu. | N-04 | Must |
| FR-09 | System powinien zapisywać datę rozpoczęcia wypożyczenia. | N-04 | Must |
| FR-10 | System powinien zapisywać planowany termin zwrotu sprzętu. | N-06 | Must |
| FR-11 | System powinien umożliwiać pracownikowi rejestrowanie zwrotu sprzętu. | N-05 | Must |
| FR-12 | System powinien aktualizować status dostępności sprzętu po jego zwrocie. | N-01, N-05 | Must |
| FR-13 | System powinien umożliwiać pracownikowi zapisanie informacji o uszkodzeniu sprzętu. | N-07 | Must |
| FR-14 | System powinien umożliwiać przeglądanie historii wypożyczeń. | N-08 | Should |
| FR-15 | System powinien umożliwiać pracownikowi przeglądanie aktualnych wypożyczeń wraz z terminami zwrotu. | N-04, N-06 | Must |
| FR-16 | System powinien umożliwiać pracownikowi określanie i aktualizowanie stanu technicznego sprzętu oraz wyświetlać tę informację klientowi. | N-02, N-03, N-07 | Should |
| FR-17 | System musi automatycznie sprawdzić opóźnienie podczas rejestracji zwrotu sprzętu i nałożyć blokadę na 30 dni, jeśli opóźnienie przekracza 3 dni. | N-11 | Must |
| FR-18 | System musi sprawdzić, czy użytkownik posiada aktywną blokadę przed utworzeniem nowego wypożyczenia. W przypadku aktywnej blokady system odrzuca próbę wypożyczenia. | N-11 | Must |
| FR-19 | System musi umożliwić pracownikowi zdjęcie aktywnej blokady po podaniu uzasadnienia oraz zapisać dane pracownika i powód zdjęcia blokady. | N-11 | Must |


## 3. Wymagania niefunkcjonalne (NFR)

Kategorie oparte na modelu jakości ISO/IEC 25010.

| ID | Wymaganie | Potrzeba | Kategoria ISO/IEC 25010 |
|---|---|---|---|
| NFR-01 | Nowy użytkownik powinien być w stanie wykonać podstawowe czynności w systemie bez korzystania z instrukcji. | N-09 | Użyteczność (Usability) |
| NFR-02 | Wynik podstawowej operacji, takiej jak wyświetlenie listy sprzętu, powinien pojawić się w czasie nie dłuższym niż 3 sekundy w normalnych warunkach pracy. | N-09 | Efektywność działania (Performance Efficiency) |
| NFR-03 | System powinien ograniczać dostęp do funkcji pracownika osobom bez odpowiednich uprawnień. | N-10 | Bezpieczeństwo (Security) |
| NFR-04 | Dane użytkowników powinny być dostępne wyłącznie dla osób posiadających odpowiednie uprawnienia. | N-10 | Bezpieczeństwo (Security) |
| NFR-05 | System powinien sprawdzać poprawność wymaganych danych przed ich zapisaniem i informować o błędach. | N-10 | Niezawodność (Reliability) |
| NFR-06 | Interfejs powinien poprawnie wyświetlać się na ekranach komputerów i telefonów w aktualnych wersjach popularnych przeglądarek. | N-09 | Kompatybilność (Compatibility) |
| NFR-07 | Kod źródłowy i dokumentacja powinny być uporządkowane oraz podzielone na moduły, aby ułatwić dalszy rozwój systemu. | N-09 | Łatwość utrzymania (Maintainability) |
| NFR-08 | System powinien umożliwiać tworzenie kopii zapasowych danych oraz ich odtworzenie w przypadku awarii. | N-10 | Niezawodność (Reliability) |

## 4. Reguły biznesowe (BR)

Reguły biznesowe określają zasady działania wypożyczalni niezależnie od sposobu implementacji systemu.

| ID | Reguła biznesowa | Powiązane wymagania |
|---|---|---|
| BR-01 | Sprzęt, który jest już wypożyczony, nie może zostać ponownie wypożyczony. | FR-07, FR-08 |
| BR-02 | Każdy egzemplarz sprzętu musi posiadać unikalny identyfikator. | FR-05, FR-06 |
| BR-03 | Wypożyczenie sprzętu może zostać zarejestrowane wyłącznie dla istniejącego klienta. | FR-08 |
| BR-04 | Każde wypożyczenie musi posiadać datę rozpoczęcia oraz planowany termin zwrotu. | FR-09, FR-10 |
| BR-05 | Po zarejestrowaniu zwrotu system powinien zaktualizować status sprzętu. | FR-11, FR-12 |
| BR-06 | Sprzęt oznaczony jako uszkodzony lub wymagający kontroli nie może otrzymać statusu „Dostępny”, dopóki pracownik nie potwierdzi, że jest sprawny. | FR-07, FR-13, FR-16 |
| BR-07 | Każde wypożyczenie musi być powiązane z konkretnym klientem i konkretnym egzemplarzem sprzętu. | FR-08, FR-14 |
| BR-08 | Jeżeli użytkownik zwróci wypożyczony sprzęt ponad 3 dni po wyznaczonym terminie zwrotu, system nakłada na niego blokadę możliwości wypożyczania sprzętu na 30 dni. | FR-17, FR-18 |
| BR-09 | Pracownik może zdjąć aktywną blokadę użytkownika wyłącznie po podaniu uzasadnienia. System zapisuje informację o pracowniku, który zdjął blokadę, oraz uzasadnienie. | FR-19 |

## 5. Historyjki użytkownika (User Stories)

Historyjki użytkownika opisują funkcjonalności z perspektywy osób korzystających z systemu.

| ID | Historyjka | Powiązane wymaganie | Priorytet |
|---|---|---|---|
| US-01 | Jako klient chcę przeglądać listę dostępnego sprzętu, aby wiedzieć, co mogę wypożyczyć. | FR-01 | Must |
| US-02 | Jako klient chcę zobaczyć szczegóły sprzętu, aby poznać jego właściwości przed wypożyczeniem. | FR-03 | Must |
| US-03 | Jako pracownik chcę dodawać nowy sprzęt, aby aktualizować ofertę wypożyczalni. | FR-05 | Must |
| US-04 | Jako pracownik chcę edytować dane sprzętu, aby informacje w systemie były aktualne. | FR-06 | Must |
| US-05 | Jako pracownik chcę zmieniać status sprzętu, aby prawidłowo określać jego dostępność. | FR-07 | Must |
| US-06 | Jako pracownik chcę rejestrować wypożyczenie, aby system przechowywał informacje o wydanym sprzęcie. | FR-08 | Must |
| US-07 | Jako pracownik chcę zapisywać datę rozpoczęcia i planowany termin zwrotu, aby kontrolować czas wypożyczenia. | FR-09, FR-10 | Must |
| US-08 | Jako pracownik chcę rejestrować zwrot sprzętu, aby aktualizować informacje o wypożyczeniu. | FR-11 | Must |
| US-09 | Jako pracownik chcę, aby status sprzętu aktualizował się po zwrocie, aby jego dostępność była prawidłowa. | FR-12 | Must |
| US-10 | Jako pracownik chcę zapisywać informacje o uszkodzeniach, aby uszkodzony sprzęt nie był ponownie wypożyczany. | FR-13 | Must |
| US-11 | Jako pracownik chcę przeglądać aktualne wypożyczenia i terminy zwrotów, aby kontrolować wypożyczony sprzęt. | FR-15 | Must |
| US-12 | Jako pracownik chcę określać i aktualizować stan techniczny sprzętu, aby kontrolować jego sprawność i bezpieczeństwo użytkowania. | FR-16 | Should |

### 5.1. Kryteria akceptacji — Given / When / Then

Kryteria akceptacji określają warunki, które muszą zostać spełnione, aby uznać daną funkcjonalność za poprawnie działającą.

**US-01 — Przeglądanie dostępnego sprzętu**

- Given: Użytkownik otworzył listę sprzętu.
- When: System pobiera dostępne egzemplarze.
- Then: System wyświetla listę sprzętu, którego status to „Dostępny”.

**US-02 — Szczegóły sprzętu**

- Given: Użytkownik widzi listę sprzętu.
- When: Wybiera konkretny egzemplarz.
- Then: System wyświetla jego nazwę, kategorię, opis i aktualny status.

**US-03 — Dodawanie sprzętu**

- Given: Pracownik jest zalogowany i posiada odpowiednie uprawnienia.
- When: Wprowadza poprawne dane nowego sprzętu i zapisuje formularz.
- Then: System zapisuje sprzęt i nadaje mu unikalny identyfikator.

**US-04 — Edycja danych sprzętu**

- Given: Sprzęt istnieje w systemie.
- When: Uprawniony pracownik zmienia jego dane i zapisuje zmiany.
- Then: System zapisuje zaktualizowane informacje.

**US-05 — Zmiana statusu sprzętu**

- Given: Pracownik wybrał istniejący egzemplarz sprzętu.
- When: Zmienia jego status na dozwolony status.
- Then: System zapisuje nowy status i aktualizuje informację o dostępności.

**US-06 — Rejestrowanie wypożyczenia**

- Given: Klient istnieje w systemie, a wybrany sprzęt ma status „Dostępny”.
- When: Pracownik rejestruje wypożyczenie.
- Then: System zapisuje wypożyczenie i zmienia status sprzętu na „Wypożyczony”.

**US-07 — Zapisywanie dat wypożyczenia**

- Given: Pracownik rejestruje nowe wypożyczenie.
- When: Wprowadza datę rozpoczęcia i planowany termin zwrotu.
- Then: System zapisuje obie daty przy danym wypożyczeniu.

**US-08 — Rejestrowanie zwrotu**

- Given: Istnieje aktywne wypożyczenie sprzętu.
- When: Pracownik rejestruje zwrot.
- Then: System zapisuje informację o zwrocie i aktualizuje status wypożyczenia.

**US-09 — Aktualizacja dostępności po zwrocie**

- Given: Pracownik zarejestrował zwrot sprzętu, który nie jest uszkodzony.
- When: System przetwarza zwrot.
- Then: Status sprzętu zostaje zmieniony na „Dostępny”.

**US-10 — Zapisywanie uszkodzeń**

- Given: Pracownik stwierdził uszkodzenie zwróconego sprzętu.
- When: Wprowadza informację o uszkodzeniu.
- Then: System zapisuje informację, a sprzęt nie jest oznaczany jako dostępny.

**US-11 — Przegląd aktualnych wypożyczeń**

- Given: W systemie znajdują się zarejestrowane wypożyczenia.
- When: Pracownik otwiera listę aktualnych wypożyczeń.
- Then: System wyświetla aktywne wypożyczenia wraz z klientem, sprzętem i planowanym terminem zwrotu.

**US-12 — Określanie stanu technicznego sprzętu**

- Given: Pracownik wybrał istniejący egzemplarz sprzętu.
- When: Określa lub aktualizuje jego stan techniczny.
- Then: System zapisuje wybrany stan techniczny sprzętu.

- Given: Sprzęt ma stan „Uszkodzony” lub „Wymaga kontroli”.
- When: Pracownik próbuje ustawić status sprzętu jako „Dostępny”.
- Then: System nie pozwala ustawić statusu „Dostępny”, dopóki pracownik nie potwierdzi, że sprzęt jest sprawny.

**US-13 — Kontrola opóźnienia i nałożenie blokady przy zwrocie**

- Given: Istnieje aktywne wypożyczenie, a termin zwrotu minął.
- When: Pracownik rejestruje zwrot sprzętu z opóźnieniem przekraczającym 3 dni.
- Then: System rejestruje zwrot i nakłada na użytkownika blokadę możliwości wypożyczania na 30 dni.

**US-14 — Weryfikacja aktywnej blokady przed wypożyczeniem**

- Given: Użytkownik posiada aktywną blokadę.
- When: Pracownik próbuje utworzyć dla niego nowe wypożyczenie.
- Then: System odrzuca próbę utworzenia wypożyczenia i informuje o aktywnej blokadzie.

- Given: Użytkownik nie posiada aktywnej blokady.
- When: Pracownik rejestruje wypożyczenie i pozostałe warunki są spełnione.
- Then: System pozwala kontynuować rejestrację wypożyczenia.

**US-15 — Zdjęcie aktywnej blokady**

- Given: Użytkownik posiada aktywną blokadę, a pracownik jest uprawniony do jej zdjęcia.
- When: Pracownik podaje uzasadnienie i potwierdza zdjęcie blokady.
- Then: System oznacza blokadę jako zdjętą oraz zapisuje datę zdjęcia, identyfikator pracownika i uzasadnienie.

## 6. Uwagi i założenia

1. Lista potrzeb i wymagań jest wstępna i powinna zostać zweryfikowana na podstawie wywiadu z klientem oraz decyzji zespołu.
2. Reguły biznesowe BR-01–BR-07 są propozycjami zespołu i wymagają potwierdzenia. Reguły BR-08 i BR-09 dodano w ramach CR-02; również wymagają potwierdzenia przed uznaniem ich za zatwierdzone zasady klienta.
3. Wymaganie NFR-02 zawiera proponowany limit 3 sekund. Warunki testowania i obciążenie systemu powinny zostać doprecyzowane.
4. Wymagania dotyczące rezerwacji sprzętu z wyprzedzeniem, płatności, kaucji i automatycznych powiadomień nie zostały uwzględnione, ponieważ wymagają dodatkowego potwierdzenia.
5. Priorytety MoSCoW mogą zostać zmienione po konsultacji z klientem i analizie procesów AS-IS / TO-BE.
6. Kryteria Given/When/Then zostały opisane dla historyjek US-01–US-15, w tym dla historyjek Must oraz wybranych historyjek o niższym priorytecie.
7. W ramach zmiany CR-01 zaproponowano rozszerzenie wymagań o FR-16 dotyczące stanu technicznego sprzętu. Zmiana wymaga zatwierdzenia przez zespół.
8. W ramach zmiany CR-02 dodano potrzebę N-11, wymagania FR-17–FR-19, reguły BR-08–BR-09 oraz historyjki US-13–US-15. N-11 i powiązane zasady są propozycją zespołu i wymagają potwierdzenia przez klienta.

### Decyzja dotycząca zakresu wersji 1 (v1)
Na podstawie odpowiedzi klienta (`docs/Pytania otwarte.md`, pytania 5, 16, 17, 18, 19) z zakresu pierwszej wersji systemu (v1) wyłączono (**Won't w wersji 1**):
- rezerwacje online i potwierdzanie rezerwacji,
- przedłużanie czasu wypożyczenia,
- płatności online, naliczanie opłat za opóźnienie oraz obsługę kaucji.

Wersja 1 obejmuje bezpośrednią rejestrację wypożyczenia oraz zwrotu sprzętu przez pracownika w wypożyczalni.
