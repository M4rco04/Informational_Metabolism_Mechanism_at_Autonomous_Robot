# Plan projektu: marsjański łazik z odruchami w ciągłym świecie Wumpusa

Podstawa teoretyczna: A. Bielecki, *A Model of Human Activity Automatization as a Basis of Artificial Intelligence Systems*, IEEE Transactions on Autonomous Mental Development, vol. 6, no. 3, 2014 (plik `IEEE_odruch-1.pdf`).

## 1. Koncept

Łazik startuje z bazy, ma dojechać do wyznaczonego celu i wrócić. Po drodze może wpaść do krateru, uderzyć w skałę albo zostać zniszczony przez burzę pyłową, która się przemieszcza. Nie zna mapy. Dostaje tylko `k` zaszumionych odczytów z sensorów i na ich podstawie wybiera ruch.

Łazik ma dwa moduły decyzyjne:

- **Moduł logiczny** to sieć bayesowska. Wnioskuje o zagrożeniach i wybiera manewr o najlepszym bilansie zysku i ryzyka. Decyduje dobrze, ale wolno.
- **Moduł odruchowy** to mała sieć neuronowa. Uczy się na decyzjach sieci bayesowskiej i odpowiada prawie natychmiast, ale tylko w przybliżeniu tak samo.

Na początku steruje sieć bayesowska, a neuronowa uczy się obok. Gdy naśladuje ją wystarczająco dokładnie, przejmuje sterowanie. Sieć bayesowska zostaje wtedy kontrolerem i wraca do sterowania, jeśli odruch zaczyna zawodzić.

**Świat nie czeka, aż łazik się namyśli.** Dopóki nie ma nowej decyzji, łazik wykonuje poprzednią, a burza dalej się porusza. Dlatego dobra decyzja podjęta za późno może być gorsza niż trochę mniej dokładna podjęta od razu.

**Pytanie badawcze:** przy jakim opóźnieniu modułu logicznego i jakiej trudności planszy odruchy dają więcej wygranych niż wnioskowanie?

## 2. Co bierzemy z artykułu

| W artykule | W projekcie |
|---|---|
| Moduł kognitywny `B_cog = P(A, H(K, A))` (rys. 6) | `A` to odczyty sensorów, `K` sieć bayesowska, `H` wybór manewru, `P` procedura zamieniająca manewr na prędkości |
| Moduł odruchowy `S(A, w)`, sieć wielowarstwowa | Sieć neuronowa z wagami `w` |
| Równoważność modułów: `ρ(B_cog, B_ref) ≤ ε` dla każdego bodźca | Zgodność mierzona na ostatnich decyzjach, osobno dla każdego typu sytuacji |
| Uczenie odruchu, steruje moduł kognitywny (rys. 7) | Tryb **LOGIKA** |
| Reakcja zautomatyzowana, moduł kognitywny jako kontroler (rys. 8) | Tryb **ODRUCH** |
| Moduł monitorujący częstość użycia | Licznik typów sytuacji: automatyzujemy tylko te, które się powtarzają |
| Bodziec alarmowy (rys. 4) | Powrót do modułu logicznego w nietypowej sytuacji |
| Sztuczne opóźnienie modułu kognitywnego (gra z czołgami) | Parametr `δ`, główna zmienna eksperymentu |

Artykuł nie używa sieci bayesowskiej: modułem kognitywnym był tam skaner regułowy, a w grze z czołgami około 20 reguł rozmytych. Sieć bayesowska jest naszym wyborem i pasuje do ogólnego schematu z rys. 6. Zastosowanie w robotach autonomicznych autor wskazuje jako kierunek dalszych badań.

### Hipotezy wynikające z artykułu

1. Bez opóźnienia (`δ ≈ 0`) łazik logiczny wygrywa co najmniej tak często jak łazik uczący się odruchów. W artykule koszt nauki się wtedy nie zwrócił.
2. Powyżej pewnego `δ` odruchy dają więcej wygranych.
3. Im trudniejsza plansza, tym bardziej opłacają się odruchy.
4. Odruch jest szybszy o rzędy wielkości. W artykule czas klasyfikacji spadł ze 158 μs do 2,6 μs, a skuteczność wyniosła 94% dla pakietów z robakiem i 97,6% dla czystych.

## 3. Świat gry

### 3.1. Od Wumpusa do Marsa

| Świat Wumpusa | Nasza gra | Co czuje łazik |
|---|---|---|
| Dół | Krater | Nachylenie terenu (odpowiednik „powiewu”) |
| Wumpus | Burza pyłowa, ruchoma | Zapylenie, spadek ciśnienia, wiatr (odpowiednik „zapachu”) |
| Ściana | Skała | Odległość z dalmierza |
| Złoto | Cel misji, np. próbka gruntu | Kierunek i odległość |
| Wyjście | Baza | Kierunek i odległość po pobraniu próbki |
| Siatka pól, tury | Ciągła płaszczyzna, ciągły czas | – |

Zostaje najważniejsza cecha Wumpusa: łazik nie widzi zagrożeń wprost, tylko wnioskuje o nich z pośrednich, niepewnych sygnałów.

### 3.2. Ruch

- Plansza ma 100 × 100 m. Stan łazika to położenie `(x, y)`, kierunek `θ` i prędkość `v`.
- Reakcja łazika to para `(v, ω)`: prędkość jazdy i prędkość skrętu. Przyspieszenie jest ograniczone, więc łazik ma drogę hamowania.
- Świat jest liczony krokiem `dt = 0,02 s`, niezależnie od tempa decyzji.

Prędkości są celowo zawyżone. Prawdziwe łaziki jeżdżą kilka centymetrów na sekundę i przy takim tempie czas reakcji nie miałby znaczenia.

### 3.3. Podstawowe zagrożenia

- **Krater**: wjazd za krawędź oznacza natychmiastową przegraną.
- **Skała**: uderzenie odbiera wytrzymałość proporcjonalnie do kwadratu prędkości i zatrzymuje łazik. W artykule uszkodzenie czołgu też zależało od prędkości.
- **Burza pyłowa**: ruchomy obszar o promieniu około 8 m, najsilniejszy w środku. Odbiera wytrzymałość tym szybciej, im bliżej środka jest łazik, osłabia ładowanie i zwiększa szum sensorów.

### 3.4. Propozycje dodatkowych zagrożeń

| Zagrożenie | Ruch | Skutek | Uzasadnienie | Priorytet |
|---|---|---|---|---|
| **Wir pyłowy** | Szybki, kręty, krótkotrwały | Uszkodzenie i zniesienie z kursu | Częste zjawisko na Marsie; wymusza najszybszą reakcję | 1 |
| **Osuwisko, toczące się głazy** | Głazy staczają się po zboczu krateru | Uderzenie jak w skałę, ale ruchomą | Na stromych zboczach Marsa obserwowano lawiny | 2 |
| **Grząski piasek** | Nieruchomy | Spowolnienie, ryzyko ugrzęźnięcia | Tak utknął łazik Spirit; odpowiada bagnom z artykułu | 2 |
| **Upadek meteorytu** | Pojawia się nagle po krótkim ostrzeżeniu | Nowy krater na planszy | Lądownik InSight rejestrował uderzenia; sytuacja nietypowa, dobra do testu alarmu | 3 |
| **Rozbłysk słoneczny** | Cała plansza, zapowiedziany | Trzeba schować się za skałą lub w bazie | Dodaje planowanie; odruch może sobie z nim nie radzić | 3 |

Rekomendacja: zacząć od wiru pyłowego i grząskiego piasku. Wir sprawdza czas reakcji, a piasek pozwala odtworzyć trzy poziomy trudności z artykułu.

### 3.5. Wygrana i przegrana

- **Wygrana**: łazik dojechał do celu, pobrał próbkę i wrócił do bazy.
- **Przegrana**: wpadł do krateru, stracił całą wytrzymałość (100 punktów na starcie), zużył energię albo przekroczył limit czasu planszy.

Przyczynę przegranej zapisujemy zawsze. Limit czasu i energia sprawiają, że nie opłaca się stać w miejscu.

### 3.6. Generator plansz

Plansza powstaje z ziarna losowego, więc tę samą planszę można dać różnym łazikom. Generator sprawdza algorytmem A*, czy między bazą a celem istnieje bezpieczny przejazd, gdy pominąć burze. Poziomy trudności:

- **łatwy**: mało przeszkód, jedna burza,
- **trudny**: gęste skały i kratery, dwie burze,
- **bardzo trudny**: dodatkowo grząski piasek i wiry pyłowe.

## 4. Sensory

Otoczenie łazika dzielimy na `m` sektorów (domyślnie `m = 8`).

| Odczyt | Liczba | Zasięg |
|---|---|---|
| Odległość do skały w sektorze | `m` | 10 m |
| Nachylenie terenu w sektorze | `m` | 3 m |
| Zapylenie w sektorze | `m` | 20 m, wiry od 10 m |
| Zmiana ciśnienia | 1 | miejscowo |
| Kierunek wiatru (sin, cos) | 2 | miejscowo |
| Kierunek do aktualnego celu (sin, cos) i odległość | 3 | cała plansza |
| Własna prędkość `v`, `ω` i poziom energii | 3 | – |

Razem `k = 3m + 9`, czyli domyślnie **k = 33**. Liczbę sensorów zmieniamy przez `m`, co pozwala zbadać wpływ `k` na czas wnioskowania i liczbę wygranych.

Do odczytów dochodzi `m` zmian zapylenia od poprzedniego pomiaru. Bez nich z pojedynczego odczytu nie widać, czy burza się zbliża. Wektor wejściowy `A` ma więc domyślnie 41 liczb.

Dwie zasady:

- **Oba moduły dostają dokładnie ten sam wektor `A`.** Gdyby sieć bayesowska korzystała z pamięci, której neuronowa nie widzi, odruchu nie dałoby się wyuczyć z dowolną dokładnością. Każdą pamięć dodaną później trzeba dopisać do `A`.
- **„Aktualny cel” to najpierw próbka, potem baza.** Dzięki temu odruchy wyuczone w drodze do celu działają też w drodze powrotnej.

## 5. Moduł logiczny: sieć bayesowska

Dla każdego sektora `i` sieć ocenia ukryte zagrożenia na podstawie odczytów:

```
Burza_w_pobliżu ──► zmiana ciśnienia
      │
      ▼
wiatr ──► Burza_i ──► zapylenie_i, zmiana zapylenia_i
          Krater_i ─► nachylenie_i
          Skała_i ──► odległość_i

(Burza_i, Krater_i, Skała_i, prędkość) ──► Strata_i
```

Odczyty są dzielone na przedziały, np. blisko / średnio / daleko. Strukturę sieci ustalamy ręcznie, a tablice prawdopodobieństw szacujemy z symulacji na osobnych planszach, nieużywanych w eksperymentach.

Łazik wybiera jeden z 16 manewrów: 7 kierunków (0°, ±20°, ±45°, ±90°) × 2 prędkości, stop i cofanie. Dla każdego manewru `u` liczy

```
U(u) = zysk(postęp do celu) − Σ koszt(z) · P(z | A, u) − koszt(energia)
```

gdzie `z` to krater, skała lub burza, i wybiera manewr o największym `U`. To jest decyzja `H(K, A)`. Procedura `P` zamienia ją na `(v, ω)`.

## 6. Moduł odruchowy: sieć neuronowa

- Architektura: 41 wejść → 64 → 64 → 16 wyjść, czyli około 7,9 tys. wag.
- Dane uczące: pary (wektor `A`, manewr wybrany przez sieć bayesowską).
- Wyjście to **wybór manewru**, a nie bezpośrednio `(v, ω)`. Skałę można ominąć z lewej albo z prawej. Sieć ucząca się samych prędkości uśredniłaby oba warianty i pojechała prosto w skałę.
- Manewr wykonuje ta sama szybka procedura `P` co w module logicznym.
- Groźne sytuacje są rzadkie, więc w danych uczących losujemy je częściej.

Uczymy w PyTorch, a w czasie jazdy liczymy wynik w czystym NumPy na kopii wag. Dla tak małej sieci narzut PyTorcha mógłby przewyższyć same obliczenia.

## 7. Automatyzacja: kto steruje

```
                ┌─► sieć bayesowska ──► manewr 1 ──┬─────────────────┐
                │                                  ▼                 ▼
sensory ──► A ──┤                            ocena: ρ ≤ ε? ──► wybór modułu ──► P ──► (v, ω)
                │                                  ▲  │              ▲
                └─► sieć neuronowa ───► manewr 2 ──┴──┼──────────────┘
                           ▲                          │
                           └──────── uczenie ◄────────┘
```

**Typy sytuacji.** Kilka prostych progów na wektorze `A` przypisuje sytuację do jednego typu: droga wolna, skała, krater, burza lub wir, kilka zagrożeń naraz. Każdy typ automatyzuje się osobno. Odpowiada to artykułowi, gdzie do odruchów przechodziły tylko najczęściej używane reguły.

**LOGIKA → ODRUCH** dla danego typu, gdy spełnione są oba warunki:

1. typ wystąpił co najmniej 200 razy,
2. w ostatnich 200 przypadkach co najmniej 95% decyzji spełniało `ρ ≤ ε`, licząc **przed** douczeniem na danym przykładzie.

`ρ` to odległość między reakcjami `(v, ω)` po przeskalowaniu do zakresu 0–1. Warunku „dla każdego bodźca” z artykułu nie da się sprawdzić w ciągłym świecie, dlatego zastępujemy go warunkiem statystycznym.

**ODRUCH → LOGIKA**, gdy zajdzie jedno z poniższych:

- zgodność spadnie poniżej 90%; próg jest niższy niż przy awansie, żeby tryby nie przełączały się w kółko,
- pojawi się alarm: sieć neuronowa jest niepewna, odczyty są nietypowe albo łazik właśnie oberwał.

**Kontrola w tle.** W trybie ODRUCH sieć bayesowska sprawdza co którąś decyzję we własnym wątku i nie wstrzymuje jazdy. Jej odpowiedzi służą też do douczania na sytuacjach, do których doprowadził sam odruch. Bez tego sieć znałaby tylko trasy swojego nauczyciela.

## 8. Wątki i czas

| Wątek | Zadanie |
|---|---|
| **Świat** | Fizyka, kolizje, wynik gry. Jako jedyny zmienia stan planszy |
| **Łazik** | Pętla: odczytaj sensory → zdecyduj → wyślij polecenie |
| **Burza** (osobny wątek dla każdej burzy i wiru) | Wybiera kierunek, prędkość, rozmiar i siłę |
| **Uczenie** | Douczanie sieci neuronowej |
| **Kontroler** | Sieć bayesowska sprawdzająca odruchy w tle |
| **Widok** (główny wątek programu) | Rysowanie planszy; można go wyłączyć |

Agenci nie widzą swojego stanu nawzajem. Świat udostępnia im tylko najnowszy odczyt, a oni odsyłają polecenia. Burza domyślnie nie ściga łazika: porusza się z wiatrem, z losowymi, płynnymi zmianami kierunku. Burza polująca może być osobnym wariantem trudności.

### Czas reakcji

Mierzymy go od pobrania odczytu do zastosowania polecenia. Podajemy medianę i 95. percentyl, osobno dla obu modułów. Przez cały ten czas łazik wykonuje poprzednie polecenie.

O tym, czy opóźnienie szkodzi, decyduje czas dostępny na reakcję: zasięg sensora podzielony przez prędkość zbliżania. Dla proponowanych wartości początkowych, bez drogi hamowania:

| Zagrożenie | Zasięg | Prędkość zbliżania | Czas na reakcję |
|---|---|---|---|
| Skała | 10 m | 2 m/s | 5 s |
| Burza | 20 m | 2 + 3 m/s | 4 s |
| Krater | 3 m | 2 m/s | 1,5 s |
| Wir pyłowy | 10 m | 2 + 6 m/s | 1,25 s |

Opóźnienia `δ` od 0 do 2 s obejmują więc zakres od nieodczuwalnych do zabójczych.

### Dwa tryby zegara

- **Czas rzeczywisty**: do pokazów i pomiaru prawdziwego czasu obu modułów.
- **Czas wirtualny**: do eksperymentów. Agenci nadal są wątkami, ale zegar świata przesuwa się dopiero, gdy każdy z nich zgłosi, ile trwała jego decyzja. Wynik zależy wtedy tylko od ziarna i `δ`, a nie od obciążenia komputera, więc można go powtórzyć.

Tryb wirtualny jest potrzebny także dlatego, że w zwykłym Pythonie wątki nie wykonują kodu Pythona naprawdę równolegle (blokada GIL). Wolne wnioskowanie mogłoby przyhamować również burzę i zafałszować wynik.

## 9. Gra na `n` planszach

Jeden łazik przechodzi kolejno `n` plansz. Przed każdą planszą odnawia się wytrzymałość i energia. **Wiedza zostaje**: wagi sieci, dane uczące i lista zautomatyzowanych sytuacji. Przegrana nie przerywa serii.

Po serii podajemy:

| | Plansze | Wygrane | Skuteczność |
|---|---|---|---|
| Ogółem | `n` | `W` | `W / n` |
| Moduł logiczny | `n_log` | `W_log` | `W_log / n_log` |
| Odruchy | `n_odr` | `W_odr` | `W_odr / n_odr` |

**Komu przypisać wygraną?** Na jednej planszy mogą sterować oba moduły. Planszę przypisujemy temu, który sterował przez ponad połowę **czasu** jazdy (remis przypada modułowi logicznemu), więc zawsze `W = W_log + W_odr`. Nie liczymy samych decyzji, bo szybszy odruch podejmuje ich znacznie więcej i wypadłby na głównego kierowcę nawet wtedy, gdy steruje krótko. Dodatkowo zapisujemy dokładny udział odruchów na każdej planszy.

**Sama liczba wygranych nie wystarczy do porównania modułów.** Moduł logiczny steruje głównie na początku serii, a odruchy później, więc dostają różną liczbę plansz. Dlatego podajemy też skuteczność, a uczciwe porównanie robimy na tych samych planszach (punkt 10).

Dla każdej planszy zapisujemy: ziarno, poziom, wynik, przyczynę przegranej, czas przejazdu, udział odruchów, czasy reakcji, zgodność `ρ` i liczbę powrotów do modułu logicznego.

## 10. Eksperymenty

Trzy warianty łazika na tych samych planszach, tak jak w artykule:

- **L**: tylko moduł logiczny,
- **O**: tylko odruchy wyuczone wcześniej i zamrożone (odruchy bezwarunkowe),
- **A**: automatyzacja w trakcie gry (odruchy warunkowe), czyli główna gra z punktu 9.

| Zmienna | Wartości |
|---|---|
| Opóźnienie modułu logicznego `δ` | 0; 0,1; 0,25; 0,5; 1; 2 s |
| Poziom trudności | łatwy, trudny, bardzo trudny |
| Wariant łazika | L, O, A |

Daje to 54 konfiguracje. Przy `n = 200` planszach błąd skuteczności wynosi do ±7 punktów procentowych (przedział ufności 95%). Jeśli różnice okażą się mniejsze, zwiększamy `n`. Wariant A powtarzamy na kilku seriach, bo jego wynik zależy od kolejności plansz.

Wykresy końcowe:

1. skuteczność w zależności od `δ` dla L, O i A, z punktem przecięcia,
2. narastająca liczba wygranych w serii, z podziałem na moduły,
3. udział odruchów i średni czas reakcji w kolejnych planszach,
4. przyczyny przegranych dla każdego wariantu.

Osobno, jako rozszerzenie, badamy wpływ liczby sensorów `k`.

## 11. Technologia i struktura kodu

Python 3.12, NumPy, PyTorch, matplotlib, pgmpy (sieć bayesowska), pygame (widok), pytest. Zależności instalujemy w osobnym środowisku wirtualnym.

```
mars_rover/
  world/         plansza, generator, fizyka, zagrożenia
  agents/        łazik, burza, wir
  sensors/       odczyty i budowa wektora A
  cognitive/     sieć bayesowska, wybór manewru
  reflex/        sieć neuronowa, uczenie
  automation/    ocena zgodności, typy sytuacji, przełączanie
  runtime/       wątki, zegar rzeczywisty i wirtualny
  experiments/   seria n plansz, statystyki, wykresy
  ui/            widok 2D
config/          parametry plansz, sensorów i eksperymentów
tests/
```

## 12. Etapy

| # | Etap | Gotowe, gdy |
|---|---|---|
| 1 | Plansza, ruch, kratery i skały, widok, sterowanie z klawiatury | Da się ręcznie wygrać i przegrać planszę |
| 2 | Wątki łazika i burzy, oba zegary | W czasie wirtualnym to samo ziarno daje identyczny przebieg |
| 3 | `k` sensorów z szumem | Testy potwierdzają odczyty przy znanym ustawieniu przeszkód |
| 4 | Sieć bayesowska i wybór manewru | Przy `δ = 0` wygrywa wyraźnie częściej niż łazik jadący prosto do celu |
| 5 | Sieć neuronowa uczona na zapisanych decyzjach | Co najmniej 95% zgodności na nowych planszach, także w groźnych sytuacjach |
| 6 | Automatyzacja w trakcie gry | Łazik sam przechodzi na odruchy, a po alarmie wraca do logiki |
| 7 | Seria `n` plansz i liczenie wygranych | Powstaje tabela z punktu 9 |
| 8 | Wir pyłowy i grząski piasek | Działają trzy poziomy trudności |
| 9 | Eksperymenty i wykresy | Są wyniki dla 54 konfiguracji i odpowiedź na pytanie badawcze |

Po etapie 7 działa kompletna gra w podstawowej wersji. Pozostałe zagrożenia z punktu 3.4 i burza polująca to rozszerzenia.

## 13. Główne ryzyka

| Ryzyko | Co robimy |
|---|---|
| Sieć bayesowska jest słabym nauczycielem, więc odruch uczy się błędów | Etap 4 musi się udać, zanim zaczniemy etap 5 |
| Mała sieć bayesowska liczy tak szybko, że opóźnienie nie ma znaczenia | Parametr `δ`; w artykule z tego samego powodu opóźnienie też symulowano |
| Wysoka średnia zgodność ukrywa błędy w rzadkich, groźnych sytuacjach | Zgodność liczona osobno dla każdego typu sytuacji |
| Łazik bez pamięci utyka między skałami | Minimalne odstępy między skałami; później pamięć mapy dopisana do wektora `A` |
| Plansze są za łatwe albo za trudne | Dobieramy parametry tak, by łazik logiczny przy `δ = 0` wygrywał około 60–80% plansz |

## 14. Założenia do potwierdzenia

Przyjęte domyślnie. Każde można zmienić przed rozpoczęciem etapu, w którym jest używane:

1. Wygrana należy do modułu, który sterował dłużej (punkt 9).
2. Po przegranej łazik gra dalej i zachowuje wiedzę.
3. Krater oznacza natychmiastową przegraną, a skały i burza stopniowo odbierają wytrzymałość.
4. Burza porusza się niezależnie od łazika i go nie ściga.
5. Łazik zna kierunek i odległość do celu oraz bazy, ale nie zna położenia zagrożeń.
