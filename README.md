# Projekty
## Netflix - analiza produkcji w 2025

Celem analizy będzie zbadanie struktury produkcji pod względem daty produkcji, gatunku, czasu trwania oraz zróżnicowania językowego

### Oczyszczenie i przygotowanie danych
Dane zostały pobrane ze strony internetowej i przetworzone przy pomocy Power Query.
Wyodrębniono cztery tabele. Następnie sprawdzono poprawność danych i typów danych.
Ujednolicono strukturę czterech tabel poprzez zmienienie kolejności kolumn. w tabeli 2 dodano kolumnę genre 
Potem połączono wszystkie tabele w jedną.

### Dodanie nowych kolumn
Dodano nową kolumnę Runtime_min, która  zamienia czas trwania filmu na wartości liczbowe.
Dodano nową kolumnę Runtime_segment, która zamienia czas trwiania produkcji na 5 segmentów 0-30, 31-60,61-90,91-120, 120+
Z powodu różnorodności gatunków dodano nową kolumnę Genre_basic, która przyporządkowuje produkcjom gatunek z wymienionych Romantic comedy,Comedy, Thriller, Drama,Documentary. Natomiast dla pozostałych gatunków utworzono katerogie Others.

### Opis projektu
Projekt zawiera 4 karty Główna, Gatunki, Języki, Czas_trwania

#### Karta Główna 
Przedstawia ogólne i najważniejsze informacje i wnioski dotyczące tego zbioru danych. Z tej karty można dowiedzieć się że w 2025 roku Netlix wyprodukował 191 różnych produkcji. Obejmowały one aż 58 różnych gatunków . Natomiast średni czas trwania produkcji wynosi 105 min. Zaś ilość jezyków  produkcji wynosiła 24.
Poniżej znajdują się cztery wykresy które pokazują ilość produkcji w podziale na miesiące, gatunki, języki i czas trwania. 
Na podstawie tych czterech wykresów możemy wyciągnąć następujące wnioski:
1. Najwięcej produkcji wydano w grudniu i było ich 31, natomiast najmniej w styczniu i czerwcu tylko 8.
2. Najpopularniejszym gatunkiem produkcji były filmy dokumentalne i było ich 51.
3. Najpowszechniejszym językiem produkcji był język angielski. 
4. Czas trwania produkcji najczęściej znajdował się w przedziale 91-120 minut.

#### Karta Gatunki
Pokazuje bardziej szczegółowiej właśnie gatunki pod względem miesiąca powstania oraz bardziej szczegółowe gatunki produkcji
Po lewej stronie mamy dwie tabele przestawne które pokazują sumę poszczególnych gatunków oraz tabele która prezentuje róznież podział na bardziej szczegółowe gatunki. na środku jest wykres podział produkcji na gatunki. poniżej mamy linie czasu przy pomocy której możemy filtrować dane. po prawej stronie mamy tabele przestawna która pokazuje ilość produkcji w rozbiciu na miesiące. a poniżej mamy fragmentator który pozwala filtrować dane według kategorii. Filtrowanie pozwala wybierać konkretne gatunki i konkretne okresy co pozwala na bardziej szczegółową i głębszą analizę.


#### Karta Języki
Daje szersze i głębsze możliwości analizy języków produkcji pod względem miesięcy jak różnież gatunków. Po lewej stronie umiejscowiono dwie tabele przestawne pokazujące podział produkcji na gatunki jak również języki. Na środku jest wykres który przedstawia języki produkcji. Zaś po prawej stronie mamy oś czasu za pomocą które możemy filtrować dane jak również 3 fragmentatory które też pozwalają na filtrowanie danych. Wszystkie fragmentatory jak również oś czasu są połączone z wykresem i tabelami przestawnymi.


#### Karta Czas_trwania
Prezentuje czas trwania produkcji według miesięcy, gatunków i języków. jak również pokazuje tytuły produkcji przy wybranych parametrach. W centralnej części znajduje się wykres pokazujący podział produkcji według czasu trwania na segmenty 0-30, 31-60, 61-90, 61-120, 120+. natomiast po lewej stronie mamy dwie tabele przestawne pokazujące produkcje w podziale na gatunki oraz czas trwanie. poniżej jest oś czasu za pomocą której można filtrować dane. Pod głównym wykresem na środku mamy dwa fragmentatory które pozwalają filtrować gatunki i języki. Po prawej stronie mamy tabele przestawną z tytułami produkcji dla konkretnych zaznaczonych warunków. 
Wszystkie obiekty do filtrowania są połączone za tabelami prestawnymi i wykresem, tak jak to było w poprzednich kartach.



## Wnioski
Ilość produkcji była największa w grudniu i wynosiła 31. zaś najmniejsza w styczniu i czerwcu tylko 8. Nie można zaobserwować wyraźnego trendu co do ilości produkcji. średnia ilość produkcji na miesiąc wyniosła 16. Sześć miesięcy było poniżej średniej i sześć powyżej. 

Najpopularniejszym gatunkiem produkcji były filmy dokumentalne i było ich 51. Następnie Inne z iloscią 36, potem dramaty z liczbą 33, następnie komedie 26, komedie romantyczne 23 i thrillery 22. 
Pomimo tego że filmy dokumentalne zajmowały pod względem liczebności pierwsze miejsce tylko w sześciu miesiącach to pod względem liczebności zajmują i tak pierwsze miejsce

Inaczej sytuacja się ma z językami. Język angielski króluje znacznie ponad innymi językami. Taka sytuacja powtarza się także w każdym z miesięcy. Różnież język angielski jest najpopularniejszy we wszystkich kategoriach produkcji oprócz jednej. Wyjątek stanowią dramaty gdzie język angielski doczekał się 6 produkcji i  został pobity przez język hiszpański z 7 produkcjami.

Czas trwania produkcji w przedziale 91-120 min przoduje w każdym z miesięcy 2025 roku. Również ten przedział przoduje dla 10 języków produkcji. Także przedział ten jest najbardziej liczny dla wszystkich gatunków produkcji.
