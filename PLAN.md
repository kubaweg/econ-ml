# Prompt:

Chcę w ciągu kilku najbliższych lat przerobić cały materiał z pierwszych kursów QuantEcon.

Skończyłem studia ekonomiczno-matematyczne, ale dość dawno temu i już niewiele pamiętam. Umiem kodować w pythonie na poziomie średniozaawansowanym. Mam zatem pewien niezerowy stan wiedzy na wejście - zapewne samo przeklikanie kursu zajęłoby mi trochę mniej czasu niż te kilka lat, natomiast nad każdym tematem chciałbym się pochylić, doczytać, dopytać, wejść w dyskusję itp. Do tego celu chciałbym korzystać ze źródeł PDF w katalogu [sources/](sources) - dodałem Ci wtyczkę PDF Viewer ze skillem view-pdf.

Z opisanych powyżej powodów chciałbym część prostych tematów przejść względnie szybko (kurs 1. oraz początek 2.), a potem skupić się na pogłębieniu kolejnych.

Mój wstępny plan byłby taki:

1) [https://python-programming.quantecon.org/intro.html](https://python-programming.quantecon.org/intro.html) (24 tematy, daj mi na to 1 miesiąc),
2) [https://intro.quantecon.org/intro.html](https://intro.quantecon.org/intro.html) (53 tematy, daj mi średnio 6-7 tematów w miesiącu - początek szybciej, druga połowa trochę wolniej),
3) [https://python.quantecon.org/intro.html](https://python.quantecon.org/intro.html) (161 tematów, daj mi średnio 4-5 tematy w miesiącu),
4) [https://python-advanced.quantecon.org/intro.html](https://python-advanced.quantecon.org/intro.html) (76 tematów, daj mi średnio 3-4 tematy w miesiącu)

Rozpisz mi poniżej plan miesiąc po miesiącu, zaczynając od stycznia 2027. Z podanych kursów odczytaj linki do konkretnych tematów i w każdym miesiącu w komórce umieść te linki, które powinienem zrealizować.

Kiedy zaczniemy przerabiać kurs, chciałbym robić to razem z Tobą. Będziesz pomagał mi trzymać się planu. Moją intencją jest, żeby:

- jeden kurs = jeden podkatalog w środku src/econml/
- jeden temat kursu = jeden podkatalog w środku src/econml/[kurs]
- w jednym temacie kursu:
  - plik TOPIC-[opis tematu na 3-5 słów].md, a w nim na samej górze link do danego artykułu (tematu) oraz skrót naszej dyskusji po zakończeniu przerabiania tematu,
  - min. 1 notatnik .ipynb z kodami z danego tematu, które są zawarte w danym artykule (temacie).

# Plan (ROADMAP):

0. Przygotowanie [CLAUDE.md](Claude.md) z opisem trybu naszej pracy.
1. [Kurs 1: Python Programming](#kurs-1-python-programming-styczeń-2027), styczeń 2027.
2. [Kurs 2: A First Course in Quantitative Economics](#kurs-2-a-first-course-in-quantitative-economics-luty-wrzesień-2027), luty-wrzesień 2027.
3. ...

## Kurs 1: Python Programming (styczeń 2027)

24 tematy w jeden miesiąc, w kolejności z kursu. Tryb pracy zależy od objętości i trudności tematu. Końcowe strony techniczne (Troubleshooting, Execution Statistics) pomijamy. Spis treści sprawdzony 13 grudnia 2026.

Tryby pracy:

- **szybko:** przeczytać, uruchomić kod, omówić tylko to, co niejasne,
- **normalnie:** cały artykuł sekcja po sekcji i wskazane ćwiczenia,
- **głębiej:** jak wyżej, plus dyskusja i własny eksperyment.

Każdy temat, także szybki, dostaje katalog z plikiem TOPIC i notatnikiem.

### Styczeń 2027

| Temat | Tryb | Na czym się skupić |
|---|---|---|
| 1. [About These Lectures](https://python-programming.quantecon.org/about_py.html) | szybko | Przejrzeć; dodać `networkx` do przykładu z grafem. |
| 2. [Getting Started](https://python-programming.quantecon.org/getting_started.html) | szybko | Środowisko już mamy (`uv`), więc tylko sprawdzić, że notatnik się uruchamia. |
| 3. [An Introductory Example](https://python-programming.quantecon.org/python_by_example.html) | szybko | Symulacja białego szumu (white noise); zrobić wybrane z 5 ćwiczeń. |
| 4. [Functions](https://python-programming.quantecon.org/functions.html) | szybko | Rekurencja i funkcje jako argumenty; wybrane z 5 ćwiczeń. |
| 5. [Python Essentials](https://python-programming.quantecon.org/python_essentials.html) | szybko | Powtórka składni; zacząć od 6 ćwiczeń, a tekst czytać tam, gdzie coś zgrzyta. |
| 6. [OOP I: Objects and Methods](https://python-programming.quantecon.org/oop_intro.html) | szybko | Obiekt = dane + metody; inspekcja z `rich`. |
| 7. [Names and Namespaces](https://python-programming.quantecon.org/names.html) | normalnie | Przestrzenie nazw i kolejność szukania nazw (name resolution). Łatwo tu o złudzenie, że się to zna. |
| 8. [OOP II: Building Classes](https://python-programming.quantecon.org/python_oop.html) | normalnie | Własne klasy i metody specjalne; oba ćwiczenia. |
| 9. [Python for Scientific Computing](https://python-programming.quantecon.org/need_for_speed.html) | normalnie | Dlaczego czysty Python jest wolny; wektoryzacja a kompilacja. |
| 10. [NumPy](https://python-programming.quantecon.org/numpy.html) | głębiej | Kształty tablic, broadcasting, widok a kopia, mnożenie macierzy. Wszystkie 4 ćwiczenia. |
| 11. [Matplotlib](https://python-programming.quantecon.org/matplotlib.html) | szybko | Styl obiektowy (`fig, ax`), którego będziemy używać dalej. |
| 12. [SciPy](https://python-programming.quantecon.org/scipy.html) | normalnie | Rozkłady, miejsca zerowe i punkty stałe (fixed points), optymalizacja, całkowanie. Przypomnieć matematykę stojącą za metodami. Doczytanie: metoda Newtona, skrypt AM I, rozdz. 6.A, PDF s. 158; twierdzenie Banacha o punkcie stałym, skrypt AM II, rozdz. 3.1, PDF s. 62. |
| 13. [Numba](https://python-programming.quantecon.org/numba.html) | głębiej | Kompilacja JIT, typowe pułapki, pętle równoległe. Wybrane z 6 ćwiczeń. |
| 14. [JAX](https://python-programming.quantecon.org/jax_intro.html) | głębiej | Programowanie funkcyjne, jawne klucze losowe, `jit`, `vmap`. Najbardziej nowy sposób myślenia w kursie. |
| 15. [NumPy vs Numba vs JAX](https://python-programming.quantecon.org/numpy_vs_numba_vs_jax.html) | normalnie | Kiedy które narzędzie: własna tabela wniosków z pomiarów na Twoim komputerze. |
| 16. [Adventures with Autodiff](https://python-programming.quantecon.org/autodiff.html) | głębiej | Różniczkowanie automatyczne a numeryczne i symboliczne; spadek gradientowy (gradient descent). Przypomnieć regułę łańcuchową. Doczytanie: Bishop, *Deep Learning*, rozdz. 8.2 (różniczkowanie automatyczne), PDF s. 261, i rozdz. 7.2 (spadek gradientowy), PDF s. 230; *The Elements of Statistical Learning*, rozdz. 11.4, PDF s. 414-416; reguła łańcuchowa: skrypt AM I, rozdz. 6.1.4, PDF s. 124, i skrypt AM II, rozdz. 2.2, PDF s. 30. |
| 17. [Pandas](https://python-programming.quantecon.org/pandas.html) | normalnie | Najdłuższy artykuł kursu. Wybieranie danych, `apply`, pobieranie danych z sieci; oba ćwiczenia. |
| 18. [Pandas for Panel Data](https://python-programming.quantecon.org/pandas_panel.html) | normalnie | MultiIndex, zmiana kształtu, łączenie, `groupby`; oba ćwiczenia. |
| 19. [Polars](https://python-programming.quantecon.org/polars.html) | szybko | Czytać jako porównanie z pandas; nowe jest wykonanie leniwe (lazy evaluation). |
| 20. [Writing Good Code](https://python-programming.quantecon.org/writing_good_code.html) | szybko | Refaktoryzacja złego kodu; ćwiczenie. |
| 21. [Writing Longer Programs](https://python-programming.quantecon.org/workspace.html) | szybko | Przejrzeć: edytory, JupyterLab, git. |
| 22. [More Language Features](https://python-programming.quantecon.org/python_advanced_features.html) | normalnie | Iteratory, generatory, dekoratory, adnotacje typów. |
| 23. [Debugging and Handling Errors](https://python-programming.quantecon.org/debugging.html) | szybko | Debugger w notatniku, obsługa wyjątków. |
| 24. [SymPy](https://python-programming.quantecon.org/sympy.html) | normalnie | Algebra i pochodne symboliczne; na koniec gospodarka wymiany z dwiema osobami (exchange economy), czyli pomost do kursu 2. Doczytanie do gospodarki wymiany: Varian, rozdz. 31, PDF s. 609. |

### Pakiety

Dodajemy je przez `uv add` dopiero przy temacie, który ich wymaga:

| Temat | Pakiety |
|---|---|
| 1 | `networkx` |
| 6 | `rich` |
| 9 | `quantecon` |
| 13 | `numba` |
| 14 | `jax` |
| 16 | `sympy` (potrzebny już tu, przed tematem 24) |
| 17 | `pandas`, `wbgapi`, `yfinance`, `requests` |
| 18 | `seaborn` |
| 19 | `polars` |

- Cały zestaw instaluje się i importuje na Pythonie 3.14 w Windows (sprawdzone 13 grudnia 2026).
- JAX działa u nas tylko na procesorze, a artykuły 14-16 liczono na maszynie z GPU. Kod zadziała, ale czasy i wnioski o szybkości mogą być inne.
- Tematy 17 i 19 pobierają dane z sieci, więc wyniki mogą się różnić od tych w artykule.

### Gdy zabraknie czasu

- Najpierw skracamy 19, 21 i 23. Tematów 10, 13, 14 i 16 nie skracamy.
- Punkt kontrolny: w połowie miesiąca powinniśmy być mniej więcej przy temacie 13. Jeśli jesteśmy wyraźnie wcześniej, ustalamy wspólnie, co skrócić albo przesunąć na luty.

### Kurs uznajemy za skończony, gdy

- wszystkie 24 tematy mają plik TOPIC ze skrótem dyskusji i notatnik, który wykonuje się od początku do końca,
- potrafisz bez podglądania zasymulować prosty proces losowy w NumPy, przyspieszyć go w Numbie i narysować wynik,
- potrafisz uzasadnić wybór między NumPy, Numbą i JAX-em dla konkretnego zadania.

## Kurs 2: A First Course in Quantitative Economics (luty-wrzesień 2027)

53 tematy w 8 miesięcy, w kolejności z kursu: 10 w lutym, potem 7, 7, 6, 6, 6, 6 i 5 we wrześniu. To średnio 6,6 tematu na miesiąc, szybciej na początku i wolniej w drugiej połowie, gdzie artykuły są dłuższe i bardziej matematyczne. Granice miesięcy w większości pokrywają się z działami kursu. Końcowe strony techniczne (Troubleshooting, References, Execution Statistics) pomijamy. Spis treści sprawdzony 15 grudnia 2026.

Tryby pracy jak w kursie 1. Odnośniki do książek z `sources/` podają rozdział i numer strony w pliku PDF (nie numer wydrukowany na stronie książki); przy tematach bez odnośnika w naszych PDF-ach nie ma pasującego rozdziału.

### Luty 2027

Dane ekonomiczne i rozkłady prawdopodobieństwa.

| Temat | Tryb | Na czym się skupić |
|---|---|---|
| 1. [About These Lectures](https://intro.quantecon.org/about.html) | szybko | Przejrzeć. |
| 2. [Long-Run Growth](https://intro.quantecon.org/long_run_growth.html) | szybko | PKB per capita (GDP per capita) w długim okresie, skala logarytmiczna, porównania regionów. |
| 3. [Business Cycles](https://intro.quantecon.org/business_cycle.html) | szybko | Wzrost PKB, bezrobocie, synchronizacja cykli między krajami, wskaźniki wyprzedzające (leading indicators). Mankiw, rozdz. 10.1, PDF s. 321. |
| 4. [Price Level Histories](https://intro.quantecon.org/inflation_history.html) | normalnie | Cztery stulecia cen i cztery wielkie inflacje: jak się zaczęły i jak je zatrzymano. Tło dla działu o pieniądzu w czerwcu. Mankiw, rozdz. 5, PDF s. 144. |
| 5. [Income and Wealth Inequality](https://intro.quantecon.org/inequality.html) | normalnie | Krzywa Lorenza (Lorenz curve), współczynnik Giniego, udziały najbogatszych (top shares); 3 ćwiczenia. |
| 6. [Probability Distributions](https://intro.quantecon.org/prob_dist.html) | normalnie | Przypomnieć rozkłady dyskretne i ciągłe, gęstość a dystrybuanta (CDF), wartość oczekiwana i wariancja. Privault, rozdz. 1.4-1.6, PDF s. 24-45. |
| 7. [Observed Distributions](https://intro.quantecon.org/observed_distributions.html) | szybko | Momenty i kwantyle z próby, histogram i estymator jądrowy gęstości (KDE). Bishop, *Deep Learning*, rozdz. 3.5 (histogram, estymator jądrowy), PDF s. 117. |
| 8. [Fitting Distributions to Data](https://intro.quantecon.org/fitting_distributions.html) | normalnie | Metoda momentów (method of moments), wykres Q-Q, statystyka Kołmogorowa-Smirnowa; kiedy rozkład normalny zawodzi. |
| 9. [Bivariate Distributions](https://intro.quantecon.org/bivariate_dist.html) | normalnie | Niezależność, kowariancja a korelacja, dwuwymiarowy rozkład normalny; regresja jako średnia warunkowa (conditional mean). Bingham i Fry, rozdz. 1.5, PDF s. 29, i rozdz. 4.5 (regresja jako warunkowanie), PDF s. 128. |
| 10. [LLN and CLT](https://intro.quantecon.org/lln_clt_intro.html) | głębiej | Prawo wielkich liczb (LLN) i centralne twierdzenie graniczne (CLT): założenia, symulacje i przykład, w którym LLN przestaje działać. |

### Marzec 2027

Grube ogony, estymacja i podstawy algebry liniowej.

| Temat | Tryb | Na czym się skupić |
|---|---|---|
| 11. [Heavy-Tailed Distributions](https://intro.quantecon.org/heavy_tails.html) | głębiej | Rozkład Pareto, grube ogony (heavy tails) w danych przekrojowych i dlaczego psują LLN; 5 ćwiczeń. |
| 12. [Simple Linear Regression Model](https://intro.quantecon.org/simple_linear_regression.html) | normalnie | Metoda najmniejszych kwadratów (least squares) wyprowadzona od zera: minimalizacja sumy kwadratów błędów. Bingham i Fry, rozdz. 1.2 i 1.7, PDF s. 18 i 38; *The Elements of Statistical Learning*, rozdz. 3.2, PDF s. 63. |
| 13. [Maximum Likelihood Estimation](https://intro.quantecon.org/mle_intro.html) | głębiej | Funkcja wiarygodności (likelihood), zgodność estymatora (consistency), MLE a metoda momentów, MLE liczone numerycznie. Bishop, *Deep Learning*, rozdz. 2.3.2-2.3.3 (w tym obciążenie estymatora MLE), PDF s. 57-59; Bingham i Fry, rozdz. 1.6 (MLE a najmniejsze kwadraty), PDF s. 36; *The Elements of Statistical Learning*, rozdz. 8.2.2, PDF s. 284. |
| 14. [Estimating Wealth Tax Revenue](https://intro.quantecon.org/wealth_tax.html) | normalnie | Zastosowanie 11 i 13: wpływy z podatku majątkowego z ankiety i z modelu Pareto dla górnego ogona; jak bardzo wynik zależy od α. |
| 15. [Introduction to Bayesian Methods](https://intro.quantecon.org/bayes_intro.html) | głębiej | Prawdopodobieństwo warunkowe, rozkład a priori i a posteriori (prior, posterior), aktualizacja sekwencyjna a jednorazowa, wycena pożyczki. Bishop, *PRML*, rozdz. 2.1 (rozkład beta, aktualizacja sekwencyjna), PDF s. 88; Bishop, *Deep Learning*, rozdz. 2.1, PDF s. 45; *The Elements of Statistical Learning*, rozdz. 8.3, PDF s. 286. |
| 16. [Introduction to Supply and Demand](https://intro.quantecon.org/intro_supply_demand.html) | szybko | Nadwyżka konsumenta i producenta (consumer and producer surplus) jako całki pod krzywymi. Varian, rozdz. 14, PDF s. 278, i rozdz. 16, PDF s. 319. |
| 17. [Linear Equations and Matrix Algebra](https://intro.quantecon.org/linear_equations.html) | normalnie | Powtórka algebry liniowej: wektory, działania na macierzach, rozwiązywanie układów równań; równowaga na dwóch rynkach. |

### Kwiecień 2027

Wartość bieżąca i dynamika liniowa.

| Temat | Tryb | Na czym się skupić |
|---|---|---|
| 18. [Geometric Series for Elementary Economics](https://intro.quantecon.org/geom_series.html) | normalnie | Szereg geometryczny w mnożniku pieniężnym (money multiplier), mnożniku keynesowskim i wartości bieżącej. Mankiw, rozdz. 4.3, PDF s. 132, i rozdz. 11.1, PDF s. 352; zbieżność szeregu geometrycznego: skrypt AM I, rozdz. 4, PDF s. 53. |
| 19. [Present Values](https://intro.quantecon.org/pv.html) | normalnie | Ciągi jako wektory, wartość bieżąca dywidend, bańki cenowe (bubbles); wybrać ćwiczenia z 8. Varian, rozdz. 10.6, PDF s. 217, i rozdz. 11 (arbitraż, bańki), PDF s. 229 i 234. |
| 20. [Equalizing Difference Model](https://intro.quantecon.org/equalizing_difference.html) | normalnie | Premia płacowa za studia z warunku obojętności (indifference condition). |
| 21. [Consumption Smoothing](https://intro.quantecon.org/cons_smooth.html) | głębiej | Model Friedmana-Halla: dlaczego konsumpcja jest gładsza niż dochód; równania różnicowe w zapisie macierzowym. Mankiw, rozdz. 16.4-16.5, PDF s. 532-536; wybór międzyokresowy (intertemporal choice) w dwóch okresach: Varian, rozdz. 10, PDF s. 208. |
| 22. [Tax Smoothing](https://intro.quantecon.org/tax_smooth.html) | normalnie | Model Barro: ta sama matematyka co w 21, więc skupić się na interpretacji. Pokrewny wątek: Mankiw, rozdz. 19.4, PDF s. 605. |
| 23. [Complex Numbers and Trigonometry](https://intro.quantecon.org/complex_and_trig.html) | szybko | Przypomnieć liczby zespolone i twierdzenie de Moivre'a; przydadzą się w 24, 25 i 42. Skrypt AM I, rozdz. 4.4-4.7, PDF s. 71-86. |
| 24. [Eigenvalues and Eigenvectors](https://intro.quantecon.org/eigen_I.html) | głębiej | Macierze jako przekształcenia, wartości i wektory własne (eigenvalues, eigenvectors), lemat o szeregu Neumanna (Neumann series lemma). Na tym stoi reszta kursu. |

### Maj 2027

Dynamika nieliniowa.

| Temat | Tryb | Na czym się skupić |
|---|---|---|
| 25. [Computing Square Roots](https://intro.quantecon.org/greek_square.html) | normalnie | Równania różnicowe drugiego rzędu i podprzestrzeń niezmiennicza (invariant subspace) na przykładzie starożytnego algorytmu. Metoda Newtona: skrypt AM I, rozdz. 6.A, PDF s. 158; rekurencje liniowe: tamże, dodatek B.2.3, PDF s. 311. |
| 26. [Dynamics in One Dimension](https://intro.quantecon.org/scalar_dynam.html) | głębiej | Stan ustalony (steady state), stabilność, diagram 45 stopni. Narzędzia do całego działu. Ciągi rekurencyjne: skrypt AM I, dodatek B.2.2, PDF s. 306; twierdzenie Banacha o punkcie stałym: skrypt AM II, rozdz. 3.1, PDF s. 62. |
| 27. [The Solow-Swan Growth Model](https://intro.quantecon.org/solow.html) | głębiej | Akumulacja kapitału, stan ustalony, wersja w czasie ciągłym. Mankiw, rozdz. 8.1-8.2, PDF s. 251-262. |
| 28. [The Cobweb Model](https://intro.quantecon.org/cobweb.html) | szybko | Oczekiwania naiwne a adaptacyjne (adaptive expectations) i ich wpływ na stabilność cen. |
| 29. [The Overlapping Generations Model](https://intro.quantecon.org/olg.html) | normalnie | Pokolenia nakładające się (OLG): podaż i popyt na kapitał, równowaga, preferencje CRRA. Problem konsumenta w dwóch okresach: Varian, rozdz. 10, PDF s. 208. |
| 30. [Fishery Management: Quotas and MSY](https://intro.quantecon.org/msy_fishery.html) | normalnie | Maksymalny trwały połów (maximum sustainable yield), losowość i ryzyko załamania populacji. |

### Czerwiec 2027

Pieniądz, inflacja i polityka fiskalna.

| Temat | Tryb | Na czym się skupić |
|---|---|---|
| 31. [Racial Segregation](https://intro.quantecon.org/schelling.html) | szybko | Model Schellinga: łagodne preferencje jednostek, silny efekt zbiorowy. |
| 32. [A Monetarist Theory of Price Levels](https://intro.quantecon.org/cagan_ree.html) | głębiej | Model Cagana z racjonalnymi oczekiwaniami (rational expectations): poziom cen jako wartość bieżąca przyszłej podaży pieniądza. Mankiw, rozdz. 5.1, PDF s. 145, i rozdz. 5.4, PDF s. 157. |
| 33. [Monetarist Theory of Price Levels with Adaptive Expectations](https://intro.quantecon.org/cagan_adaptive.html) | normalnie | Ten sam model z oczekiwaniami adaptacyjnymi, zapisany macierzowo; porównać z 32. |
| 34. [Money Financed Government Deficits and Price Levels](https://intro.quantecon.org/money_inflation.html) | głębiej | Senioraż (seigniorage), dwa stany stacjonarne i wybór równowagi. Mankiw, rozdz. 5.2, PDF s. 152. |
| 35. [Some Unpleasant Monetarist Arithmetic](https://intro.quantecon.org/unpleasant.html) | głębiej | Sargent i Wallace: operacja otwartego rynku dziś a inflacja jutro. |
| 36. [Inflation Rate Laffer Curves](https://intro.quantecon.org/money_inflation_nonlinear.html) | normalnie | Krzywa Laffera dla inflacji i jej „śliska strona” (slippery side). Pokrewny wątek, krzywa Laffera dla podatku od pracy: Varian, dodatek do rozdz. 15, PDF s. 314. |

### Lipiec 2027

Koniec działu o pieniądzu i początek dynamiki stochastycznej.

| Temat | Tryb | Na czym się skupić |
|---|---|---|
| 37. [Laffer Curves with Adaptive Expectations](https://intro.quantecon.org/laffer_adaptive.html) | szybko | Temat 36 z oczekiwaniami adaptacyjnymi; zanotować tylko, co się zmienia. |
| 38. [Inflation During the French Revolution](https://intro.quantecon.org/french_rev.html) | normalnie | Historia i dane: które z modeli 32-37 tłumaczą, co się wtedy działo. |
| 39. [AR(1) Processes](https://intro.quantecon.org/ar1_processes.html) | głębiej | Proces autoregresyjny AR(1), stacjonarność i stabilność asymptotyczna, ergodyczność (ergodicity). |
| 40. [Markov Chains: Basic Concepts](https://intro.quantecon.org/markov_chains_I.html) | głębiej | Macierz przejścia (transition matrix), symulacja, rozkład stacjonarny (stationary distribution). Privault, rozdz. 4, PDF s. 102, i rozdz. 7.2, PDF s. 177. |
| 41. [Markov Chains: Irreducibility and Ergodicity](https://intro.quantecon.org/markov_chains_II.html) | normalnie | Nieprzywiedlność (irreducibility) i ergodyczność: kiedy średnia w czasie równa się średniej z rozkładu. Privault, rozdz. 6 (klasyfikacja stanów, okresowość), PDF s. 158-170, i rozdz. 7.1-7.2 (twierdzenie ergodyczne), PDF s. 174-185. |
| 42. [Univariate Time Series with Matrix Algebra](https://intro.quantecon.org/time_series_with_matrices.html) | normalnie | Model Samuelsona, momenty populacyjne, reprezentacja średniej ruchomej (moving average). Brak ćwiczeń, więc własny eksperyment. |

### Sierpień 2027

Symulacja, optymalizacja i macierze nieujemne.

| Temat | Tryb | Na czym się skupić |
|---|---|---|
| 43. [Monte Carlo and Option Pricing](https://intro.quantecon.org/monte_carlo.html) | normalnie | Metoda Monte Carlo, wycena opcji europejskiej (European call option) przy neutralności wobec ryzyka. Bishop, *Deep Learning*, rozdz. 14.1, PDF s. 445. |
| 44. [Commodity Prices](https://intro.quantecon.org/commod_price.html) | normalnie | Model magazynowania (competitive storage model): równowaga jako punkt stały funkcji cen. Brak ćwiczeń, więc własny eksperyment. |
| 45. [Linear Programming](https://intro.quantecon.org/lp_intro.html) | głębiej | Programowanie liniowe, postać standardowa, rozwiązanie w SciPy, dualność (duality). |
| 46. [Shortest Paths](https://intro.quantecon.org/short_path.html) | szybko | Najkrótsza ścieżka jako pierwsze zetknięcie z programowaniem dynamicznym: koszt dojścia do celu (cost-to-go). |
| 47. [The Perron-Frobenius Theorem](https://intro.quantecon.org/eigen_II.html) | głębiej | Macierze nieujemne i twierdzenie Perrona-Frobeniusa: teoria pod łańcuchami Markowa (40-41) i tematami 48-51. |
| 48. [Input-Output Models](https://intro.quantecon.org/input_output.html) | normalnie | Model przepływów międzygałęziowych (input-output), odwrotność Leontiefa (Leontief inverse), sieci sektorów. |

### Wrzesień 2027

Modele wielowymiarowe i równowaga rynkowa.

| Temat | Tryb | Na czym się skupić |
|---|---|---|
| 49. [A Lake Model of Employment](https://intro.quantecon.org/lake_model_intro.html) | normalnie | Przepływy między zatrudnieniem a bezrobociem, stopa bezrobocia w stanie ustalonym. Mankiw, rozdz. 7.1, PDF s. 223; dwustanowy łańcuch Markowa: Privault, rozdz. 4.5, PDF s. 114. |
| 50. [Networks](https://intro.quantecon.org/networks.html) | normalnie | Grafy, macierz sąsiedztwa (adjacency matrix), miary centralności (centrality). |
| 51. [Measuring Mobility](https://intro.quantecon.org/mobility.html) | normalnie | Macierze mobilności, cztery miary mobilności i czego nie widzą; dane z USA. Długi artykuł, wybrać ćwiczenia z 6. |
| 52. [Supply and Demand with Many Goods](https://intro.quantecon.org/supply_demand_multiple_goods.html) | głębiej | Od funkcji użyteczności do popytu; popyt Marshalla, Hicksa i Frischa. Najdłuższy artykuł kursu. Varian, rozdz. 5-6, PDF s. 99-144, i rozdz. 8 (równanie Słuckiego, popyt skompensowany), PDF s. 163 i 181; mnożniki Lagrange'a: skrypt AM II, rozdz. 3.6, PDF s. 77. |
| 53. [Market Equilibrium with Heterogeneity](https://intro.quantecon.org/supply_demand_heterogeneity.html) | głębiej | Gospodarka wymiany z różnymi konsumentami, konsument reprezentatywny, wagi Negishiego i pierwsze twierdzenie ekonomii dobrobytu (first welfare theorem). Varian, rozdz. 31, PDF s. 609, w tym pierwsze twierdzenie ekonomii dobrobytu, PDF s. 623. |

### Pakiety

Większość potrzebnych pakietów dodamy już w kursie 1 (`pandas`, `wbgapi`, `yfinance`, `seaborn`, `sympy`, `numba`, `quantecon`, `networkx`). Nowe dochodzą przy tematach:

| Temat | Pakiety |
|---|---|
| 3 | `pandas-datareader` |
| 4 | `xlrd` |
| 5 | `plotly` |
| 11 | `statsmodels` |
| 48 | `quantecon-book-networks==1.6` (artykuł przypina tę wersję) |

- Wszystkie się instalują i importują na Pythonie 3.14 w Windows (sprawdzone 15 grudnia 2026).
- `pandas-datareader` nie jest już rozwijany, więc pobieranie danych z FRED w temacie 3 może nie zadziałać. Wtedy pobierzemy plik CSV prosto z FRED i zaznaczymy zmianę w notatniku.
- Tematy 3, 5, 7-9, 11, 13 i 44 pobierają bieżące dane przez `yfinance`, `wbgapi` albo z FRED, więc wyniki mogą się różnić od tych w artykule.

### Gdy zabraknie czasu

- Kurs 2 zaczyna się dopiero po skończeniu kursu 1. Jeśli styczeń się przedłuży, przesuwamy cały harmonogram, zamiast ściskać luty.
- Najpierw skracamy 16, 28, 31, 37 i 46. Tematów 10, 13, 24, 26, 32 i 47 nie skracamy.
- Punkty kontrolne: koniec marca przy temacie 17, koniec czerwca przy 36. Przy wyraźnym opóźnieniu ustalamy wspólnie, co skrócić albo przesunąć na październik.

### Kurs uznajemy za skończony, gdy

- wszystkie 53 tematy mają plik TOPIC ze skrótem dyskusji i notatnik, który wykonuje się od początku do końca,
- potrafisz wyestymować parametry rozkładu metodą momentów i metodą największej wiarygodności i powiedzieć, czym różnią się wyniki,
- potrafisz znaleźć stan ustalony prostego modelu dynamicznego (np. Solowa) i ocenić jego stabilność,
- potrafisz wyjaśnić, czym są wartości własne macierzy przejścia łańcucha Markowa i co mówią o rozkładzie stacjonarnym.
