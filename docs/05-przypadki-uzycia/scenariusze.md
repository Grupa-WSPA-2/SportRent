# Szczegółowe scenariusze przypadków użycia

> **Uwaga dotycząca zakresu wersji 1 (v1):** Zgodnie z ustaleniami z klientem (`docs/Pytania otwarte.md` oraz `docs/03-wymagania.md`, część 6) w wersji 1 systemu nie ma rezerwacji online, przedłużania najmu, płatności online, opłat za opóźnienie ani kaucji. Poniższe scenariusze opisują bezpośrednią obsługę w punkcie wypożyczalni.

---

<a name="pu-01"></a>
## PU-01: Przeglądanie katalogu i sprawdzanie dostępności sprzętu

- **Aktor główny:** Klient (niezalogowany lub zalogowany) / Pracownik wypożyczalni
- **Aktorzy pomocniczy:** Brak.
- **Cel:** Wyszukanie odpowiedniego sprzętu sportowego oraz sprawdzenie jego dostępności w wybranym terminie.
- **Warunki początkowe:** System jest dostępny; w bazie znajduje się co najmniej jeden egzemplarz sprzętu.
- **Warunki końcowe:** Użytkownik widzi listę dostępnego sprzętu wraz ze stawką dobową oraz informacją o dostępności i stanie technicznym.

**Scenariusz główny:**
1. Użytkownik otwiera stronę główną lub zakładkę „Katalog sprzętu”.
2. Użytkownik wybiera kategorię sprzętu oraz filtruje wyniki po rozmiarze lub parametrach technicznych.
3. Użytkownik wskazuje planowany okres wypożyczenia.
4. System sprawdza aktualny status egzemplarzy oraz istniejące aktywne wypożyczenia w podanym terminie.
5. System wyświetla listę dostępnych egzemplarzy wraz z opisem technicznym, stawką dobową i informacją o dostępności.

**Scenariusze alternatywne:**
- **4a. Brak dostępnego sprzętu w wybranym terminie:**
  1. System wyświetla komunikat o braku dostępnych egzemplarzy dla wybranych dat.
  2. System proponuje najbliższe wolne terminy lub podobny sprzęt z tej samej kategorii.

---

<a name="pu-02"></a>
## PU-02: Rezerwacja sprzętu sportowego online *(Won't w wersji 1)*

> **Status:** Won't w wersji 1 — funkcjonalność wyłączona z zakresu pierwszej wersji systemu zgodnie z ustaleniami z klientem (`docs/03-wymagania.md`, część 6).

- **Aktor główny:** Klient *(poza zakresem v1)*
- **Aktorzy pomocniczy:** Brak *(poza zakresem v1)*.
- **Cel:** Zarezerwowanie wybranego sprzętu na określony termin *(poza zakresem v1)*.
- **Warunki początkowe:** Funkcjonalność nie wchodzi w skład wersji 1.
- **Warunki końcowe:** Brak — przypadek użycia oznaczony jako *Won't w wersji 1* w celu zachowania ciągłości numeracji PU.

---

<a name="pu-03"></a>
## PU-03: Opłacenie rezerwacji i blokada kaucji *(Won't w wersji 1)*

> **Status:** Won't w wersji 1 — płatności online oraz obsługa kaucji są wyłączone z zakresu pierwszej wersji systemu zgodnie z ustaleniami z klientem (`docs/03-wymagania.md`, część 6).

- **Aktor główny:** Klient *(poza zakresem v1)*
- **Aktorzy pomocniczy:** Brak *(poza zakresem v1)*.
- **Cel:** Rozliczenie płatności online oraz kaucji *(poza zakresem v1)*.
- **Warunki początkowe:** Funkcjonalność nie wchodzi w skład wersji 1.
- **Warunki końcowe:** Brak — przypadek użycia oznaczony jako *Won't w wersji 1* w celu zachowania ciągłości numeracji PU.

---

<a name="pu-04"></a>
## PU-04: Wydanie sprzętu w punkcie wypożyczalni

- **Aktor główny:** Pracownik wypożyczalni
- **Aktorzy pomocniczy:** Klient
- **Cel:** Bezpośrednie wydanie sprzętu klientowi w punkcie wypożyczalni i zarejestrowanie aktywnego wypożyczenia.
- **Warunki początkowe:** Klient stawił się w punkcie wypożyczalni; w bazie istnieje konto klienta (aktywne i bez aktywnej blokady zgodnie z BR-08 / CR-02).
- **Warunki końcowe:** Utworzono rekord wypożyczenia (`WYPOZYCZENIE`) z datą rozpoczęcia i planowanym terminem zwrotu, a wydany egzemplarz sprzętu ma zaktualizowany status dostępności.

**Scenariusze główne:**
1. Pracownik wyszukuje konto klienta w systemie i weryfikuje jego tożsamość oraz brak blokady konta.
2. Pracownik wybiera dostępny egzemplarz sprzętu o sprawnym stanie technicznym (`DOBRY`) i wskazuje planowany termin zwrotu.
3. Pracownik sprawdza stan techniczny egzemplarza w obecności klienta i odnotowuje ewentualne uwagi.
4. Pracownik potwierdza wydanie sprzętu w systemie.
5. System zapisuje nowe wypożyczenie, przypisuje pracownika rejestrującego wydanie, ustawia datę wydania i aktualizuje status egzemplarza.

**Scenariusze alternatywne:**
- **1a. Konto klienta posiada aktywną blokadę (CR-02 / BR-08):**
  1. System blokuje możliwość zarejestrowania nowego wypożyczenia i wyświetla komunikat o blokadzie konta.
  2. Pracownik odmawia wydania sprzętu (chyba że uprawnienia i procedury pozwalają na wcześniejsze zdjęcie blokady — BR-09).
- **3a. Wykrycie usterki przygotowanego egzemplarza przed wydaniem:**
  1. Pracownik aktualizuje stan techniczny / status egzemplarza w systemie.
  2. Pracownik wybiera inny dostępny egzemplarz o poprawnym stanie technicznym.

---

<a name="pu-05"></a>
## PU-05: Zwrot sprzętu i weryfikacja stanu

- **Aktor główny:** Pracownik wypożyczalni
- **Aktorzy pomocniczy:** Klient
- **Cel:** Przyjęcie zwracanego sprzętu, weryfikacja jego stanu technicznego i terminowości zwrotu oraz zamknięcie wypożyczenia.
- **Warunki początkowe:** W systemie istnieje otwarte (aktywne) wypożyczenie danego egzemplarza sprzętu.
- **Warunki końcowe:** Wypożyczenie ma zapisaną datę zwrotu i status zamknięcia, a egzemplarz sprzętu ma zaktualizowany status oraz stan techniczny (zgodnie z CR-01).

**Scenariusz główny:**
1. Pracownik wyszukuje aktywne wypożyczenie klienta lub zwracany egzemplarz sprzętu w systemie.
2. Pracownik przyjmuje sprzęt i dokonuje oględzin jego stanu technicznego oraz kompletności.
3. Pracownik rejestruje zwrot w systemie, wskazując stan techniczny zwracanego egzemplarza (CR-01).
4. System zapisuje datę zwrotu, zamyka wypożyczenie i aktualizuje status oraz stan techniczny egzemplarza.

**Scenariusze alternatywne:**
- **2a. Stwierdzenie uszkodzenia lub konieczności kontroli technicznej sprzętu (CR-01):**
  1. Pracownik odnotowuje uszkodzenie lub potrzebę weryfikacji i ustawia odpowiedni stan techniczny egzemplarza (np. `USZKODZONY` lub `WYMAGA_KONTROLI`).
  2. System zapisuje informację w protokole zwrotu i uniemożliwia ponowne wydanie egzemplarza jako w pełni sprawnego do czasu naprawy/weryfikacji.
- **3a. Zwrot po terminie lub opóźnienie przekraczające próg z CR-02:**
  1. System odnotowuje zwrot po planowanym terminie.
  2. Jeśli opóźnienie spełnia kryteria CR-02 (zwrot ponad 3 dni po terminie), system rejestruje blokadę użytkownika zgodnie z regułą BR-08.
