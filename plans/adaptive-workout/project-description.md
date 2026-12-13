# Opis projektu: plan treningowy dopasowany do czasu i sprzętu

## Status projektu

Koncepcja aplikacji na zajęcia. Platforma docelowa nie została jeszcze wybrana. Opis przedstawia hipotezę problemu i proponowany prototyp; nie jest wynikiem badań rynku ani testów z użytkownikami.

## Streszczenie

Aplikacja pomaga osobie ćwiczącej samodzielnie ułożyć trening siłowy, który pasuje do dostępnego czasu, celu i sprzętu. Jeśli zaplanowane stanowisko okaże się zajęte, użytkownik może zgłosić to w trakcie treningu i wybrać zamiennik spośród ćwiczeń dopasowanych do wcześniej zaznaczonego sprzętu.

**Jednozdaniowa propozycja wartości:**

> Ułóż trening dopasowany do czasu i sprzętu, a gdy stanowisko jest zajęte — szybko wybierz sensowny zamiennik.

## Hipoteza problemu

Osoba ćwicząca na siłowni może mieć ograniczony czas na trening albo nie móc skorzystać z zaplanowanego stanowiska. W takiej sytuacji musi samodzielnie zmienić ćwiczenie, zdecydować, co robić dalej, i ocenić, czy cały plan nadal mieści się w dostępnym czasie.

Zakładamy, że szybkie przygotowanie planu oraz podpowiedź zamiennika mogą zmniejszyć wysiłek związany z podejmowaniem tych decyzji. Częstotliwość problemu, jego znaczenie i gotowość użytkowników do korzystania z aplikacji pozostają niezweryfikowane.

## Zakładany użytkownik

Osoba początkująca lub średniozaawansowana, która ćwiczy samodzielnie na siłowni i chce dopasować trening do swojego czasu, celu oraz dostępnego sprzętu. Użytkownik może potrzebować prostych wskazówek i gotowego planu albo chcieć urozmaicić swój dotychczasowy trening.

To szeroki profil roboczy dla prototypu, a nie potwierdzony segment rynku. Dokładniejszy opis znajduje się w [ICP Persona](./icp-persona.md).

## Proponowany przebieg

1. Użytkownik wybiera czas treningu, obszar lub cel treningowy oraz poziom.
2. Zaznacza dostępne wyposażenie, np. hantle, sztangę, ławkę, wyciąg lub step.
3. Aplikacja proponuje plan na podstawie ograniczonej, przygotowanej bazy ćwiczeń i prostych reguł.
4. Jeśli stanowisko jest zajęte, użytkownik oznacza je jako niedostępne.
5. Aplikacja pokazuje dostępne zamienniki, korzystając ze sprzętu zaznaczonego przez użytkownika.
6. Użytkownik zapisuje serie, powtórzenia, opcjonalny ciężar i krótką ocenę ćwiczenia, np. „za łatwo”, „w sam raz” lub „za trudno”.

Status zajętości dotyczy bieżącej sesji i jest wprowadzany ręcznie przez użytkownika. Aplikacja nie wie, co jest zajęte dla innych osób na siłowni.

## Zakres prototypu

### W zakresie

- wybór czasu i celu treningu;
- wybór poziomu ćwiczącego;
- zaznaczenie dostępnego sprzętu;
- wygenerowanie planu z ograniczonej bazy ćwiczeń;
- ręczne zgłoszenie zajętego stanowiska i wybór zamiennika;
- zapis podstawowych danych treningowych i feedbacku po ćwiczeniu.

### Poza zakresem

- wspólne statusy dostępności sprzętu dla całej siłowni;
- automatyczne wykrywanie wolnych maszyn;
- agent AI lub generowanie planów bez ograniczeń;
- integracje z urządzeniami, sensorami, Spotify lub innymi serwisami muzycznymi;
- diagnozowanie kontuzji, rehabilitacja lub porady medyczne;
- rozbudowana społeczność, rankingi i funkcje klubowe.

## Założenia projektowe i ograniczenia

- Dobór ćwiczeń opiera się początkowo na ręcznie przygotowanej bazie i prostych, jawnych regułach.
- Zamienniki powinny uwzględniać cel ćwiczenia, poziom i dostępne wyposażenie; aplikacja nie powinna proponować zamiany, jeśli nie ma odpowiedniej opcji.
- Szacowany czas planu powinien uwzględniać serie, przerwy i przejścia między stanowiskami. Jego dokładność trzeba sprawdzić w scenariuszach prototypu.
- Aplikacja jest narzędziem organizacyjnym, nie zastępuje trenera i nie zapewnia indywidualnej oceny bezpieczeństwa ćwiczeń.
- Zakres powinien pozostać mały, odpowiedni dla projektu zajęciowego; wybór technologii i platformy pozostaje otwarty.

## Kryteria demonstracji prototypu

Prototyp powinien pokazać, że:

1. można uzyskać plan dla podanego czasu, celu i zestawu sprzętu;
2. po oznaczeniu stanowiska jako zajętego można wybrać zamiennik z dostępnego wyposażenia;
3. zmiana ćwiczenia nie usuwa już zapisanych danych z pozostałej części treningu;
4. użytkownik może zapisać wykonane serie i ocenić ćwiczenie.

Są to kryteria działania prototypu, a nie dowód popytu ani skuteczności treningowej.

## [RISKS]

- Bez odpowiednio opracowanej bazy zamienniki mogą być nietrafione albo niedostępne dla zaznaczonego sprzętu.
- Plan może nie zmieścić się w zadanym czasie, jeśli przerwy i zmiany stanowisk zostaną pominięte.
- Początkujący i średniozaawansowani mogą potrzebować innych objaśnień oraz poziomu kontroli nad planem.
- Nie przeprowadzono audytu konkurencji ani badań użytkowników; nie należy przedstawiać przewagi lub popytu jako faktu.
- Zbyt szeroka baza ćwiczeń i wiele technik treningowych mogą niepotrzebnie zwiększyć zakres projektu.

## Następny krok

Przejść do `mvp-scoping`: ograniczyć bazę ćwiczeń, określić reguły zamian i zaprojektować jeden demonstracyjny scenariusz od ustawienia czasu do zapisania feedbacku.
