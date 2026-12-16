# Recenzja repozytorium — Grupa-WSPA-2 („SportRent”)

**Data recenzji:** 15.12.2026 · **Repozytorium:** Grupa-WSPA-2/SportRent · **Oceniany stan:** `main`, commit `70ca3ed` z 15.12.2026, godz. 12:14 · **Cel:** gotowość do zajęć 10

## 1. Zespół

| Osoba | Login GitHub | Rola w projekcie |
|---|---|---|
| Nazar Ostapenko | NzDDD | Koordynator |
| Bohdan Poderiako | dzxzxx (w karcie projektu i w commitach: Bohdan52) | Baza danych / Analiza wymagań |
| Kyrylo Skliarov | skliarovkyrylo-ops | Backend |
| Andriy Rushchak | Andrusha0500 | Frontend / UI/UX |
| Rostyslav Svistelnytskyi | rostik88afk | Testowanie |

Loginy pochodzą z `docs/karta-projektu.md`. Warto poprawić tam login Bohdan52 na dzxzxx.

## 2. Podsumowanie

Repozytorium zawiera pliki ze wszystkich obszarów potrzebnych na zajęcia 10: ERD, schemat, DFD, politykę danych, macierz rola–operacja i listę ekranów. Mocną stroną są wymagania: 19 FR, 8 NFR, 9 BR i historyjki z kryteriami Given/When/Then. Wartościowe są też odpowiedzi na 25 pytań (`docs/Pytania otwarte.md`) oraz analiza wpływu CR-02 z przypadkami granicznymi (3 i 4 dni opóźnienia).

Dokumenty z katalogu `08-baza-danych/` są pierwszą wersją i wymagają uszczegółowienia. Najważniejsza praca to uzgodnienie dokumentów między sobą. Według odpowiedzi klienta pierwsza wersja nie ma rezerwacji ani płatności online, a wymagania nie obejmują też kaucji (uwaga 4). Przypadki użycia, model klas i lista operacji je zawierają, a baza danych już nie. Zmiana CR-02 (blokada użytkownika) jest w wymaganiach i operacjach, ale nie dotarła do modelu klas i schematu. Do zrobienia są także diagramy C4, rejestr ryzyk i katalog `.github/`.

**Trzy najważniejsze kroki przed zajęciami 10:**

1. **Ustalcie zakres: czy rezerwacje, płatności i kaucja są w pierwszej wersji.** Zapiszcie decyzję i poprawcie PU-02–PU-05 i PU-07, `klasy.md`, `stany.md` oraz `operacje.md`. Bez tego nie da się ustalić listy ekranów.
2. **Wprowadźcie CR-02 do modelu danych:** tabela `BLOKADA`, reguły BR-08 i BR-09 w `schemat.md`, FR-17–FR-19 w głównej macierzy.
3. **Poprawcie listę ekranów:** identyfikatory `UI-xx`, właściwe numery PU (np. zwrot to PU-05, a nie PU-03), kolumna z danymi i ekran zdejmowania blokady.

## 3. Gotowość na zajęcia 10

| Element | Stan | Co jest | Co jeszcze do zrobienia |
|---|---|---|---|
| ERD (`docs/08-baza-danych/erd.md`) | 🟡 częściowo | Trzy encje: UZYTKOWNIK, SPRZET, WYPOZYCZENIE; klucze i związki 1:N; jedna tabela dla wszystkich ról z kolumną `rola`. | Model klas ma 10 klas. Brakuje tabeli albo uzasadnienia dla: KategoriaSprzetu, Zwrot, Uszkodzenie, Rezerwacja, Kaucja. Kategorii wymaga klient (odpowiedzi 2 i 24) oraz US-02. Nie zapisujecie, który pracownik zarejestrował wypożyczenie i przyjął zwrot, choć `klasy.md` ma takie związki. Brakuje danych blokady z CR-02. |
| Schemat logiczny (`schemat.md`) | 🟡 częściowo | Wszystkie trzy tabele z typami, PK, FK, NULL/NOT NULL i tabela BR-01–BR-07 → implementacja. | Wypiszcie dozwolone wartości w `CHECK` dla `rola`, obu kolumn `status` (użytkownik, sprzęt), statusu wypożyczenia i `stan_techniczny`; dziś jest tylko „określony zbiór wartości”. Dodajcie BR-08 i BR-09. Przy BR-01 i BR-06 podajcie konkretne ograniczenie (propozycje pod tabelą). Dopiszcie sekcję o 3NF: odstępstwa albo zdanie, że ich nie ma. |
| DFD poziom 0 i 1 (`dfd.md`) | 🟡 częściowo | Poziom 0 z jednym procesem i trzema terminatorami; poziom 1 z pięcioma procesami i magazynami zgodnymi z tabelami. Nie ma przepływów z magazynu prosto do terminatora. | Na poziomie 1 **żaden przepływ nie ma nazwy**. Poziomy nie są zbilansowane: „Informacje o wypożyczeniach” (do Pracownika) i „Informacje administracyjne” (do Administratora) są tylko na poziomie 0, a „Dane użytkownika” od Klienta nie trafiają do żadnego procesu. „Zarządzanie użytkownikami” i „Operacje wypożyczenia i zwrotu” to czynności; zamieńcie je na dane, np. „dane konta”, „dane wypożyczenia”. Proces 3.0 potrzebuje zapisu blokady, a historia wypożyczeń (FR-14) nie ma procesu. |
| Polityka danych (`polityka-danych.md`) | 🟡 częściowo | Kategorie danych z polami, minimalizacja, dostęp według ról, ogólne zasady kopii i postępowanie przy incydencie. | Retencja: „okres niezbędny” zamieńcie na konkretne czasy dla każdej kategorii. Podajcie cel z ID wymagania, częstotliwość kopii (NFR-08), audyt zmian (kto i kiedy), zasadę anonimizacji kont oraz algorytm haseł: Argon2id albo bcrypt. Dodajcie powód zdjęcia blokady jako nową daną. |
| Macierz rola–operacja (`bezpieczenstwo.md`, część 3) | 🟡 częściowo | 15 czynności × 3 role; zakres „własne” przy terminach i historii. | Użyjcie ID z `operacje.md`. Brakuje rezerwacji i płatności (OP-03, OP-12, OP-13; jeśli zostają), sprawdzenia i nałożenia blokady (OP-16, OP-17) oraz jej zdjęcia (OP-18). Dodajcie kolumnę „System”. Wpis „Zgodnie z uprawnieniami” przy Pracowniku zamieńcie na jednoznaczny zakres: BR-09 pozwala mu zdjąć blokadę po podaniu uzasadnienia. |
| Kolumna „Tabela / ograniczenie” (`04-macierz-sledzenia.md`) | 🟡 częściowo | Osobna tabela dla FR-01–FR-17 z nazwami kolumn zgodnymi ze schematem. | Przenieście ją jako kolumnę do głównej macierzy, żeby cały łańcuch był w jednym wierszu. Dodajcie FR-18 i FR-19 oraz wskazanie ograniczenia dla każdej BR. |
| Zmiana CR w modelu danych | 🟡 częściowo | CR-01: kolumna `stan_techniczny`. CR-02: tylko wzmianka o statusie konta i BR-08 jako „proponowana reguła”. | CR-01: wartości DOBRY, USZKODZONY, WYMAGA_KONTROLI w `CHECK`. CR-02: miejsce na początek i koniec blokady, powód zdjęcia i pracownika (FR-19). Sam `status` konta tego nie pomieści. |
| PR z rozwiązanym konfliktem | 🟡 częściowo | W PR #29 jest scalenie `main` do gałęzi (`624d839`, 2.12.2026) z rozwiązanym konfliktem w macierzy. | PR nadal jest otwarty, bez recenzji i bez komentarza, która wersja została. W rozwiązaniu wypadła część „Powiązanie zmiany CR-01”, więc **nie scalajcie go w obecnej postaci**. Wykonajcie ćwiczenie na bieżącym pliku, opiszcie wybór i scalcie po zatwierdzeniu innej osoby. |
| Kandydaci na ekrany (`docs/09-interfejs/ekrany-kandydaci.md`) | 🟡 częściowo | 13 ekranów z rolą i krótkim opisem ośmiu z nich. | ID `UI-xx` zamiast `E-xx`. Poprawcie PU: E-06 (zwrot) → PU-05; E-07–E-09 (sprzęt) → PU-06; E-05 (wypożyczenie) → PU-04. Dodajcie kolumnę „dane” z kolumnami tabel i krok scenariusza. E-10–E-13 nie mają PU ani FR. Brakuje listy aktywnych wypożyczeń z terminami (FR-15) oraz zdejmowania blokady (FR-19). |

Propozycje do schematu (do sprawdzenia i omówienia przez zespół):

- **BR-01:** `CREATE UNIQUE INDEX ... ON WYPOZYCZENIE (id_sprzetu) WHERE data_zwrotu IS NULL`. Baza nie dopuści wtedy dwóch otwartych wypożyczeń tego samego egzemplarza, także przy równoczesnych żądaniach.
- **BR-06:** `CHECK (status <> 'DOSTEPNY' OR stan_techniczny = 'DOBRY')`.
- **BR-08 i BR-09:** tabela `BLOKADA` z polami: `id_blokady`, `id_uzytkownika` (FK), `id_wypozyczenia` (FK), `data_od`, `data_do`, `data_zdjecia`, `zdjeta_przez` (FK), `powod_zdjecia`. Dodatkowe ograniczenie: gdy `data_zdjecia` jest wypełniona, `zdjeta_przez` i `powod_zdjecia` też muszą być wypełnione.

## 4. Wymagania ze spotkania na spotkanie

### Zajęcia 1 — karta projektu

| Wymaganie | Stan | Uwagi i wskazówki |
|---|---|---|
| Problem, cel, użytkownicy, interesariusze | ✅ | `docs/karta-projektu.md`, części 2–6. |
| Zakres IN i OUT, główne funkcje | ✅ | Są obie listy. Usuwanie sprzętu, rejestracja i logowanie są w zakresie IN, ale nie mają swoich FR (zob. część 5). |
| Role w zespole | ✅ | Pięć osób z rolami i loginami. |
| Porządek w pliku | 🟡 | Za częścią 13 powtarzają się części 6–13 w starszej postaci. Usuńcie powtórzenie. |

### Zajęcia 2 — repozytorium, kontekst, ADR-001

| Wymaganie | Stan | Uwagi i wskazówki |
|---|---|---|
| README: nazwa, opis, zespół, role | 🟡 | Podstawy są. Tabela PU używa nieistniejących oznaczeń WF-01–WF-09 i WNF-02 oraz odnośników `./scenariusze.md`, które z katalogu głównego nie działają. Wstawcie FR/NFR i ścieżkę `docs/05-przypadki-uzycia/scenariusze.md`. Dodajcie spis dokumentów. |
| Struktura `docs/` | 🟡 | Jest, ale część plików leży poza nią (zob. „Porządkowe” w części 6). |
| Diagram kontekstu | 🟡 | Jest tylko w `docs/diagram-kontekstu.zip` (obraz PNG). Pokazuje Klienta, SportRent i Pracownika, strzałki nie mają opisów, a Administratora nie ma. Wstawcie diagram wprost do dokumentu, żeby był widoczny na GitHubie. |
| ADR-001: narzędzia | 🟡 | Są decyzja, uzasadnienie i konsekwencje. Do uzupełnienia: rozważane opcje oraz narzędzie do projektowania interfejsu (Penpot, Figma, Balsamiq lub draw.io). Będzie potrzebne na zajęciach 10. |
| Commit każdej osoby | ✅ | Każdy członek zespołu ma commity na `main`. |
| Tablica zadań | — | Nie była sprawdzana. |

### Zajęcia 3 — słownik, wywiad, potrzeby

| Wymaganie | Stan | Uwagi i wskazówki |
|---|---|---|
| Słownik ≥ 20 terminów | ✅ | 28 terminów, synonimy, źródła i sekcja homonimów. Brakuje pojęć „stan techniczny”, „egzemplarz” i „blokada”. |
| ≥ 15 pytań do klienta | ✅ | 25 pytań z odpowiedziami w `docs/Pytania otwarte.md`. |
| Notatka z wywiadu | 🟡 | `docs/Wywiad.md` jest szkieletem: data i 15 odpowiedzi „do uzupełnienia”, a cytaty opisano jako przykłady do zastąpienia. Przenieście ustalenia z `Pytania otwarte.md`, podajcie datę i ich pochodzenie oraz co najmniej 3 rzeczywiste cytaty. |
| Potrzeby N-xx | 🟡 | Są dwie różne listy z tymi samymi numerami: `docs/Potrzeby.md` i część 1 w `03-wymagania.md`. Przykład: N-03 to raz ochrona przed podwójnym wypożyczeniem, a raz dodawanie sprzętu. Zostawcie jedną listę. |
| ≥ 3 Issues `pytanie-do-klienta` | ⬜ | Nie ma takiej etykiety ani takich Issues. Dobrymi kandydatami są dwa pytania z analizy CR-02 (część 4) i pytanie o kaucję. |
| Zadanie = Issue z właścicielem | 🟡 | 26 Issues, właściciela mają 4 (#18–#21). 20 jest otwartych, także te, których praca jest już wykonana (np. #1, #3). |

### Zajęcia 4 — wymagania

| Wymaganie | Stan | Uwagi i wskazówki |
|---|---|---|
| ≥ 15 FR ze źródłem i MoSCoW | 🟡 | 19 FR z priorytetami. FR-17–FR-19 nie mają źródła N-xx. |
| ≥ 8 NFR, ISO/IEC 25010, mierzalne | 🟡 | Jest 8, ale liczbową miarę ma tylko NFR-02 (3 s). Uzupełnijcie np. NFR-01 (czas wykonania zadania przez nową osobę) i NFR-08 (częstotliwość kopii, czas odtworzenia). NFR-06 ma inną kategorię w wymaganiach (Kompatybilność) i w macierzy (Elastyczność). |
| ≥ 5 BR | ✅ | BR-01–BR-09. W wierszach BR-08 i BR-09 brakuje kolumny powiązanych wymagań. |
| Historyjki z GWT dla Must | 🟡 | US-01–US-12 mają kryteria, w tym sytuację wyjątkową (US-10, US-12). FR-17–FR-19 są Must i nie mają historyjek. Scenariusze testów z analizy CR-02 (część 6) dają się łatwo zamienić na GWT. |
| Macierz śledzenia | 🟡 | `docs/04-macierz-sledzenia.md` obejmuje FR-01–FR-16. |
| Praca przez PR z zatwierdzeniem | ⬜ | 14 PR: 5 scalonych, 9 otwartych. Żaden nie ma zatwierdzenia innej osoby. Niemal cała treść trafiła wprost na `main`. |
| Ochrona `main` | ⬜ | Repozytorium jest publiczne, a gałąź `main` nie jest chroniona. Włączcie wymóg PR i jednego zatwierdzenia. |

### Zajęcia 5 — procesy

| Wymaganie | Stan | Uwagi i wskazówki |
|---|---|---|
| 1 AS-IS i 2–3 TO-BE | ✅ | P-00, P-01 i P-02. Macierz używa też P-03 (zarządzanie sprzętem), ale ten proces nie ma opisu ani diagramu. |
| Główny proces w BPMN: źródło i eksport | 🟡 | Eksporty SVG są i pokazują tory, zadania, bramki i zdarzenia. Pliki `.bpmn` (P-00, P-01, P-02) zawierają **tylko pusty element `process`**, po 195 bajtów, więc nie da się z nich edytować diagramu. Opis mówi „wykonano w bpmn.io”: dodajcie właściwe pliki źródłowe. |
| Numerowane kroki, wyjątki, tory = role | 🟡 | Opisy są dobre. P-01: 9 kroków i 3 wyjątki; P-02: 6 kroków i 2 wyjątki. Na obrazach trzeba poprawić tory w P-00 oraz połączenia w P-01 i P-02 (część 5, uwagi po obejrzeniu diagramów). Do dodania blokada z CR-02. |
| Kolumna „Proces” w macierzy | ✅ | Jest; wskazujcie numer kroku, np. P-01.8. |
| Etykiety, kamienie M1–M3, przypisania | 🟡 | Są M1 i M2 bez terminów oraz etykiety. Dodajcie M3, terminy i właścicieli. |

### Zajęcia 6 — architektura

| Wymaganie | Stan | Uwagi i wskazówki |
|---|---|---|
| C4 L1 i L2 | ⬜ | Nie ma diagramów C4. Na L2 pokażcie frontend, backend Spring Boot i PostgreSQL z protokołami. |
| Wpływ NFR na architekturę (≥ 4) | ⬜ | Do zrobienia tabela NFR → decyzja. Dobry początek: NFR-02, NFR-03, NFR-04, NFR-08. |
| Make-or-buy (≥ 4 obszary) | ✅ | `05-architektura/make-or-buy.md`, 9 obszarów. |
| ADR-002 i ADR make-or-buy | 🟡 | Jest ADR-002 o stanie technicznym, ale ma nagłówek „ADR-001”, status „Proponowany” i nie opisuje opcji. ADR dla make-or-buy do napisania. |
| Rejestr ryzyk ≥ 6 | ⬜ | Są tylko 3 wstępne ryzyka w karcie. Dodajcie plik z prawdopodobieństwem, skutkiem, reakcją i właścicielem; wykorzystajcie ryzyka z analiz CR-01 i CR-02. |
| Szablony `.github/` | ⬜ | Katalogu nie ma. Dodajcie szablon PR i Issue. |

### Zajęcia 7 — przypadki użycia i M1

| Wymaganie | Stan | Uwagi i wskazówki |
|---|---|---|
| Tag `v0.5` i Release | ✅ | Tag wskazuje `588b862` z 25.11.2026, wydanie opublikowano tego samego dnia. Tytuł warto zmienić na „M1 — specyfikacja wymagań”. |
| Diagram PU: źródło i eksport | 🟡 | Źródło Mermaid z 7 PU jest w `docs/05-przypadki-uzycia/README.md`. Brakuje eksportu i zamknięcia bloku kodu. PU-06 ma połączony tylko Administrator, choć sprzętem według FR-05–FR-07 zarządza pracownik. |
| Tabela historyjka → PU | 🟡 | Powiązanie widać pośrednio w macierzy; przydatna osobna tabela. |
| 3–5 scenariuszy szczegółowych | 🟡 | 5 scenariuszy z warunkami, przebiegiem głównym i alternatywami. Brakuje powiązań z BR, osobnych wyjątków i otwartych kwestii. PU-06 nie ma scenariusza, a dotyczy wymagań Must. |
| Kolumna „PU” w macierzy | ✅ | Jest dla FR-01–FR-16. |
| Issues `M1-poprawka` | 🟡 | Są trzy Issues poprawkowe (#23–#25), bez tej etykiety i bez właścicieli. Utworzono je i zamknięto w ciągu tej samej minuty. Opis #24 mówi o uzupełnieniu słownika, a po 3.11 w historii nie ma zmiany treści tego pliku. Sprawdźcie i dopiszcie odnośnik do commitu. |

### Zajęcia 8 — model dziedzinowy i CR

| Wymaganie | Stan | Uwagi i wskazówki |
|---|---|---|
| Klasy | 🟡 | 18 kandydatów, krotności, nazwane asocjacje, brak kluczy. Brakuje atrybutu stanu technicznego (CR-01) i klasy Blokada (CR-02). Asocjacja „Klient zawiera Wypożyczenie” brzmiałaby lepiej jako „dokonuje”. |
| Stany | 🟡 | Jest diagram i opis 6 stanów, ale różnią się od `StatusWypozyczenia` w `klasy.md`. Nie ma stanu „Przeterminowane” ani zapisu decyzji projektowej. W commicie `9cf1129` była tabela przejść zgodna z `klasy.md`, z wyzwalaczami i decyzją. Usunięto ją w `27b9f64`; **warto ją przywrócić**. |
| 2 sekwencje z `alt`, różne role | 🟡 | Jest jedna: wydanie sprzętu (PU-04), z `alt`. Drugą może być zwrot z nałożeniem blokady albo zdjęcie blokady przez pracownika. |
| Operacje | 🟡 | 19 operacji z wejściem, wynikiem i błędami. Pięć się powtarza: OP-01/OP-11, OP-03/OP-12, OP-04/OP-14, OP-05/OP-15, OP-07/OP-19. |
| CR: Issue, analiza, decyzja | 🟡 | Issues #36 (CR-01) i #39 (CR-02) mają etykietę `zmiana`. Obie zmiany czekają na decyzję: CR-01 ma status „Do zatwierdzenia”, w CR-02 część „Decyzja” jest do uzupełnienia. |
| Zmiana widoczna spójnie w dokumentach | 🟡 | CR-01: wymagania, macierz i schemat. CR-02: wymagania i operacje. W słowniku, procesach, scenariuszach PU oraz diagramach klas i stanów nie ma żadnej z nich. |
| `CHANGELOG.md` | 🟡 | Jest w `docs/`, z jednym wpisem 0.6.0 o CR-01. Dopiszcie CR-02, wydanie v0.5 i prace z zajęć 9. |
| Kolumna „Klasa / stan” | 🟡 | Jest dla FR-01–FR-16. Stan „Zwrócone” nie występuje w modelu. |

### Zajęcia 9 — model danych

Zob. część 3.

## 5. Spójność dokumentacji

**Sprawdzone łańcuchy**

| Wymaganie | Przebieg łańcucha | Wynik |
|---|---|---|
| FR-08 rejestracja wypożyczenia | US-06 → P-01.7–P-01.8 → PU-02, PU-04 → Wypożyczenie / Aktywne → `WYPOZYCZENIE` (FK) | US, proces i tabela pasują do siebie. PU-04 wymaga jednak rezerwacji „Potwierdzona”, której nie ma w FR ani w bazie. |
| FR-11, FR-12 zwrot | US-08, US-09 → P-02.5–P-02.6 → PU-05 → „Zwrócone” → `data_zwrotu`, status | Macierz mówi „Zwrócone”, `klasy.md` „ZAKONCZONE”, `stany.md` „Zakończone”, a PU-05 zmienia status rezerwacji, nie wypożyczenia. |
| FR-16 stan techniczny (CR-01) | US-12 → P-01, P-02, P-03 → PU-01, PU-05, PU-06 → Sprzęt → `stan_techniczny` | Początek i koniec są. Żaden krok procesu nie wskazuje FR-16, scenariusze o nim nie mówią, a klasa nie ma tego atrybutu. |
| FR-17–FR-19 blokada (CR-02) | brak N i US → brak w P-01/P-02 → w `operacje.md` OP-16–OP-18 → brak klasy → tylko status konta | Łańcuch do zbudowania. Macierz zapowiada dodanie FR-17 „dopiero po zatwierdzeniu”, a w wymaganiach FR-17–FR-19 są już Must. |

**Rozbieżności i propozycje poprawek**

1. **Zakres pierwszej wersji.** Odpowiedzi 5, 16, 17, 18 i 19 oraz uwaga 4 w `03-wymagania.md` mówią: bez rezerwacji, przedłużania, płatności online i opłat za opóźnienie. Tymczasem PU-02, PU-03, PU-07, scenariusz 3a w PU-05, klasy Rezerwacja i Kaucja, stan ZwrotKaucji oraz OP-03, OP-12 i OP-13 zakładają te funkcje. Najprostsze rozwiązanie: oznaczyć je „Won't w wersji 1”, a PU-04 i PU-05 oprzeć na wypożyczeniu. Jeśli zakres ma być szerszy, potrzebne są nowe FR, potwierdzenie klienta i tabele.
2. **Funkcje bez wymagań.** Usuwanie sprzętu (karta, odpowiedź 9), rejestracja i logowanie (karta, odpowiedź 6), zarządzanie kontami i ich blokowanie przez administratora (odpowiedź 23) nie mają FR. Z tego powodu ekrany E-10–E-13 nie mają źródła.
3. **Numery FR w Issues.** #15 nazywa FR-08 edycją sprzętu, #16 nazywa FR-09 usuwaniem, a #17 nazywa FR-10 rejestrowaniem wypożyczenia. W `03-wymagania.md` to odpowiednio: rejestrowanie wypożyczenia, data rozpoczęcia i termin zwrotu. FR-04 ma priorytet Must w #11, a Should w wymaganiach.
4. **Numery PU w CR-01.** Analiza podaje PU-03 jako zwrot i PU-04 jako zarządzanie sprzętem. Powinno być PU-05 i PU-06. Tę samą numerację ma lista ekranów.
5. **Dwa pojęcia uszkodzenia.** Status sprzętu ma wartość USZKODZONY i stan techniczny też. PU-04 i PU-05 dodają „W serwisie” i „Do naprawy”. Rozdzielcie je: status mówi o dostępności, a stan techniczny o sprawności. W słowniku „stan sprzętu” jest dziś synonimem statusu.
6. **Dwie różne wersje CR-02.** W `docs/spotkania/` blokada powstaje przy zwrocie ponad 3 dni po terminie i trwa 30 dni, zgodnie z Issue #39 i BR-08. Analiza w otwartym PR #40 opisuje blokadę za sam brak zwrotu, bez progu 3 dni i bez 30 dni. Zostawcie pierwszą.
7. **Role w operacjach i macierzy.** `operacje.md` pozwala rejestrować wypożyczenie i zwrot (OP-04, OP-05) tylko pracownikowi, a macierz rola–operacja także administratorowi. W OP-11–OP-13 jest rola „Użytkownik”, której nie ma wśród ról systemu.

### Uwagi po obejrzeniu diagramów

DFD, ERD, stany, sekwencja i P-00 w wersji Mermaid wyświetlają się poprawnie. Diagramy procesów mają czytelny układ torów, ale część linii trzeba poprowadzić od nowa:

1. **P-00.** „Wypisz umowę i pobierz opłatę” oraz „Zapisz wypożyczenie i wydaj sprzęt” leżą w torze Klient, a wykonuje je pracownik. W wersji Mermaid w pliku `.md` tory są poprawne, więc może ona być wzorem do nowego eksportu.
2. **P-01:**
   - „Odrzuć zapis i poinformuj pracownika” prowadzi do „Wydaj sprzęt klientowi”, jakby odmowa kończyła się wydaniem; powinno prowadzić do ponownego wyboru albo do osobnego końca;
   - bramki nie mają pytań, a bramka w torze pracownika ma tylko jedno wyjście;
   - linie przechodzą przez pola „Uwierzytelnij się”, „Wybierz klienta” i „Sprawdź dostępność”.
3. **P-02:**
   - „Sprawdź termin planowanego zwrotu” nie ma wejścia, a „Wyświetl dane wypożyczenia” nie ma wyjścia, więc proces jest przerwany;
   - strzałka „TAK — po terminie” nie dochodzi do pola;
   - pola „Ustaw status…” wystają poza tor i przecina je linia.
4. **Diagram PU.** Linie od aktorów przechodzą za kołami PU-03–PU-06, więc nie widać, kto z czym się łączy. Pomogą niższe kształty `([ ])` zamiast `(( ))` i ustawienie aktorów po dwóch stronach systemu.
5. **`klasy.md`.** Asocjacja Pracownik–Wypożyczenie przechodzi za klasą SprzetSportowy, która zasłania część podpisu. Zmienić kolejność klas lub kierunek diagramu.

Najłatwiej narysować P-01 i P-02 ponownie w bpmn.io. Powstaną wtedy także brakujące pliki źródłowe `.bpmn`.

## 6. Co jeszcze jest do zrobienia

**Przed zajęciami 10**

- [ ] Zapisać decyzję o rezerwacjach, płatnościach i kaucji (`03-wymagania.md`, część 6), żeby lista ekranów miała stały zakres.
- [ ] Zatwierdzić CR-01 i CR-02, wpisać datę i decyzję w analizach. Pytania o początek 30 dni i o osoby już przetrzymujące sprzęt zapisać jako Issues do klienta.
- [ ] Dodać dane blokady do `erd.md` i `schemat.md` oraz BR-08 i BR-09 do tabeli reguł.
- [ ] Wypisać wartości `CHECK` dla ról, statusów i stanu technicznego, zgodne z `klasy.md`.
- [ ] Dodać kategorię sprzętu i pracownika obsługującego wypożyczenie albo uzasadnić ich brak.
- [ ] Poprawić `ekrany-kandydaci.md`: `UI-xx`, numery PU, krok scenariusza, dane, ekran aktywnych wypożyczeń i zdjęcia blokady.
- [ ] Uzupełnić macierz rola–operacja o ID operacji, kolumnę „System” i uprawnienie do zdjęcia blokady.
- [ ] Wybrać narzędzie do interfejsu i dopisać je do ADR-001.

**Do przeglądu M2 (tag v0.8 przed zajęciami 11)**

- [ ] `dfd.md`: nazwać przepływy na poziomie 1 i zbilansować je z poziomem 0.
- [ ] `polityka-danych.md`: czasy przechowywania, cele, kopie, audyt, anonimizacja, algorytm haseł.
- [ ] `schemat.md`: część o 3NF i ochrona BR-01 przed równoczesnymi żądaniami.
- [ ] Jedna macierz śledzenia FR-01–FR-19 z kolumną „Tabela / ograniczenie”; potem kolumna „Ekran”.
- [ ] Potrzeba (N-xx) i historyjki z GWT dla FR-17–FR-19; FR dla logowania, rejestracji, usuwania sprzętu i zarządzania kontami.
- [ ] CR-01 i CR-02 w słowniku, P-01, P-02, scenariuszach PU, klasach i stanach, żeby zmiana była widoczna w całym projekcie.
- [ ] `stany.md`: przywrócić tabelę przejść i decyzję projektową, uzgodnić nazwy stanów.
- [ ] Druga sekwencja, np. zwrot z nałożeniem blokady.
- [ ] Usunąć powtórzone operacje i zachować stałe ID.
- [ ] Scenariusz PU-06; w pozostałych scenariuszach BR, wyjątki i otwarte kwestie. Tabela historyjka → PU oraz eksport diagramu PU.
- [ ] C4 L1 i L2 oraz tabela wpływu co najmniej 4 NFR na architekturę.
- [ ] Rejestr co najmniej 6 ryzyk; ADR dla make-or-buy; opcje i statusy w ADR-001 i ADR-002.
- [ ] Prawdziwe pliki źródłowe `.bpmn` dla P-00–P-02; opis i diagram P-03 (Issue #21 jest zamknięte, a w repozytorium nie ma tego procesu).
- [ ] Nowe eksporty P-00–P-02: zadania pracownika we właściwym torze, droga po odmowie w P-01, ciągły przebieg w torze systemu w P-02.
- [ ] Układ diagramu PU i diagramu klas, tak aby linie nie przechodziły za innymi elementami.
- [ ] Miary liczbowe dla NFR.
- [ ] Ochrona `main`, szablony w `.github/` i zatwierdzenie innej osoby w każdym PR.
- [ ] Scalony PR z opisanym rozwiązaniem konfliktu.

**Porządkowe**

- [ ] Przenieść `07-model-dziedzinowy/` do `docs/`, a `operacje.md` z zagnieżdżonego `07-model-dziedzinowy/docs/07-model-dziedzinowy/` obok `klasy.md`. Poprawić odnośniki.
- [ ] CR-02: przenieść `docs/spotkania/CR-02-analiza-wplywu.md` do `docs/06-zmiany/` i usunąć pusty `docs/CR-02-analiza-wplywu.md`.
- [ ] Ujednolicić numerację katalogów: dwa razy występuje „05”, dwa razy „04” i dwa razy „03”. `bezpieczenstwo.md` pasuje do katalogu architektury; obecne miejsce nie jest brakiem.
- [ ] Przejrzeć 9 otwartych PR (gałęzie w tabeli poniżej). #27, #30, #32, #33, #35 i #38 zawierają tylko znaki interpunkcyjne lub puste wiersze, można je zamknąć bez scalania. Z #26 warto wybrać listę problemów AS-IS, #40 zamknąć z odnośnikiem do wybranej analizy.
- [ ] Sprawdzić `Closes #n`. PR #26 (AS-IS) wskazuje #19 zamiast #18, PR #27 (wypożyczenie) wskazuje #20 zamiast #19, a PR #28 (zwrot) wskazuje #21 zamiast #20.
- [ ] Przypisać Issues do osób i kamieni; zamknąć wykonane.
- [ ] Wywiad, jedna lista potrzeb, powtórzenia w karcie projektu, tabela PU w README, rozpakowany diagram kontekstu.
- [ ] Drobiazgi: słowo „markdown” na początku `operacje.md`, litery cyrylicy w słowie „dostępnym” w `erd.md`, niezamknięte bloki Mermaid w `P-00-wypozyczenie-as-is.md` i `05-przypadki-uzycia/README.md`.

### Gałęzie poza `main`

Stan z 15.12.2026. Tabela obejmuje gałęzie z commitami, których nie ma w historii `main`. Zawartość porównano z `main` plik po pliku. Takich gałęzi jest 10.

| Gałąź | Ostatni commit | Co zawiera | Zalecenie |
|---|---|---|---|
| `docs/as-is-process` (PR #26) | 2.12 | Opis AS-IS w `docs/05-as-is.md` z tabelą problemów i skutków oraz starsze wymagania i macierz. Scalenie daje konflikty | Przenieść tabelę problemów do P-00, potem zamknąć PR i usunąć gałąź |
| `dokumentacja/wymagania-02` (bez PR) | 4.11 | Wymagania w wersji 0.2 (FR-01–FR-15) i pierwsza macierz. Całość jest też w `docs/as-is-process`; `main` ma nowszą wersję w `03-wymagania.md` | Usunąć |
| `docs/aktualizacja-macierzy-sledzenia` (PR #29) | 2.12 | Macierz bez części „Powiązanie zmiany CR-01” | Nie scalać w tej postaci; zamknąć PR i usunąć gałąź |
| `zmiana/cr-02-blokada-uzytkownika` (PR #40) | 7.12 | Druga wersja analizy CR-02, bez progu 3 dni i bez 30 dni blokady | Zamknąć PR z odnośnikiem do wybranej analizy, usunąć gałąź |
| `zmiana/cr-01-stan-techniczny` (PR #38) | 2.12 | Średnik w ADR-002 i inny zapis daty w `CHANGELOG.md` | Zamknąć PR i usunąć gałąź |
| `docs/to-be-wypozyczenie` (PR #27) | 2.12 | Pusty wiersz w opisie P-02 | Zamknąć PR i usunąć gałąź |
| `rejestrowanie-nowego-wypozyczenia` (PR #30) | 2.12 | Pusty wiersz w `03-wymagania.md` | Zamknąć PR i usunąć gałąź |
| `edycja-danych-sprzetu-fr08` (PR #32) | 2.12 | Wielokropek w macierzy | Zamknąć PR i usunąć gałąź |
| `zmiana-statusu-sprzetu` (PR #33) | 2.12 | Wielokropek w `Pytania otwarte.md` | Zamknąć PR i usunąć gałąź |
| `dodawanie-nowego-sprzetu` (PR #35) | 2.12 | Pusty wiersz w `Pytania otwarte.md` | Zamknąć PR i usunąć gałąź |

## 7. Praca członków zespołu

### 7.1. Zestawienie

| Osoba | Commity (bez scalających) | Dni z commitami | Nowe słowa wniesione | Słowa w obecnych dokumentach (pierwszy autor) | Udział | PR scalone | Zatwierdzone cudze PR | Issues: utworzone / przypisane / zamknięte z przypisanych |
|---|---|---|---|---|---|---|---|---|
| Andriy Rushchak (Andrusha0500) | 51 | 8 | 6466 | 4405 | 39% | 3 | 0 | 16 / 3 / 1 |
| Rostyslav Svistelnytskyi (rostik88afk) | 27 | 4 | 3804 | 2057 | 18% | 0 | 0 | 0 / 0 / 0 |
| Kyrylo Skliarov (skliarovkyrylo-ops) | 5 | 2 | 2186 | 1928 | 17% | 0 | 0 | 3 / 0 / 0 |
| Nazar Ostapenko (NzDDD) | 27 | 3 | 2090 | 1691 | 15% | 0 | 0 | 7 / 0 / 0 |
| Bohdan Poderiako (dzxzxx) | 39 | 4 | 1723 | 1214 | 11% | 2 | 0 | 0 / 1 / 0 |

„Nowe słowa” to słowa w wierszach, których wcześniej nie było w repozytorium. „Pierwszy autor” to osoba, która jako pierwsza zapisała wiersz obecny dziś w dokumentach. Pliki SVG, BPMN i ZIP nie są liczone. Dane nie pokazują pracy poza repozytorium, np. wspólnego pisania przed wklejeniem. Same liczby nie są oceną.

### 7.2. Co wniosła każda osoba

**Andriy Rushchak (Andrusha0500).** Główne pliki: wszystkie dokumenty w `08-baza-danych/`, lista ekranów, większość macierzy śledzenia, analiza CR-01, ADR-001, ADR-002, make-or-buy i CHANGELOG oraz część karty i wymagań. Pięć plików `08-baza-danych/`, uzupełnienie macierzy i lista ekranów powstały 15.12 między 11:57 a 12:14, wprost na `main`. Utworzono też 16 Issues, w tym opisy FR. *Propozycja:* poprawić listę ekranów (`UI-xx`) i poprowadzić mapę ekranów na zajęciach 10, a dokumenty bazy przekazać innym osobom do recenzji i uzupełnienia.

**Rostyslav Svistelnytskyi (rostik88afk).** Główne pliki: `klasy.md` (tabela kandydatów i diagram), 10 pierwszych operacji, odpowiedzi w `Pytania otwarte.md`, większość `Wywiad.md`, `Potrzeby.md`, część pytań do klienta. Dodano także trzy diagramy SVG procesów. Pierwsza wersja `wymagania.md` z 21.10 została później zastąpiona. *Propozycja:* przywrócić tabelę przejść stanów, dodać klasę Blokada i stan techniczny, usunąć powtórzone operacje. Zgodnie z rolą testera zamienić testy CR-02 na kryteria GWT.

**Kyrylo Skliarov (skliarovkyrylo-ops).** Główne pliki: rozbudowa `03-wymagania.md` (większość obecnej treści), pięć scenariuszy PU, diagram PU, tabela PU w README, wydanie v0.5. Zmiany wniesiono w 5 commitach, 18.11 i 25.11. *Propozycja:* dostosować PU-02–PU-05 do przyjętego zakresu, napisać PU-06 i „Zdejmij blokadę”, a jako osoba od backendu przygotować C4 L1 i L2.

**Nazar Ostapenko (NzDDD).** Główne pliki: pierwsza wersja README i karty, większość obecnego słownika, pytania do klienta, opisy katalogów `frontend/`, `backend/`, `database/`. W grudniu: Issue #39, analiza wpływu CR-02, FR-17–FR-19, BR-08, BR-09 i operacje OP-11–OP-19. Scalono PR #31. *Propozycja:* doprowadzić CR-02 do decyzji, uporządkować 9 otwartych PR, włączyć ochronę `main` i przypisać Issues. To zadania koordynatora.

**Bohdan Poderiako (dzxzxx).** Główne pliki: opisy P-00, P-01, P-02, README procesów, pierwsza macierz (później zastąpiona), obecny diagram stanów i obecna sekwencja wydania sprzętu, diagram kontekstu. Dodano też pliki `.bpmn`, dziś bez treści diagramu. Sześć PR (#30–#35) zawiera pojedyncze zmiany interpunkcji lub pustego wiersza. Ich tytuły mówią o „implementacji funkcjonalności”; tytuł powinien opisywać rzeczywistą zmianę. *Propozycja:* zgodnie z rolą „baza danych” uzupełnić ERD i schemat (BLOKADA, kategorie, `CHECK`, indeks dla BR-01) oraz dodać prawdziwe źródła BPMN.

Żadna osoba nie ma jeszcze formalnej recenzji cudzego PR. To najprostsze miejsce, w którym każdy może dziś dołożyć swój wkład.

### 7.3. Zmiany, które nie zwiększyły treści

Takich zmian nie wliczono do wkładu. Część to normalna praca: cofnięcie nieudanej zmiany, przeniesienie lub zmiana nazwy pliku.

| Osoba | Commity | Plik | Co się stało | Odstęp czasu | Skutek netto |
|---|---|---|---|---|---|
| Andrusha0500 | `9ff108a`, `8817138`, `9928c85` | `05-architektura/make-or-buy.md` | Utworzenie, usunięcie i ponowne dodanie 74 wierszy | ok. 4 min | Treść bez zmian; liczona raz |
| dzxzxx | `672a953`, `607ae80`, `a7ffdc9` | `P-02-zwrot-sprzepu.md` (dziś `P-02-zwrot-sprzetu.md`) | Utworzenie, usunięcie i ponowne dodanie 39 wierszy | ok. 2 min | Treść bez zmian; liczona raz |
| dzxzxx | `5b7725b`, `cf34481` | `P-00-wypozyczenie-as-is.md` | Zastąpienie opisu inną wersją i przywrócenie poprzedniej (32 wiersze z tekstem) | ok. 2 min | Przybył wiersz z odnośnikami; zwykłe cofnięcie zmiany |
| Andrusha0500, rostik88afk | `6d0c622`, `f94c8eb` | `07-model-dziedzinowy/stany.md` | Usunięcie pliku i przywrócenie 8 wierszy przez drugą osobę | ok. 7 min | Wersję później zastąpiono innym diagramem |
| rostik88afk | `cf7d51f`, `9cf1129`, `27b9f64` | `07-model-dziedzinowy/stany.md` | Dodanie tabeli przejść i decyzji, potem ich usunięcie | ok. 9 min | Wartościowej treści nie ma dziś w pliku |
| rostik88afk | `1de07e2`, `50a98f8` | `07-model-dziedzinowy/sekwencje.md` | Dodanie diagramu i usunięcie 24 wierszy | ok. 8 min | Później powstał inny diagram |
| dzxzxx | `0aceb84`, `7fc0c82`, `da6148d` | `P-01-wypozyczenie-sprzetu.md` | Dodanie i usunięcie pustego wiersza, dodanie kropki | ok. 2 min | Bez zmiany treści |
| Andrusha0500 | PR #7, #28, #37 (`319d611`, `adfdd3c`, `624bacc`); otwarte #27, #38 | słownik, P-02, CHANGELOG, ADR-002 | Kropki, średnik, spacja, zapis daty, pusty wiersz | — | Bez zmiany treści |
| dzxzxx | PR #31, #34 (`f1f475c`, `c933598`); otwarte #30, #32, #33, #35 | P-02, scenariusze, wymagania, macierz, pytania | Pusty wiersz albo kropki | — | Bez zmiany treści |

Wszystkie 5 scalonych PR zawiera więc wyłącznie zmiany interpunkcji, odstępów lub pustych wierszy, a ich opisy mówią o szerszych pracach. Właściwe treści trafiły na `main` osobno. Przenoszenie `operacje.md` (`3b2b88b`–`187ab22`, NzDDD) oraz zmiany nazw słownika, wymagań, macierzy i procesów to zwykłe porządki. Poprawki odnośników w `04-procesy/README.md` (dzxzxx, 18.11) są drobne i potrzebne.

### 7.4. Rozkład pracy w zespole

Każda osoba ma w repozytorium własną, rozpoznawalną część treści. Najwięcej obecnego tekstu zapisano z konta Andrusha0500 (39%). Cały model danych i lista ekranów pochodzą z tego konta, a po 6.12 nikt inny nie ma commitów na `main`. Przed M2 warto rozdzielić poprawki między wszystkie pięć osób i sprawdzać je przez PR. Dzięki temu każdy będzie umiał odpowiedzieć na pytania o schemat, DFD i uprawnienia.

## 8. Czego nie sprawdzano

- Tablicy GitHub Projects.
- Pracy poza repozytorium (rozmowy, wspólne pisanie, pliki lokalne). Autor commitu nie musi być jedynym autorem treści.
- Wyglądu diagramów bezpośrednio na stronie GitHuba. Wszystkie diagramy Mermaid i SVG obejrzano po wyświetleniu na komputerze.
- Pochodzenia odpowiedzi klienta w `Pytania otwarte.md`; plik nie podaje daty ani źródła rozmowy.
- Proponowanych ograniczeń SQL nie uruchamiano w bazie.
