# Generowanie pomysłów micro SaaS

## Kontekst i założenia

- **Doświadczenie:** początkująca w programowaniu; zna ChatGPT i Gemini, ale jeszcze nie używała ich do tworzenia aplikacji.
- **Cel:** projekt akademicki, który ma też rozwijać umiejętności tworzenia produktów, programowania i przedsiębiorczości.
- **Zasoby:** laptop i internet; ograniczony czas; preferowany brak płatnych narzędzi i usług na początku.
- **Obszary:** przede wszystkim nauka języków oraz fitness/siłownia, szczególnie trening siłowy oparty na dowodach.
- **Dostęp do odbiorców:** środowisko akademickie może ułatwić rozmowy ze studentami, ale nie zakładam, że sama przynależność do tej grupy oznacza gotowość do zapłaty.

To jest etap generowania, a nie audyt rynku. Nie przypisuję pomysłom niezweryfikowanych wielkości rynku ani potwierdzonego popytu. „Dlaczego teraz” oznacza tu powód, dla którego warto sprawdzić problem, a nie dowód trendu.

## Wygenerowane koncepcje

### 1. Sylabus Sprint — powtórki słownictwa z konkretnego kursu

**One-liner:** Student dodaje własną listę słówek z kursu lub sylabusa, a narzędzie zamienia ją w krótkie quizy i plan powtórek.

- **Dlaczego teraz:** Studenci już korzystają z cyfrowych materiałów, ale warto sprawdzić, czy rozproszenie słówek między notatkami i LMS-em utrudnia im regularne powtórki przed zaliczeniem.
- **Odbiorca:** Studenci uczący się języka obcego na zajęciach i przygotowujący się do konkretnego zaliczenia.
- **Przewaga solo-dev:** Wersja testowa może działać bez AI, integracji z uczelnią i backendu: własna lista słów, quiz, harmonogram powtórek zapisany lokalnie.
- **Monetyzacja do sprawdzenia:** Darmowy zestaw na jeden kurs; jednorazowa opłata za dodatkowe zestawy albo niedroga subskrypcja w okresie semestru. Najpierw sprawdzić, czy ktoś w ogóle zapłaci.

**[RISKS]**
- Narzędzia fiszek są powszechne; sama funkcja powtórek nie wystarczy do wyróżnienia.
- Problem może być sezonowy i zbyt mało bolesny, by uzasadnić subskrypcję.
- Test: porozmawiać ze studentami przed sesją i sprawdzić, jak dziś przygotowują listy słówek oraz czy używają ich regularnie.

### 2. TutorLink — zadanie domowe z listy lektora

**One-liner:** Lektor językowy wkleja własne słówka lub zwroty, tworzy link do krótkiego ćwiczenia i widzi, którzy uczniowie je wykonali.

- **Dlaczego teraz:** Lekcje online i materiały cyfrowe ułatwiają udostępnianie zadań, ale nie należy zakładać, że lektorzy potrzebują kolejnego narzędzia — trzeba sprawdzić, ile czasu poświęcają na przygotowanie i kontrolę pracy domowej.
- **Odbiorca:** Niezależni lektorzy prowadzący regularne lekcje indywidualne lub małe grupy.
- **Przewaga solo-dev:** Wąski przepływ pracy; MVP to lista słów, jeden rodzaj quizu, link dla ucznia i prosty widok ukończenia. Lektor dostarcza treści, więc produkt nie wymaga kosztownego generowania materiałów.
- **Monetyzacja do sprawdzenia:** Darmowy pilotaż z kilkoma uczniami, potem test niskiej opłaty miesięcznej u lektorów, którym narzędzie rzeczywiście oszczędza czas.

**[RISKS]**
- Konkurencja z darmowymi platformami do quizów i istniejącymi narzędziami lektorów.
- Lektorzy mogą uznać założenie kolejnego konta za większy koszt niż ręczne wysłanie ćwiczenia.
- Wartość zależy od powtarzalnego użycia, nie od jednorazowego stworzenia quizu.

### 3. Mów na obronie — krótkie ćwiczenia do prezentacji po angielsku

**One-liner:** Student ćwiczy krótkie wypowiedzi i odpowiedzi na pytania po angielsku związane z prezentacją, obroną lub wystąpieniem akademickim.

- **Dlaczego teraz:** Przygotowanie do wystąpienia jest konkretnym, ograniczonym w czasie zadaniem; hipotezą jest, że studentom brakuje bezpiecznego sposobu na krótkie ćwiczenie, a nie kolejnego ogólnego kursu.
- **Odbiorca:** Studenci, którzy mają w najbliższym czasie prezentację lub obronę i nie czują się pewnie w mówieniu po angielsku.
- **Przewaga solo-dev:** Zestaw scenariuszy, timer i samoocena według krótkiej rubryki mogą wystarczyć do testu. Nagranie głosu lub ocena AI nie są potrzebne w pierwszej wersji.
- **Monetyzacja do sprawdzenia:** Pakiet jednorazowy lub dostęp czasowy na okres przygotowań; subskrypcja jest wątpliwa przy rzadkim użyciu.

**[RISKS]**
- Użycie jest krótkie i okazjonalne, więc model subskrypcyjny może nie pasować.
- Jakość przykładów oraz rubryki ma większe znaczenie niż liczba funkcji.
- Automatyczna ocena wymowy zwiększyłaby koszt i ryzyko błędnego feedbacku; nie powinna być częścią MVP.

### 4. Powtórz przed kolokwium — mikroplan nauki z własnych notatek

**One-liner:** Student dzieli własny materiał językowy na małe porcje, a narzędzie układa z nich krótkie sesje aktywnego przypominania przed wybranym terminem.

- **Dlaczego teraz:** Bliski termin zaliczenia jest naturalnym momentem, by przetestować narzędzie pomagające zamienić „muszę się uczyć” na konkretną, krótką sesję.
- **Odbiorca:** Studenci odkładający naukę języka do czasu przed kolokwium.
- **Przewaga solo-dev:** Prosta logika planowania i wpisywanie treści przez użytkownika; brak potrzeby generatywnego AI, płatnych API czy integracji z uczelnią.
- **Monetyzacja do sprawdzenia:** Jednorazowy dostęp do planu dla jednego zaliczenia lub bezpłatny projekt uczelniany. Płatną wersję warto rozważyć dopiero po potwierdzeniu powtarzalnego problemu.

**[RISKS]**
- To może być funkcja, a nie samodzielny produkt.
- Użytkownicy mogą pozostać przy kalendarzu, fiszkach lub własnych notatkach.
- Nie należy obiecywać wyników w nauce; produkt organizuje ćwiczenia, nie gwarantuje zapamiętania.

### 5. SetCheck — kontrola objętości planu treningowego

**One-liner:** Użytkownik wpisuje ćwiczenia i serie tygodniowego planu, a narzędzie pokazuje przejrzyste podsumowanie objętości według grup mięśniowych i wskazuje, co warto samodzielnie zweryfikować.

- **Dlaczego teraz:** Treści o treningu „science-based” są łatwo dostępne, ale przełożenie ich na własny plan może być trudne. To hipoteza problemu do sprawdzenia wśród osób układających własne plany.
- **Odbiorca:** Początkujący i średnio zaawansowani ćwiczący siłowo, którzy układają lub modyfikują własny plan.
- **Przewaga solo-dev:** MVP może być kalkulatorem z ręcznie wpisywanymi seriami, transparentnymi założeniami i odnośnikami do źródeł. Nie wymaga kont, generatywnego AI ani integracji z urządzeniami.
- **Monetyzacja do sprawdzenia:** Bezpłatne narzędzie do walidacji; później jednorazowy zakup rozszerzonych szablonów lub płatna wersja dla trenerów, jeśli rozmowy potwierdzą oszczędność czasu.

**[RISKS]**
- „Objętość” nie opisuje całego jakościowego planu, a liczenie serii może być mylące bez jasnych założeń.
- Potrzebna jest rzetelna, czytelna metoda i źródła; nie przedstawiać wyniku jako diagnozy ani gwarancji efektów.
- Gotowość osób ćwiczących do zapłaty za kalkulator jest nieznana.

### 6. Plateau Notes — dziennik do analizy zastoju w ćwiczeniach

**One-liner:** Dziennik treningowy zestawia wyniki, regularność i krótką ocenę wysiłku, aby ułatwić użytkownikowi zauważenie, co zmieniło się przed zastojem.

- **Dlaczego teraz:** Osoba ćwicząca może mieć dane w kilku notatkach, ale nie widzieć prostego związku między regularnością a postępem; sprawdzenie tej frustracji jest tańsze niż budowa kolejnej dużej aplikacji fitness.
- **Odbiorca:** Osoby początkujące i średnio zaawansowane prowadzące trening siłowy bez stałego trenera.
- **Przewaga solo-dev:** Można zacząć od ręcznego logowania kilku ćwiczeń i podsumowania trendu. Pierwszą wersję da się przetestować jako arkusz lub prostą stronę zapisującą dane lokalnie.
- **Monetyzacja do sprawdzenia:** Jednorazowa opłata za prosty dziennik albo tani plan dla użytkowników utrzymujących regularny trening; dopiero wywiady pokażą, czy to lepsze od darmowych arkuszy.

**[RISKS]**
- Rynek dzienników treningowych jest zatłoczony; samo zapisywanie serii nie jest przewagą.
- Analiza może błędnie sugerować przyczynę zastoju. W MVP pokazuj dane i pytania do refleksji, nie automatyczne zalecenia treningowe.
- Retencja może być niska, jeśli wpisywanie treningu jest uciążliwe.

### 7. PlanCheck dla trenerów — szybki przegląd planu przed wysłaniem

**One-liner:** Niezależny trener wpisuje strukturę planu klienta, a narzędzie generuje czytelny raport kontrolny z wybranych parametrów i pytań do ponownego sprawdzenia.

- **Dlaczego teraz:** Trenerzy często przygotowują plany w dokumentach lub arkuszach; hipotezą jest, że ręczna kontrola powtarzalnych elementów planu zabiera im czas.
- **Odbiorca:** Trenerzy personalni i trenerzy online pracujący samodzielnie, nie duże siłownie.
- **Przewaga solo-dev:** Jedna funkcja dla jednego procesu. Start od formularza i eksportu raportu, bez bazy ćwiczeń, aplikacji mobilnej czy automatycznego „AI coacha”.
- **Monetyzacja do sprawdzenia:** Pilotaż z kilkoma trenerami, a następnie test opłaty miesięcznej, jeśli narzędzie jest używane przy kolejnych planach.

**[RISKS]**
- Trenerzy mogą nie ufać automatycznej ocenie; raport powinien ujawniać reguły i nie udawać autorytetu naukowego.
- Potrzebna jest wiedza domenowa do zaprojektowania sensownych kontroli i rzetelnych odnośników.
- Możliwe, że obecne arkusze i szablony są wystarczające — sprawdzić to przed kodowaniem.

### 8. Tydzień treningowy — krótki raport realizacji planu dla trenera

**One-liner:** Klient trenera po treningu zaznacza wykonanie planu i trudność sesji, a trener dostaje tygodniowe podsumowanie odstępstw i brakujących odpowiedzi.

- **Dlaczego teraz:** Przy pracy zdalnej trener może nie wiedzieć, czy plan jest realizowany; należy sprawdzić, czy brak tej informacji rzeczywiście utrudnia mu prowadzenie klientów.
- **Odbiorca:** Trenerzy siłowi online z niewielką liczbą klientów, którzy dziś zbierają informacje przez wiadomości lub arkusze.
- **Przewaga solo-dev:** Minimalny przepływ: plan tygodnia, krótki formularz po treningu, zestawienie dla trenera. Można rozpocząć od pilotażu z jednym trenerem i kilkoma klientami.
- **Monetyzacja do sprawdzenia:** Opłata od trenera za aktywnego klienta lub mały abonament; najpierw sprawdzić, czy raport oszczędza czas w porównaniu z obecnym sposobem pracy.

**[RISKS]**
- Ryzyko wejścia w kategorię pełnych platform dla trenerów, które mają znacznie szersze funkcje.
- Produkt zależy od tego, czy klienci będą regularnie wypełniać formularz.
- Dane o treningu i samopoczuciu wymagają ostrożnego przechowywania; minimalizować zbierane informacje i nie składać obietnic zdrowotnych.

## Wstępny filtr Solo-Dev

Ocena jest jakościowa i dotyczy łatwości pierwszego testu, nie potwierdzonego popytu.

| Pomysł | Niski koszt pierwszego testu | Wyraźny odbiorca | Powód do zapłaty do sprawdzenia | Główna przeszkoda |
|---|---|---|---|---|
| Sylabus Sprint | wysoki | studenci konkretnego kursu | niski / sezonowy | substytuty w postaci fiszek |
| TutorLink | wysoki | niezależni lektorzy | średni, jeśli oszczędza czas | darmowe quizy i tarcie wdrożenia |
| Mów na obronie | wysoki | studenci przed wystąpieniem | jednorazowy | niska częstotliwość użycia |
| Powtórz przed kolokwium | wysoki | studenci przed zaliczeniem | niepewny | może być tylko funkcją |
| SetCheck | wysoki | osoby układające plan | niepewny | wiarygodność założeń |
| Plateau Notes | wysoki | samodzielnie trenujący | niski / niepewny | zatłoczone dzienniki |
| PlanCheck dla trenerów | średni | trenerzy personalni/online | potencjalnie powtarzalny | zaufanie do reguł |
| Tydzień treningowy | średni | trenerzy online | potencjalnie powtarzalny | zaangażowanie klientów |

## Rekomendacja na start

Do projektu akademickiego najłatwiej przetestować **Sylabus Sprint**: możesz dotrzeć do studentów ze swojego otoczenia, użyć materiału z jednego kursu, zbudować prototyp bez płatnych API i sprawdzić go przed zaliczeniem. To rekomendacja dotycząca łatwości testu, a nie dowód, że powstanie rentowny SaaS.

Jeśli ważniejszy jest potencjał płatnego zastosowania, sprawdź najpierw **TutorLink** lub **PlanCheck dla trenerów** — rozmowy z lektorami/trenerami powinny poprzedzić budowę. Jeśli szczególnie interesuje Cię trening oparty na dowodach, **SetCheck** jest najmniejszym prototypem, ale wymaga starannie opisanych założeń i źródeł.

### Najtańszy test przed kodowaniem

1. Wybierz jeden pomysł i jedną grupę odbiorców.
2. Przeprowadź krótkie rozmowy o ostatnim konkretnym przypadku problemu, nie pytając wyłącznie „czy używał(a)byś takiej aplikacji?”.
3. Przygotuj makietę lub ręcznie obsłużony prototyp z jednym przepływem.
4. Sprawdź, czy odbiorcy wracają do rozwiązania albo deklarują konkretną gotowość do zapłaty.
5. Dopiero wtedy oceń zakres MVP i koszt utrzymania.

## [RISKS] — czerwone flagi całego zestawu

- Żaden pomysł nie ma jeszcze potwierdzonego problemu, popytu ani gotowości do zapłaty.
- Aplikacje B2C dla studentów mogą mieć niską skłonność do płacenia i sezonowe użycie.
- Funkcje językowe i fitness łatwo skopiować; wąski odbiorca i dostęp do użytkowników są ważniejsze niż liczba funkcji.
- W fitness trzeba odróżniać narzędzie do organizacji informacji od spersonalizowanej porady treningowej. Prototyp nie powinien diagnozować ani gwarantować efektów.
- Użycie AI w czasie działania produktu może zwiększyć koszt, złożoność i ryzyko błędnych odpowiedzi. Żaden z pierwszych prototypów go nie wymaga.

## Następny krok

Wybierz jeden pomysł, a następnie wykonaj procedurę **`ice-ranking`**, by porównać opcje według wpływu, pewności i łatwości, albo **`kill-the-idea`**, by krytycznie przetestować wybraną koncepcję przed budową. Przy obecnym braku danych rynkowych warto zacząć od kilku rozmów z odbiorcami.

---

# Runda 2 — pomysły oparte na Twoich doświadczeniach

## Nowe informacje z wywiadu

- Uczysz się niemieckiego na poziomie A2/B1. Największym wyzwaniem jest utrzymanie poziomu bez codziennego kontaktu z językiem; korzystałaś z lekcji online z native speakerami i korepetytorami.
- Trenujesz siłowo. Zauważasz, że część osób wolałaby samodzielnie ułożyć skuteczny plan bez zbędnej objętości i powtarzających się ćwiczeń; początkującym może też brakować pewności, jak wykonywać ćwiczenia.
- Lubisz wyszukiwać podobne ubrania po zdjęciu, m.in. przez Google i Vinted.
- Preferujesz narzędzie używane na co dzień, nie tylko jednorazową prezentację.

Poniższe propozycje są nową rundą — nie zakładam, że poprzednie rozwiązania Cię zainteresowały. Szczególnie w fitnessie narzędzie może pokazywać strukturę i źródła, ale nie powinno udawać indywidualnej porady medycznej ani gwarantować efektów.

## Pomysły

### 1. Deutsch dazwischen — niemiecki między lekcjami

**One-liner:** Po lekcji użytkowniczka dodaje kilka zdań lub zwrotów, a aplikacja układa z nich krótkie powtórki na kolejne dni, żeby materiał nie znikał do następnej lekcji.

- **Dlaczego warto sprawdzić:** To bezpośrednio dotyka problemu utrzymania poziomu bez codziennego otoczenia językowego.
- **Odbiorca:** Osoby uczące się niemieckiego na A2–B1 z korepetytorem lub w kursie, ale bez regularnej praktyki na co dzień.
- **Przewaga solo-dev:** Pierwsza wersja nie potrzebuje AI ani native speakerów — tylko własne zdania, harmonogram powtórek i krótki quiz; można zacząć od przechowywania danych lokalnie.
- **Monetyzacja do sprawdzenia:** Darmowy test z uczącymi się; później niewielka opłata za historię postępów lub więcej zestawów, jeśli użytkownicy wracają do narzędzia.

**[RISKS]**
- Może być postrzegane jako kolejna aplikacja z fiszkami; przewagą musi być osadzenie powtórek w materiale z własnych lekcji.
- Wpisywanie zdań może być zbyt uciążliwe. Sprawdzić, czy użytkownik woli ręcznie wklejać materiał czy korzystać z gotowego szablonu po lekcji.
- Sama regularność nie gwarantuje utrzymania umiejętności mówienia.

### 2. Sprechminute — codzienna minuta mówienia

**One-liner:** Jedno krótkie pytanie lub scenariusz dziennie zachęca uczącą się osobę do nagrania minutowej odpowiedzi po niemiecku i samodzielnej oceny płynności oraz brakujących słów.

- **Dlaczego warto sprawdzić:** Rozwiązuje inną część problemu niż fiszki — brak okazji, by aktywnie przywołać język i mówić między lekcjami.
- **Odbiorca:** Osoby na A2–B1, które rozumieją więcej, niż są w stanie spontanicznie powiedzieć.
- **Przewaga solo-dev:** MVP to zestaw dobrze dobranych promptów, timer, opcjonalne nagranie lokalne i prosta samoocena. Nie musi oceniać wymowy przez AI.
- **Monetyzacja do sprawdzenia:** Pakiet tematycznych scenariuszy lub darmowy pilotaż. Subskrypcja ma sens dopiero, jeśli użytkownicy faktycznie ćwiczą wielokrotnie w tygodniu.

**[RISKS]**
- Użytkownik może czuć się niezręcznie, mówiąc sam do telefonu.
- Bez informacji zwrotnej część osób może nie widzieć wartości; automatyczna korekta wymaga dodatkowego kosztu i może wprowadzać w błąd.
- Trzeba odróżnić produkt od listy promptów, którą łatwo zastąpić darmową treścią.

### 3. Lekcja → tydzień — zamiana notatek korepetytora w plan praktyki

**One-liner:** Po lekcji użytkownik wpisuje temat i kilka rzeczy, które sprawiły trudność; aplikacja pomaga rozłożyć krótką praktykę na dni do kolejnego spotkania.

- **Dlaczego warto sprawdzić:** Bazuje na doświadczeniu lekcji online i rozwiązuje lukę między spotkaniami, zamiast próbować zastąpić korepetytora.
- **Odbiorca:** Osoby uczące się z korepetytorem, które chcą wykorzystać czas między sesjami, ale nie wiedzą, co konkretnie powtarzać.
- **Przewaga solo-dev:** Wąski workflow: notatka po lekcji, własny cel tygodniowy, przypomnienie i krótki check-in. Można zweryfikować prototypem formularza i e-maila.
- **Monetyzacja do sprawdzenia:** Wersja dla ucznia lub pakiet dla lektora, który chce przekazywać prosty plan pracy domowej; najpierw sprawdzić rozmowami, kto odczuwa większy problem i kto płaci.

**[RISKS]**
- Nakłada się z narzędziami korepetytorów i może być zbyt prostą funkcją kalendarza.
- Codzienne przypomnienia mogą irytować, jeśli plan wymaga zbyt wiele pracy.
- Generowanie treści przez AI nie jest konieczne do sprawdzenia podstawowej hipotezy.

### 4. Plan bez duplikatów — kontrola nakładania się ćwiczeń

**One-liner:** Ćwicząca osoba wpisuje swój tygodniowy plan, a narzędzie pokazuje, które ćwiczenia obciążają podobne grupy mięśniowe lub powtarzają podobny wzorzec ruchu.

- **Dlaczego warto sprawdzić:** Odpowiada na konkretną frustrację: samodzielnie ułożony plan może zawierać podobne ćwiczenia bez jasnego powodu.
- **Odbiorca:** Osoby początkujące i średnio zaawansowane układające własny plan siłowy.
- **Przewaga solo-dev:** Wąski kalkulator oparty na jawnie opisanej, ręcznie przygotowanej klasyfikacji ćwiczeń; bez automatycznego generowania planu i bez integracji z zegarkami.
- **Monetyzacja do sprawdzenia:** Bezpłatny prototyp do walidacji; możliwy jednorazowy zakup rozszerzonego raportu lub szablonów, jeśli użytkownicy uznają analizę za użyteczną.

**[RISKS]**
- Ćwiczenia mogą angażować różne mięśnie zależnie od techniki, zakresu ruchu i osoby; klasyfikacja jest uproszczeniem.
- „Nakładanie” nie zawsze oznacza zbędność. Raport powinien pokazywać przesłanki, nie automatycznie usuwać ćwiczenia.
- Baza ćwiczeń wymaga starannego opracowania i wiarygodnych źródeł.

### 5. Plan Minimum — prosty plan z ograniczeniami użytkownika

**One-liner:** Użytkownik wybiera liczbę dni, dostępny sprzęt, czas na trening i preferowane ćwiczenia, a narzędzie składa plan z małej, opisanej biblioteki wariantów.

- **Dlaczego warto sprawdzić:** Osoby, które nie chcą kupować planu, mogą potrzebować przejrzystego punktu startu i sposobu dopasowania go do własnych warunków.
- **Odbiorca:** Osoby początkujące lub wracające do siłowni, które chcą samodzielnie trenować, ale gubią się w nadmiarze opcji.
- **Przewaga solo-dev:** MVP można ograniczyć do jednego celu, kilku gotowych wariantów i przejrzystych reguł wyboru; bez AI, społeczności, śledzenia diety i zaawansowanej analityki.
- **Monetyzacja do sprawdzenia:** Test darmowego generatora z płatnymi wariantami lub jednorazowym zakupem. Nie zakładać subskrypcji, dopóki nie będzie powodu do częstego powrotu.

**[RISKS]**
- To najbardziej kuszący, ale też najbardziej ryzykowny zakres: indywidualizacja zwiększa liczbę przypadków i odpowiedzialność za jakość planu.
- Istnieją darmowe plany i generatory; użytkownik musi dostać konkretną korzyść ponad listę ćwiczeń.
- Bez walidacji nie należy tworzyć obietnic o „optymalnym” planie ani „najlepszym” doborze.

### 6. Pierwsze powtórzenie — przewodnik po ćwiczeniach dla początkujących

**One-liner:** Użytkownik wybiera ćwiczenie, a dostaje krótką kartę z przygotowaniem, kilkoma najważniejszymi wskazówkami, typowymi błędami i prostszą alternatywą.

- **Dlaczego warto sprawdzić:** Niepewność przy nowym ćwiczeniu może powstrzymywać początkującego przed realizacją planu.
- **Odbiorca:** Osoby zaczynające trening siłowy, które nie mają stałego wsparcia trenera na sali.
- **Przewaga solo-dev:** Można zacząć od niewielkiego zestawu ćwiczeń i materiałów przygotowanych z wiarygodnych źródeł; bez automatycznej analizy nagrania i bez rozbudowanego planera.
- **Monetyzacja do sprawdzenia:** Wersja darmowa jako narzędzie pozyskiwania użytkowników; później pakiet dla trenerów lub płatne kolekcje, jeśli okażą się przydatne.

**[RISKS]**
- Darmowe filmy instruktażowe są łatwo dostępne i mogą wystarczyć.
- Tekstowa karta nie zastąpi obserwacji techniki przez kompetentnego trenera.
- Treść trzeba opracować ostrożnie i nie przedstawiać jej jako diagnozy ani gwarancji bezpiecznego wykonania.

### 7. Zamień ćwiczenie — alternatywa na sprzęt, którego akurat nie ma

**One-liner:** Użytkownik wybiera ćwiczenie z planu i dostępny sprzęt, a narzędzie pokazuje kilka podobnych wariantów z wyjaśnieniem, co jest zbliżone, a co się zmienia.

- **Dlaczego warto sprawdzić:** W zatłoczonej siłowni lub w domu plan może być trudny do wykonania z powodu braku konkretnego sprzętu.
- **Odbiorca:** Osoby trenujące na siłowni o zmiennym obłożeniu albo ćwiczące czasem w domu.
- **Przewaga solo-dev:** Jedna wyszukiwarka oparta na ręcznie przygotowanym mapowaniu ćwiczeń i sprzętu. Można przetestować nawet jako prostą tabelę mobilną.
- **Monetyzacja do sprawdzenia:** Bezpłatne narzędzie lub pakiet offline; płatność jest niepewna, jeśli użytkownicy potrzebują zamiany tylko okazjonalnie.

**[RISKS]**
- „Podobny” ruch nie musi dawać identycznego bodźca; powody wyboru zamiennika trzeba pokazać.
- Użycie może być zbyt sporadyczne dla SaaS.
- Treść wymaga rzetelnej weryfikacji, ale jej zakres jest mniejszy niż w pełnym generatorze planów.

### 8. Vinted Fit Notes — porównanie wymiarów ubrań z drugiej ręki

**One-liner:** Użytkownik zapisuje wymiary ubrań, które już dobrze na nim leżą, i porównuje je z ręcznie wpisanymi wymiarami rzeczy znalezionych w ogłoszeniach.

- **Dlaczego warto sprawdzić:** Zdjęcie pomaga znaleźć podobny styl, ale nie odpowiada samo na pytanie, czy konkretna rzecz będzie pasować.
- **Odbiorca:** Osoby często kupujące odzież z drugiej ręki online, które chcą ograniczyć nietrafione zakupy.
- **Przewaga solo-dev:** MVP nie musi wyszukiwać obrazem ani integrować się z Vinted. Użytkownik ręcznie wpisuje wymiary lub link do ogłoszenia, a aplikacja porównuje je z jego własnym punktem odniesienia.
- **Monetyzacja do sprawdzenia:** Darmowy prototyp; później niewielka jednorazowa opłata za większą szafę wymiarów. Popyt i częstotliwość użycia są nieznane.

**[RISKS]**
- Sprzedający często nie podają wymiarów, a porównanie nie uwzględnia kroju, elastyczności materiału ani preferowanego luzu.
- Wpisywanie wymiarów może być większym wysiłkiem niż potencjalna oszczędność.
- Samo wyszukiwanie podobnych zdjęć jest już dostępne w dużych narzędziach; nie warto próbować budować własnego wyszukiwania obrazem jako pierwszej wersji.

## Filtr drugiej rundy

| Pomysł | Pierwszy test bez kosztów | Potencjał codziennego użycia | Główna niewiadoma |
|---|---|---|---|
| Deutsch dazwischen | wysoki | średni / wysoki, jeśli powtórki są krótkie | czy wpisywanie materiału po lekcji nie zniechęca |
| Sprechminute | wysoki | potencjalnie wysoki | czy użytkownicy będą mówić samodzielnie bez feedbacku |
| Lekcja → tydzień | wysoki | średni | czy plan między lekcjami jest realnym problemem |
| Plan bez duplikatów | wysoki | raczej okazjonalne | czy analiza planu jest wystarczająco wiarygodna |
| Plan Minimum | średni | potencjalnie średni | zakres i zaufanie do rekomendacji |
| Pierwsze powtórzenie | wysoki | okazjonalne | czy użytkownicy wybiorą aplikację zamiast filmów |
| Zamień ćwiczenie | wysoki | okazjonalne | jak często brakuje sprzętu |
| Vinted Fit Notes | średni | okazjonalne | czy użytkownicy mają wymiary ogłoszeń i zapiszą własne |

## Rekomendacja drugiej rundy

Najlepszy punkt wyjścia do **małego, codziennego prototypu** to **Sprechminute** albo **Deutsch dazwischen**. Oba wynikają z Twojego doświadczenia, można je sprawdzić bez płatnych usług i od razu przetestować na kilku osobach uczących się niemieckiego. Wybór między nimi zależy od tego, czy większym problemem jest mówienie, czy zapominanie materiału po lekcji.

Najbliżej Twojej własnej koncepcji fitness jest **Plan bez duplikatów** jako pierwszy, ograniczony krok przed generatorem planów. Pozwala sprawdzić, czy użytkownik rzeczywiście chce audytować własny plan, zanim weźmiesz na siebie trudniejszą odpowiedzialność za automatyczne układanie treningu.

W modzie **Vinted Fit Notes** jest celowo prostsze niż wyszukiwarka po zdjęciu: nie konkuruje z Google Lens ani nie opiera się na dostępie do API platformy. Najpierw należałoby sprawdzić, czy dopasowanie rozmiaru jest problemem równie częstym i bolesnym jak samo znajdowanie podobnych rzeczy.

## Proponowany test bez budowania aplikacji

Przez tydzień użyj własnego mini-prototypu:

1. Dla niemieckiego: zapisuj zwroty po lekcji i codziennie wykonuj jedną minutową odpowiedź albo krótką powtórkę.
2. Dla treningu: weź jeden istniejący plan i ręcznie oznacz ćwiczenia według grup mięśniowych oraz wzorca ruchu; sprawdź, czy wynik ujawnia coś przydatnego.
3. Dla ubrań: zapisz wymiary dwóch ubrań, które dobrze leżą, i porównaj je z kilkoma realnymi ogłoszeniami.
4. Zanotuj, do którego testu wróciłaś bez przymusu i który wynik faktycznie zmienił Twoją decyzję.

**Następny krok:** zamiast od razu budować SaaS, wybierz problem, który chciałabyś sama rozwiązywać kilka razy w tygodniu. Potem można zrobić `ice-ranking` tylko dla 2–3 finalistów albo uruchomić `kill-the-idea` dla najbardziej kuszącego.

**Pytanie kluczowe:** Który problem najchętniej przetestowałabyś przez tydzień na sobie: utrzymanie niemieckiego, kontrolę własnego planu siłowego czy dopasowanie ubrań z drugiej ręki?
