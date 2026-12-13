# ICP Persona: plan treningowy dopasowany do czasu i sprzętu

## Status analizy

To roboczy profil użytkownika opracowany na podstawie koncepcji projektu. Nie został potwierdzony wywiadami ani testami. Nie przypisujemy personie nieznanych danych demograficznych, budżetu ani gotowości do zapłaty.

## ICP Card

- **Kto:** osoba początkująca lub średniozaawansowana, ćwicząca samodzielnie na siłowni.
- **Kontekst:** ma określony limit czasu, wybiera sprzęt przed treningiem, a czasem napotyka zajęte stanowisko.
- **Cel:** szybko dostać wykonalny plan i móc zmienić ćwiczenie bez układania całego treningu od nowa.
- **Główna hipoteza bólu:** użytkownik traci czas lub pewność, co robić dalej, gdy planowane ćwiczenie nie jest dostępne albo nie mieści się w czasie.
- **Kryteria użyteczności:** prosty dobór planu, zrozumiałe ćwiczenia, zamiennik oparty na dostępnej puli sprzętu i łatwy zapis wyniku.
- **Status gotowości do zapłaty:** nieustalony; poza zakresem projektu zajęciowego.

## Robocza persona

### Osoba ćwicząca samodzielnie

Osoba trenująca na siłowni, która może być początkująca i potrzebować prostych wskazówek albo mieć już podstawowe doświadczenie i chcieć urozmaicić rutynę. Nie zawsze ma tyle czasu, ile zakładał pierwotny plan. Jeśli maszyna jest zajęta, chce szybko zdecydować, czy poczekać, pominąć ćwiczenie, czy wykonać alternatywę.

Persona jest celowo opisana przez sytuację i zadanie, nie przez fikcyjny wiek, zawód, dochód czy miejsce zamieszkania.

## Potrzeby i hipotezy problemów

Oceny są orientacyjnymi hipotezami do planowania prototypu. **Confidence jest niskie**, ponieważ nie przeprowadzono badań użytkowników.

| Hipoteza problemu | Kiedy się pojawia | Wpływ (1–10) | Pewność (1–10) | Łatwość rozwiązania (1–10) | Priorytet orientacyjny* |
|---|---|---:|---:|---:|---:|
| Trudno szybko ułożyć trening mieszczący się w dostępnym czasie | Przed treningiem lub gdy plan dnia się zmienia | 8 | 3 | 8 | 192 |
| Zaplanowane stanowisko jest zajęte i użytkownik nie wie, czym je zastąpić | W trakcie sesji | 8 | 2 | 6 | 96 |
| Początkujący nie wie, które ćwiczenia wybrać dla wybranego obszaru | Podczas układania planu | 7 | 2 | 7 | 98 |
| Użytkownik chce urozmaicić dotychczasowy plan, ale nie chce wybierać losowo | Przy zmianie rutyny | 5 | 1 | 7 | 35 |
| Trudno zapamiętać wykonane serie, powtórzenia i odczuwaną trudność | Podczas i po treningu | 5 | 1 | 8 | 40 |

`* Priorytet orientacyjny = wpływ × pewność × łatwość.` To heurystyka robocza, nie pomiar popytu; niska pewność ogranicza wiarygodność rankingu.

## Założenia do prototypu

1. Jedna osoba może być odbiorcą aplikacji — nie trzeba od razu tworzyć funkcji społecznościowych ani klubowych.
2. Wybór poziomu powinien zmieniać złożoność doboru lub ilość objaśnień, ale nie wymagać dwóch osobnych produktów.
3. Użytkownik sam zaznacza dostępny sprzęt i sam zgłasza zajęte stanowisko.
4. Zamiennik powinien pochodzić wyłącznie z wyposażenia wskazanego jako dostępne.
5. Jeśli baza nie zawiera sensownej alternatywy, aplikacja powinna to powiedzieć zamiast proponować przypadkowe ćwiczenie.
6. Feedback po ćwiczeniu ma być krótki i subiektywny; prototyp nie powinien na jego podstawie automatycznie zalecać obciążeń w sposób sugerujący profesjonalną ocenę.

## Granice profilu

- **W zakresie:** osoby początkujące i średniozaawansowane, trenujące samodzielnie i korzystające z typowego wyposażenia siłowni.
- **Poza zakresem pierwszego prototypu:** osoby szukające rehabilitacji, diagnozy lub planu leczenia; zaawansowane przygotowanie sportowe; personalizacja kliniczna; statusy sprzętu współdzielone przez cały klub.
- **Nieustalone:** dokładny wiek, częstotliwość treningów, najczęściej używana platforma, dotychczasowe aplikacje i gotowość do zapłaty.

## [RISKS]

- Jeden opis obejmujący początkujących i średniozaawansowanych może ukrywać różne potrzeby; na potrzeby zajęć rozwiązujemy to ograniczonym wyborem poziomu, nie rozbudowaną segmentacją.
- Osobista sytuacja z ograniczonym czasem może nie być reprezentatywna dla innych ćwiczących.
- Zakładane problemy i priorytety nie mają potwierdzenia w danych.
- Nie należy używać tej persony jako dowodu wielkości rynku ani gotowości do zakupu.

## Dalszy krok

Ponieważ projekt jest ograniczony do dokumentacji i prototypu na zajęcia, kolejnym praktycznym krokiem jest `mvp-scoping`: przełożyć ten profil na jeden konkretny przepływ i kilka przykładowych scenariuszy. Nie przeprowadzono JTBD ani badań z grupą testową.
