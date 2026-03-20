# Waluty_i_zloto
Ten projekt to interaktywny dashboard stworzony w programie Power BI, służący do analizy historycznych cen złota w powiązaniu z kursami głównych walut obcych (EUR, USD, CHF, GBP).

Głównym celem raportu jest umożliwienie użytkownikowi śledzenia, jak zmieniała się cena złota z perspektywy różnych walut, ocena historycznej siły polskiego złotego (PLN) oraz symulacja siły nabywczej – czyli sprawdzenie, ile gramów złota można było kupić za określony budżet w wybranym dniu.

![Panel do sterowania](Zrzuty_ekranu/panel.png)

## Główne Funkcjonalności

![Panel do sterowania](Zrzuty_ekranu/wykres_1.png)
* Dynamiczny wybór waluty: Użytkownik może przełączać się między walutami (CHF, EUR, GBP, USD) za pomocą dedykowanego panelu bocznego. Wszystkie wykresy automatycznie dostosowują do niej swoje wartości i tytuły.

* Analiza ceny złota: Wykres liniowy prezentujący historyczną cenę 1 grama złota w przeliczeniu na wybraną walutę obcą.

![Panel do sterowania](Zrzuty_ekranu/wykres_2.png)

* Analiza siły PLN: Wykres obrazujący wartość 1 złotego (PLN) w relacji do wybranej waluty obcej w zadanym przedziale czasu.

![Panel do sterowania](Zrzuty_ekranu/wykres_3.png)

* Symulator budżetu: Interaktywny suwak "Budżet do kupna złota w PLN". Użytkownik ustala kwotę, a dolny wykres przelicza i pokazuje, ile gramów złota można było za nią kupić w danym dniu.

* Zaawansowane etykiety narzędzi (Custom Tooltips): Po najechaniu na wykres ceny złota pojawia się szczegółowy opis tekstowy zawierający datę, przeliczoną cenę w walucie, bazową cenę NBP w PLN oraz dokładny kurs wymiany z tego dnia.

* Dedykowane dymki dla wykresu siły waluty oraz wykresu budżetowego, jasno tłumaczące kontekst danych (np. "Dnia 16.05.2025 za 12000 PLN można było kupić 30,9414 gram złota").

* Filtrowanie czasu: Przejrzysty suwak daty pozwalający na zawężenie analizy do konkretnego okresu

## Model Danych

![model danych](Zrzuty_ekranu/model_danych.png)
Projekt opiera się na relacyjnym modelu danych (zbliżonym do schematu gwiazdy), w którym wydzielono:

* Tabele Faktów: Fact_Gold (zawierająca datę i cenę złota w PLN) oraz Fact_Currencies (zawierająca notowania kursów walut).

* Tabele Wymiarów: Date (tabela kalendarza) połączona relacjami z obiema tabelami faktów oraz Currency (słownik walut).

* Parametry: Budzet_PLN – tabela, obsługująca suwak na raporcie.

* Miary DAX (_Miary): Oddzielny folder/tabela przechowująca wszystkie kalkulacje DAX, co zapewnia porządek w modelu (m.in. dynamiczne tytuły, miary do dymków, przeliczenia walutowe).

## Jak korzystać z raportu?
1. Wybierz interesującą Cię walutę z lewego panelu (np. USD).

2. Za pomocą suwaka dat na górze ekranu dostosuj zakres czasowy.

3. Wpisz lub przesuń suwak "Budżet do kupna złota w PLN", aby określić kwotę inwestycji.

4. Najedź kursorem na dowolny punkt na wykresach, aby odczytać szczegółowe, dynamicznie generowane podsumowanie dla konkretnego dnia.
