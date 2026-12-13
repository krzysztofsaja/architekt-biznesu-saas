# Pre-mortem: plan treningowy dopasowany do czasu i sprzętu

**Status:** koncepcyjna analiza ryzyk do projektu na zajęcia
**Werdykt:** **PROCEED WITH CAUTION** jako ograniczony prototyp, nie jako potwierdzony biznes

## Pomysł

Aplikacja układa trening na podstawie czasu, celu i dostępnego sprzętu. W trakcie treningu użytkownik może oznaczyć zaplanowane stanowisko jako zajęte, wybrać zamiennik z dostępnego wyposażenia, a następnie zapisać serie, powtórzenia i ocenę ćwiczenia.

Analiza bazuje na opisie koncepcji. Nie wykonano wywiadów, testów z użytkownikami ani audytu konkurencji. Oceny poniżej są więc hipotezami, nie danymi rynkowymi.

## Pięć filtrów ryzyka

### 1. Distribution Hell — żółte / czerwone przy komercjalizacji

Jako projekt na zajęcia aplikacja może być oceniana jako prototyp bez pełnej strategii pozyskania użytkowników. Gdyby miała stać się produktem komercyjnym, trzeba byłoby określić, jak dotrzeć do ćwiczących i czym produkt różni się od istniejących dzienników oraz planerów treningowych. Kanał dystrybucji i koszt pozyskania klienta są nieznane.

**Konsekwencja:** nie należy uzasadniać budowy biznesu samym faktem, że aplikacja jest użyteczna w pojedynczej sytuacji.

### 2. Feature, Not a Product — czerwone

Plan treningowy, dziennik serii i lista alternatywnych ćwiczeń mogą być pojedynczymi funkcjami, które użytkownicy znajdą w innych narzędziach albo odtworzą w notatkach. Potencjalnie wyróżniający przepływ — dopasowanie do czasu i ręczna zamiana zajętego stanowiska — nie został porównany z konkurencją.

**Ograniczenie zakresu:** prototyp powinien pokazać jeden spójny przepływ od ustawienia treningu do zamiany ćwiczenia, a nie próbować być pełną platformą fitness.

### 3. The Support Trap — żółte

Jakość zamiennika zależy od celu, trudności, poziomu użytkownika i sprzętu. Niepełna baza lub niejasne nazwy wyposażenia mogą prowadzić do niewłaściwych podpowiedzi. Dodanie kontuzji, rehabilitacji, automatycznej personalizacji czy dużej biblioteki znacząco zwiększyłoby ryzyko błędów i zakres utrzymania.

**Ograniczenie zakresu:** stosować małą, ręcznie sprawdzoną bazę; jasno pokazywać, kiedy nie ma odpowiedniego zamiennika; nie udzielać porad medycznych.

### 4. Nice-to-Have Vitamin — żółte

Oszczędzenie czasu i łatwiejsza zmiana ćwiczenia mogą być wygodne, ale nie wiadomo, jak często ta sytuacja występuje ani czy użytkownik woli aplikację od samodzielnej decyzji lub własnego planu. Nie ma dowodów na regularne użycie ani gotowość do zapłaty.

**Wniosek:** wartość można pokazać w demonstracji, ale nie należy zakładać retencji lub monetyzacji.

### 5. Zero-Moat — czerwone

Podstawowe reguły dobierania ćwiczeń i rejestrowania treningu są łatwe do skopiowania. Prototyp nie ma własnych danych, specjalistycznej integracji ani potwierdzonego know-how, które tworzyłyby trwałą przewagę.

**Wniosek:** nie jest to przeszkoda dla projektu akademickiego, ale byłaby istotna dla samodzielnego produktu komercyjnego.

## Scenariusz niepowodzenia

Zakres prototypu rośnie o AI, playlisty, wspólne statusy sprzętu i rozbudowane statystyki. Mimo dużej liczby ekranów użytkownik nie może szybko uzyskać dobrego planu, bo baza ćwiczeń i reguły zamiany są niespójne. Szacowany czas treningu okazuje się niewiarygodny, a aplikacja sugeruje zamienniki, których użytkownik nie chce wykonać. Projekt kończy się jako efektowna makieta bez działającego, wiarygodnego przepływu.

## [RISKS]

- **Poprawność zamienników:** podobna grupa mięśni nie wystarcza do zagwarantowania, że ćwiczenie jest właściwą alternatywą.
- **Szacunek czasu:** przerwy i przejścia między stanowiskami mogą sprawić, że plan przekroczy limit.
- **Szeroki odbiorca:** potrzeby początkujących i średniozaawansowanych mogą rozbiegać się w zakresie objaśnień, kontroli i złożoności ćwiczeń.
- **Brak walidacji rynkowej:** nie wiadomo, czy problem jest częsty, czy rozwiązania istniejące są niewystarczające ani czy ktoś zapłaciłby za aplikację.
- **Dostępność platformy:** nie określono jeszcze, czy prototyp ma być webowy czy mobilny.

## Werdykt: PROCEED WITH CAUTION

Kontynuować jako **mały prototyp na zajęcia**, ograniczony do jednego scenariusza i kontrolowanej bazy ćwiczeń. Nie traktować tego werdyktu jako rekomendacji uruchomienia komercyjnego SaaS.

Bezpieczniejsza wersja pierwszego prototypu:

- kilka podstawowych obszarów treningowych;
- niewielka, ręcznie przygotowana lista ćwiczeń i zweryfikowanych zamienników;
- czas, cel, poziom i sprzęt jako jawne ustawienia użytkownika;
- ręczne oznaczenie zajętego sprzętu tylko dla bieżącej sesji;
- podstawowy zapis serii, powtórzeń i subiektywnej oceny ćwiczenia;
- brak automatycznych obietnic bezpieczeństwa, poprawy wyników lub gwarantowanego czasu.

## Scenariusze do sprawdzenia w prototypie

Bez organizowania badań z grupą można przygotować i przejść ręcznie przez kilka testowych przypadków:

1. trening na klatkę piersiową w zadanym limicie, z ławką oznaczoną jako zajęta;
2. trening nóg z ograniczonym zestawem wyposażenia;
3. brak odpowiedniego zamiennika w zaznaczonym sprzęcie — aplikacja powinna to jasno zakomunikować;
4. zapis serii i feedbacku po zamianie ćwiczenia.

Takie sprawdzenie waliduje logikę demonstratora, nie popyt ani satysfakcję rynku.

## Następny krok

Wykonać `mvp-scoping`: ustalić małą listę ćwiczeń, reguły zamiany i minimalne kryteria działania prototypu. Audyt konkurencji lub walidację komercyjną można zostawić poza zakresem projektu zajęciowego, o ile nie wymaga ich prowadzący.
