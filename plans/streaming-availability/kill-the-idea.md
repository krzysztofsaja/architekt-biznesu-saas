# Pre-mortem: Streaming Availability

**Data wstępnego audytu:** 2026-11-22  
**Werdykt dla szerokiej wersji SaaS:** **PIVOT**  
**Werdykt dla ograniczonego projektu akademickiego:** warto prototypować po potwierdzeniu warunków użycia danych.

## Pomysł i zakres

Użytkownik wpisuje tytuł filmu lub serialu i chce zobaczyć:

- gdzie jest dostępny w Polsce oraz wybranych krajach UE;
- czy można go streamować, wypożyczyć albo kupić;
- czy był dostępny wcześniej lub pojawi się wkrótce;
- czy da się go obejrzeć z użyciem VPN w innym regionie.

**Odbiorca do sprawdzenia:** osoby mieszkające w Polsce, które porównują katalogi w kilku krajach UE lub chcą znaleźć legalną opcję obejrzenia konkretnego tytułu.

Główna hipoteza nie brzmi po prostu „ludzie chcą znaleźć film”. Trzeba dowieść, że informacja o kilku krajach naraz rozwiązuje problem, którego użytkownik nie rozwiązuje już zadowalająco przez istniejące wyszukiwarki.

## Wstępne sprawdzenie rynku i danych

- [JustWatch Polska](https://www.justwatch.com/pl) już oferuje wyszukiwanie filmów i seriali dostępnych w Polsce w serwisach streamingowych. To bezpośredni, bezpłatny substytut podstawowej funkcji.
- Dokumentacja [TMDB Watch Providers](https://developer.themoviedb.org/reference/movie-watch-providers) opisuje dostępność dostawców per kraj oraz kategorie streamingu, wypożyczenia i zakupu. Dokumentacja wskazuje, że dane są dostarczane w ramach partnerstwa z JustWatch, wymaga atrybucji JustWatch i nie zapewnia pełnych linków do konkretnych tytułów u dostawcy.
- [Warunki TMDB API](https://www.themoviedb.org/api-terms-of-use) mówią, że komercyjne użycie API lub jego treści wymaga osobnej pisemnej umowy. Nie należy zakładać, że darmowy dostęp wystarczy do uruchomienia płatnego SaaS.
- Opisany endpoint watch providers zwraca dostępność według kraju, ale nie stanowi archiwum wcześniejszej dostępności ani źródła zapowiedzi przyszłych premier. Historię można zacząć zbierać od momentu uruchomienia własnych, dozwolonych zapisów; wcześniejsze dane lub przyszłe premiery wymagałyby osobnego źródła i sprawdzenia licencji.
- Informacja „tytuł jest w katalogu kraju X” nie oznacza, że użytkownik na pewno odtworzy go przez VPN. [Netflix wyjaśnia](https://help.netflix.com/en/node/114701), że przy VPN może pokazywać tylko tytuły z globalnymi prawami i może wymagać wyłączenia VPN. Produkt nie powinien obiecywać, że VPN zapewni dostęp.
- Unijne [rozporządzenie o transgranicznej przenośności usług treści online](https://eur-lex.europa.eu/eli/reg/2017/1128/oj) dotyczy dostępu do subskrybowanej usługi podczas czasowej obecności w innym państwie UE. Nie należy utożsamiać tego z gwarantowanym dostępem do katalogu dowolnego państwa przez VPN. To nie jest porada prawna.

## Pięć filtrów ryzyka

### 1. Distribution Hell — czerwone

Produkt B2C o niewielkiej, trudnej do wykazania gotowości do płacenia musiałby konkurować z bezpłatnym narzędziem o silnej pozycji w wyszukiwaniu. Reklamy mogą kosztować więcej niż przychód z pojedynczego użytkownika. Nie ma jeszcze kanału dystrybucji ani grupy niszowej, do której można dotrzeć bez płatnej reklamy.

### 2. Feature, Not a Product — czerwone

Wyszukanie, gdzie obejrzeć tytuł w jednym kraju, jest już istniejącą funkcją JustWatch. Wartość różnicująca musiałaby wynikać z porównania kilku wybranych rynków w jednym widoku lub użytecznych alertów, a nie z samego wyszukiwania tytułu.

### 3. The Support Trap — czerwone

Dostępność zmienia się wraz z prawami do katalogów. Trzeba radzić sobie z niepełnymi lub opóźnionymi danymi, rozróżnianiem wersji filmu/serialu i krajów oraz linkami do usług. Historia, zapowiedzi i gwarancja działania VPN znacznie zwiększyłyby liczbę błędów i zapytań użytkowników.

### 4. Nice-to-Have Vitamin — żółte

Znalezienie konkretnego tytułu może być frustrujące, lecz użytkownik może zapytać tylko raz na jakiś czas i korzystać z bezpłatnego konkurenta. Powtarzalne użycie trzeba dopiero wykazać przez watchlistę lub alerty, które nie są automatycznie przewagą, jeśli obecne usługi mają podobne funkcje.

### 5. Zero-Moat — czerwone

Wartość opiera się głównie na danych, których produkt sam nie posiada. Publicznie udokumentowany endpoint jest zależny od danych JustWatch, wymaga atrybucji, nie daje pełnych deep linków, a warunki TMDB nie pozwalają zakładać komercyjnego użycia bez osobnej umowy. Sama warstwa wyszukiwarki jest łatwa do skopiowania.

## [RISKS] — czerwone flagi

- **Dostęp do komercyjnych danych:** przed planem subskrypcyjnym trzeba uzyskać jasne potwierdzenie praw i kosztów dla źródła danych.
- **VPN:** nie da się rzetelnie obiecać odtworzenia na podstawie samej informacji o katalogu innego kraju; decyzję i ograniczenia kontroluje dostawca streamingu.
- **Historia i przyszłość:** brak potwierdzonego źródła dla pełnej historii ani zapowiadanej dostępności. Zbieranie własnych snapshotów nie odtworzy przeszłości sprzed startu.
- **Silny substytut:** JustWatch już obsługuje podstawowe wyszukiwanie dostępności w Polsce.
- **Retencja:** wyszukiwanie filmów może być okazjonalne; częstotliwość powrotów i gotowość do zapłaty są nieznane.

## Żółte flagi

- Dostępność i kompletność danych mogą różnić się między tytułami, krajami i rodzajami dostępu.
- „Dostępny w streamingu”, „do wypożyczenia” i „do zakupu” to różne oferty; nie sprowadzać ich do jednego statusu.
- Nawet dobry prototyp techniczny nie potwierdzi popytu ani warunków licencji dla produktu komercyjnego.

## Scenariusz porażki

Po kilku miesiącach pracy powstaje aplikacja z wyszukiwaniem w wielu krajach, historią, premierami i wskazówkami o VPN. Użytkownicy porównują ją z JustWatch, które wystarcza do jednorazowego wyszukania. Część wpisów jest nieaktualna, historia sprzed uruchomienia produktu jest niedostępna, a sugestia VPN nie gwarantuje odtworzenia. Gdy pojawia się pomysł monetyzacji, warunki źródła danych wymagają osobnej umowy, której kosztu ani dostępności wcześniej nie sprawdzono.

## Werdykt: PIVOT

**Nie buduj pierwszej wersji jako globalnego agregatora z historią, przyszłymi premierami i obietnicą oglądania przez VPN.** Pomysł można jednak zmienić w ograniczony, sensowny prototyp akademicki:

> Jedno wyszukiwanie pokazujące bieżącą dostępność streamingu, wypożyczenia i zakupu w Polsce oraz w 1–2 wybranych krajach UE, z jasnym rozróżnieniem kraju katalogu i bez gwarantowania, że VPN umożliwi odtworzenie.

Nie dodawaj na początku historii, prognoz premier, rekomendacji VPN, profili ani dużej bazy własnej. Użyj danych tylko zgodnie z warunkami licencji, pokaż wymagane atrybucje i linkuj do źródeł. Przed komercyjnym użyciem uzyskaj zgodę/licencję na dane; jeśli jej nie ma, traktuj projekt jako niekomercyjny prototyp akademicki.

Ta wersja jest wykonalna jako demonstrator, ale **nie jest jeszcze potwierdzonym biznesem SaaS**. Nawet widok wielokrajowy wymaga testu, bo nie wiemy, czy JustWatch lub inne istniejące narzędzia już wystarczają docelowym użytkownikom.

## Walidacja przed kodowaniem

1. **Sprawdź substytut:** wybierz 10 filmów/seriali, które naprawdę chcesz obejrzeć, i ręcznie sprawdź, czy JustWatch pozwala znaleźć dostępność w Polsce i porównywanych krajach. Zapisz konkretnie, co pozostaje niewygodne lub niemożliwe.  
   *Czas: 1–2 godziny; koszt: 0 zł.*
2. **Porozmawiaj z potencjalnymi użytkownikami:** zapytaj o ostatni raz, gdy tytuł nie był dostępny w ich kraju, co wtedy zrobili i czy sprawdzali inne rynki. Nie pytaj wyłącznie, czy podoba im się pomysł.  
   *Czas: 2–3 godziny; koszt: 0 zł.*
3. **Zrób makietę jednego widoku:** ten sam tytuł, Polska i dwa kraje UE, osobne statusy: streaming, wypożyczenie i zakup. Sprawdź, czy porównanie w jednym miejscu zmienia decyzję użytkownika.
4. **Przed komercjalizacją:** skontaktuj się z dostawcą danych w sprawie licencji i kosztów. Nie buduj planu biznesowego na założeniu, że niekomercyjny dostęp do API pozwoli później sprzedawać usługę.

## Następny krok

Jeśli po tych testach nadal widać problem, uruchom procedurę **`competitor-audit`** dla wyszukiwania wielokrajowego i sprawdź dokładnie, czego nie rozwiązują JustWatch oraz inne serwisy. Dopiero potem warto przejść do **`mvp-scoping`**. Najważniejsze pytanie do odbiorcy: czy porównanie krajów w jednym widoku rozwiązuje realny, powtarzający się problem, czy jest tylko ciekawym dodatkiem do istniejącej wyszukiwarki?

---

## Aktualizacja po doprecyzowaniu potrzeby użytkownika

Użytkowniczka opisała, że wielokrotnie rozważała VPN, ale nie wiedziała, czy koszt byłby uzasadniony liczbą interesujących ją filmów dostępnych w innych regionach. Wartość, którą chce ocenić, obejmuje **łączny koszt VPN i ewentualnych dodatkowych subskrypcji**, porównany z legalnymi opcjami wypożyczenia lub zakupu w Polsce.

To konkretniejsza hipoteza niż ogólne „gdzie obejrzeć”, ale nadal jest to **jeden przypadek własny**, a nie dowód na powszechny popyt.

### Wstępna hipoteza JTBD

- **Kontekst:** użytkowniczka ma filmy lub seriale, których nie znajduje w polskim katalogu, i rozważa wykupienie VPN.
- **Motywacja:** uniknąć opłacenia kolejnej usługi, jeśli nie odblokuje wystarczającej liczby interesujących ją tytułów.
- **Pożądany wynik:** przed wydaniem pieniędzy zobaczyć, które pozycje z własnej listy są wymienione w katalogach wybranych krajów oraz porównać szacowany łączny koszt dodatkowych usług z polskimi opcjami wypożyczenia lub zakupu.
- **Obecne obejście:** nieustalone; wiadomo jedynie, że użytkowniczka rozważała VPN, ale nie wiedziała, czy warto go wykupić.
- **Wyzwalacz:** kilka poszukiwanych tytułów niedostępnych w Polsce — częstotliwość tego zdarzenia nieznana.
- **Wartość w liczbach:** nieznana; trzeba zapytać o faktyczne koszty, liczbę tytułów i ostatnią sytuację, a nie dopisywać szacunków.
- **Pewność:** niska (3/10) — osobista obserwacja i hipoteza, bez wywiadów z innymi osobami i bez testu gotowości do zapłaty.

### Jak bezpiecznie opisać funkcję

Potencjalny wynik powinien być nazwany np. **„porównaniem potencjalnej wartości katalogów i kosztów”**, a nie rekomendacją „kup VPN — obejrzysz legalnie”. Wykazanie, że tytuł jest notowany w katalogu innego kraju, nie potwierdza, że:

- użytkownik może odtworzyć go z użyciem VPN;
- regulamin danego serwisu dopuszcza taki sposób dostępu;
- nie będzie potrzebna odrębna subskrypcja, metoda płatności lub konto;
- tytuł jest dostępny z wymaganymi napisami lub ścieżką językową.

W pierwszym prototypie dostęp do kraju i warunki odtworzenia powinny być wyraźnie oddzielone. Nie deklaruj legalności ani gwarancji odtworzenia na podstawie samego katalogu. Dodatkowo endpoint TMDB Watch Providers udostępnia typy dostępu i dostawców, lecz nie należy zakładać, że zapewnia aktualne ceny wypożyczenia/zakupu, pełny koszt subskrypcji albo dane potrzebne do kalkulacji oszczędności.

### Zaostrzony, ale nadal niezweryfikowany zakres testu

1. Użytkownik podaje własną krótką listę tytułów i wybiera Polskę oraz jeden kraj porównawczy.
2. Prototyp pokazuje bieżące typy dostępności z legalnych źródeł i linkuje do nich.
3. Całkowity koszt VPN/subskrypcji oraz koszt wypożyczenia/zakupu są wpisywane ręcznie lub pobierane z osobno zatwierdzonego źródła — bez automatycznych obietnic oszczędności.
4. Wynik mówi, ile tytułów **jest wymienionych** w wybranym katalogu i jakie założenia kosztowe wpisano; nie mówi, że VPN na pewno zadziała lub że dostęp jest dozwolony.

Ten przepływ może być wyróżnikiem względem prostego wyszukiwania, ale zwiększa zależność od cen, licencji i regulaminów. Zanim dodasz go do MVP, sprawdź ręcznie na własnej watchliście, czy koszt całkowity rzeczywiście zmienia decyzję.

### Następny krok po tym sygnale

Wykonaj 5–10 krótkich wywiadów JTBD z osobami, które **naprawdę rozważały VPN z powodu konkretnych filmów/seriali**. Zacznij od: „Opowiedz o ostatnim razie, kiedy chciałaś/eś obejrzeć tytuł niedostępny w swoim regionie. Co zrobiłaś/eś i jakie koszty sprawdzałaś/eś?”. Zbierz realne tytuły, obecne obejścia, łączny koszt i czy użytkownik odłożył decyzję. Potem sprawdź, czy porównanie kosztów nadal wyróżnia produkt na tle konkurencji oraz czy istnieje dozwolone źródło danych dla komercyjnego użycia.
