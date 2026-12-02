# Diagram stanów — Wypożyczenie (`Wypozyczenie`)

Kluczowym obiektem z wyraźnym cyklem życia w obsłudze wypożyczalni jest **Wypożyczenie** (od wydania sprzętu do jego zwrotu i zakończenia).


Tabela przejść stanów
Stan początkowy	Stan docelowy	Zdarzenie	Warunek	Kto / co	Powiązane wymagania
—	AKTYWNE	Rejestracja wypożyczenia	Sprzęt ma status DOSTEPNY, podano datę rozpoczęcia i termin zwrotu	Pracownik	FR-08, FR-09, FR-10, BR-01, BR-03, BR-04, BR-07
AKTYWNE	PRZETERMINOWANE	Upływ terminu zwrotu	Minął planowanyTerminZwrotu, sprzęt nie został zwrócony	System / kontrola terminów	FR-15, N-06
AKTYWNE	ZAKONCZONE	Rejestracja zwrotu	Sprzęt został oddany do wypożyczalni	Pracownik	FR-11, FR-12, BR-05
PRZETERMINOWANE	ZAKONCZONE	Rejestracja zwrotu	Sprzęt został oddany po terminie	Pracownik	FR-11, FR-12, BR-05

Decyzja projektowa
Nie wprowadzamy osobnego stanu USZKODZONE dla samego Wypożyczenia, ponieważ uszkodzenie dotyczy stanu Sprzętu sportowego (Uszkodzenie oraz status USZKODZONY na SprzetSportowy, zgodnie z BR-06). Samo wypożyczenie po przyjęciu sprzętu przechodzi w stan ZAKONCZONE, a ewentualna usterka jest zapisywana jako powiązane Uszkodzenie (FR-13).
