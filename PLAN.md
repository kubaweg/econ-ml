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

0. Przygotowanie [CLAUDE.md](CLAUDE.md) z opisem trybu naszej pracy.
1. [Kurs 1: Python Programming](#kurs-1-python-programming-styczeń-2027), styczeń 2027.
2. [Kurs 2: A First Course in Quantitative Economics](#kurs-2-a-first-course-in-quantitative-economics-luty-wrzesień-2027), luty-wrzesień 2027.
3. [Kurs 3: Intermediate Quantitative Economics with Python](#kurs-3-intermediate-quantitative-economics-with-python-październik-2027-wrzesień-2030), październik 2027-wrzesień 2030.
4. [Kurs 4: Advanced Quantitative Economics with Python](#kurs-4-advanced-quantitative-economics-with-python-październik-2030-sierpień-2032), październik 2030-sierpień 2032.

Uzupełnienia:

- <https://aeturrell.github.io/coding-for-economists>
- <https://github.com/wmutschl/Quantitative-Macroeconomics>
- <https://matheusfacure.github.io/python-causality-handbook>
- <https://lost-stats.github.io>

Co świadomie zostawiliśmy poza planem: [out-of-scope.md](out-of-scope.md).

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

## Kurs 3: Intermediate Quantitative Economics with Python (październik 2027-wrzesień 2030)

162 tematy w 36 miesięcy, w kolejności z kursu: średnio 4,5 tematu na miesiąc. Od 3 do 6 tematów w miesiącu, zależnie od objętości: działy z krótkimi artykułami z kodem (szukanie pracy, optymalne oszczędzanie, problem wahań dochodu) idą po 6, a działy teoretyczne z długimi artykułami (statystyka i informacja, geometria informacji, krzywa Phillipsa) po 3-4. Kurs urósł od czasu pierwotnego planu: ma 162 tematy, nie 161. Końcowe strony techniczne (Troubleshooting, References, Execution Statistics) pomijamy. Spis treści sprawdzony 15 grudnia 2026.

Tryby pracy jak w kursie 1. Kilka tematów powtarza materiał z kursów 1 i 2; przy nich zaznaczam, z którym tematem porównać, i zwykle wystarcza tryb szybki. Odnośniki do książek z `sources/` podają rozdział i numer strony w pliku PDF (nie numer wydrukowany na stronie książki); przy tematach bez odnośnika w naszych PDF-ach nie ma pasującego rozdziału.

### Październik 2027

Narzędzia: algebra liniowa w praktyce.

| Temat | Tryb | Na czym się skupić |
|---|---|---|
| 1. [Modeling COVID-19](https://python.quantecon.org/sir_model.html) | szybko | Model SEIR jako układ równań różniczkowych zwyczajnych (ODE) rozwiązywany numerycznie. |
| 2. [Linear Algebra](https://python.quantecon.org/linear_algebra.html) | szybko | Powtórka tematów 17 i 24 z kursu 2; doczytać „Further topics”: szereg Neumanna, macierze dodatnio określone (positive definite), różniczkowanie form kwadratowych (skrypt AM II, rozdz. 2.5.5, PDF s. 54). |
| 3. [QR Decomposition](https://python.quantecon.org/qr_decomp.html) | normalnie | Proces Grama-Schmidta, rozkład QR i liczenie wartości własnych algorytmem QR. *The Elements of Statistical Learning*, rozdz. 3.2.3 (QR w regresji), PDF s. 71-74; rzut ortogonalny: Bingham i Fry, rozdz. 3.6, PDF s. 99. |
| 4. [Circulant Matrices](https://python.quantecon.org/eig_circulant.html) | normalnie | Macierze cyrkulacyjne (circulant matrices), macierze permutacji i dyskretna transformata Fouriera (DFT). Szeregi Fouriera: skrypt AM I, dodatek A, PDF s. 283. |
| 5. [Singular Value Decomposition (SVD)](https://python.quantecon.org/svd_intro.html) | głębiej | Rozkład według wartości osobliwych, cztery podprzestrzenie fundamentalne, twierdzenie Eckarta-Younga, PCA. *The Elements of Statistical Learning*, rozdz. 14.5.1, PDF s. 553; Bishop, *PRML*, rozdz. 12.1, PDF s. 581; Bishop, *Deep Learning*, rozdz. 16.1, PDF s. 511. |
| 6. [VARs and DMDs](https://python.quantecon.org/var_dmd.html) | normalnie | Wektorowa autoregresja (VAR) pierwszego rzędu i jej przybliżenie niskiego rzędu przez dynamiczny rozkład modów (DMD). Zastosowanie tematu 5. |

### Listopad 2027

Metoda Newtona i podstawy rachunku prawdopodobieństwa.

| Temat | Tryb | Na czym się skupić |
|---|---|---|
| 7. [Using Newton's Method to Solve Economic Models](https://python.quantecon.org/newton_method.html) | normalnie | Metoda Newtona dla punktu stałego i miejsca zerowego, wersja wielowymiarowa z JAX-em; równowaga na wielu rynkach. Metoda Newtona: skrypt AM I, rozdz. 6.A, PDF s. 158; twierdzenie Banacha o punkcie stałym: skrypt AM II, rozdz. 3.1, PDF s. 62. |
| 8. [Elementary Probability with Matrices](https://python.quantecon.org/prob_matrix.html) | normalnie | Rozkłady łączne, brzegowe i warunkowe zapisane jako macierze; kopuły (copulas). Porządkuje to, co znamy z kursu 2. Privault, rozdz. 1.4-1.6, PDF s. 24-45. |
| 9. [Some Probability Distributions](https://python.quantecon.org/stats_examples.html) | szybko | Katalog rozkładów; ciekawostka: rozkład Benforda (Newcomb-Benford). |
| 10. [LLN and CLT](https://python.quantecon.org/lln_clt.html) | szybko | Powtórka tematu 10 z kursu 2; nowe są dowód LLN, wersja wielowymiarowa CLT i 2 ćwiczenia. |
| 11. [Two Meanings of Probability](https://python.quantecon.org/prob_meaning.html) | normalnie | Prawdopodobieństwo częstościowe a bayesowskie (frequentist vs Bayesian) na jednym przykładzie; rozkład sprzężony (conjugate prior). Bishop, *Deep Learning*, rozdz. 2.6, PDF s. 74; Bishop, *PRML*, rozdz. 1.2.3, PDF s. 41. |
| 12. [Multivariate Hypergeometric Distribution](https://python.quantecon.org/multi_hyper.html) | szybko | Losowanie bez zwracania i test, czy przydział grantów był losowy. |

### Grudzień 2027

Rozkład normalny wielowymiarowy, sieci neuronowe i ankiety.

| Temat | Tryb | Na czym się skupić |
|---|---|---|
| 13. [Multivariate Normal Distribution](https://python.quantecon.org/multivariate_normal.html) | głębiej | Rozkłady warunkowe, rozkład Choleskiego, filtrowanie i prognozowanie, model czynnikowy (factor model), PCA. Najdłuższy artykuł tego działu, a podstawa filtra Kalmana z tematu 59. Bingham i Fry, rozdz. 4.3-4.5, PDF s. 118-133; Bishop, *PRML*, rozdz. 2.3.1-2.3.3 (rozkłady warunkowe i brzegowe), PDF s. 105-112; Bishop, *Deep Learning*, rozdz. 3.2, PDF s. 89. |
| 14. [Fault Tree Uncertainties](https://python.quantecon.org/hoist_failure.html) | normalnie | Splot rozkładów (convolution) liczony przez dyskretyzację rozkładu log-normalnego; drzewo awarii. |
| 15. [Introduction to Artificial Neural Networks](https://python.quantecon.org/back_prop.html) | normalnie | Sieć neuronowa jako złożenie funkcji, propagacja wsteczna (back propagation) jako reguła łańcuchowa; wraca temat 16 z kursu 1. Bishop, *Deep Learning*, rozdz. 8.1 (propagacja wsteczna), PDF s. 251; Bishop, *PRML*, rozdz. 5.3, PDF s. 261; *The Elements of Statistical Learning*, rozdz. 11.3-11.4, PDF s. 411-416. |
| 16. [Randomized Response Surveys](https://python.quantecon.org/rand_resp.html) | normalnie | Metoda Warnera: jak zapytać o drażliwą rzecz i nadal oszacować odsetek. |
| 17. [Expected Utilities of Random Responses](https://python.quantecon.org/util_rand_resp.html) | szybko | Ciąg dalszy 16: miary prywatności i projekt ankiety z punktu widzenia użyteczności respondenta. |

### Styczeń 2028

Wnioskowanie bayesowskie w praktyce i miary rozbieżności.

| Temat | Tryb | Na czym się skupić |
|---|---|---|
| 18. [Non-Conjugate Priors](https://python.quantecon.org/bayes_nonconj.html) | głębiej | Gdy rozkład a posteriori nie ma wzoru: MCMC i wnioskowanie wariacyjne (variational inference) w NumPyro. Bishop, *Deep Learning*, rozdz. 14.2 (MCMC), PDF s. 455; Bishop, *PRML*, rozdz. 11.2, PDF s. 557, i rozdz. 10.1 (wnioskowanie wariacyjne), PDF s. 482; Privault, rozdz. 7.3, PDF s. 189. |
| 19. [Posterior Distributions for AR(1) Parameters](https://python.quantecon.org/ar1_bayes.html) | normalnie | Estymacja bayesowska AR(1) w PyMC i NumPyro; jak warunek początkowy zmienia wynik. Bishop, *PRML*, rozdz. 3.3 (bayesowska regresja liniowa), PDF s. 172. |
| 20. [Forecasting an AR(1) Process](https://python.quantecon.org/ar1_turningpts.html) | normalnie | Rozkład predykcyjny (predictive distribution) własności ścieżki, np. punktów zwrotnych, z uwzględnieniem niepewności parametrów. |
| 21. [Statistical Divergence Measures](https://python.quantecon.org/divergence_measures.html) | głębiej | Entropia, entropia krzyżowa (cross-entropy), dywergencja Kullbacka-Leiblera, Jensena-Shannona i entropia Chernoffa. Język całego działu. Bishop, *Deep Learning*, rozdz. 2.5, PDF s. 66 (dywergencja KL: rozdz. 2.5.5, PDF s. 71); Bishop, *PRML*, rozdz. 1.6, PDF s. 68. |

### Luty 2028

Procesy ilorazu wiarygodności.

| Temat | Tryb | Na czym się skupić |
|---|---|---|
| 22. [Likelihood Ratio Processes](https://python.quantecon.org/likelihood_ratio_process.html) | głębiej | Proces ilorazu wiarygodności (likelihood ratio process), jego dziwna własność (zbiega do zera, choć ma średnią 1) i test Neymana-Pearsona. Fundament tematów 23-38. |
| 23. [Heterogeneous Beliefs and Financial Markets](https://python.quantecon.org/likelihood_ratio_process_2.html) | normalnie | Model Blume'a i Easleya: kto z inwestorów o różnych przekonaniach przetrwa na rynku. Długi, wybrać ćwiczenia z 7. |
| 24. [Likelihood Processes For VAR Models](https://python.quantecon.org/likelihood_var.html) | normalnie | Iloraz wiarygodności dla modeli VAR i tempo dywergencji KL; zastosowanie do modelu Samuelsona. |
| 25. [Mean of a Likelihood Ratio Process](https://python.quantecon.org/imp_sample.html) | normalnie | Losowanie ważone (importance sampling): jak policzyć średnią, której zwykła symulacja nie widzi. Bishop, *Deep Learning*, rozdz. 14.1.5, PDF s. 452; Bishop, *PRML*, rozdz. 11.1.4, PDF s. 552. |

### Marzec 2028

Sekwencyjne podejmowanie decyzji i uczenie bayesowskie.

| Temat | Tryb | Na czym się skupić |
|---|---|---|
| 26. [A Problem that Stumped Milton Friedman](https://python.quantecon.org/wald_friedman.html) | głębiej | Test sekwencyjny Walda (sequential probability ratio test) a test Neymana-Pearsona; ile obserwacji wystarczy. Moment zatrzymania (stopping time): Privault, rozdz. 10.3, PDF s. 276. |
| 27. [A Bayesian Formulation of Friedman and Wald's Problem](https://python.quantecon.org/wald_friedman_2.html) | normalnie | Ten sam problem jako programowanie dynamiczne (dynamic programming); pierwsze spotkanie z równaniem Bellmana w tym kursie. |
| 28. [Exchangeability and Bayesian Updating](https://python.quantecon.org/exchangeable.html) | normalnie | Wymienność (exchangeability) a niezależność: kiedy przeszłe obserwacje uczą o przyszłych. |
| 29. [Likelihood Ratio Processes and Bayesian Learning](https://python.quantecon.org/likelihood_bayes.html) | głębiej | Prawdopodobieństwo a posteriori jako funkcja ilorazu wiarygodności; martyngały (martingales). Łączy tematy 22 i 28. Privault, rozdz. 10.1-10.2, PDF s. 273-276. |

### Kwiecień 2028

Wartość informacji.

| Temat | Tryb | Na czym się skupić |
|---|---|---|
| 30. [Blackwell's Theorem on Comparing Experiments](https://python.quantecon.org/blackwell_kihlstrom.html) | głębiej | Kiedy jeden eksperyment jest bardziej informatywny od drugiego: trzy równoważne kryteria i interpretacja Kihlstroma. |
| 31. [Incentives for Information Transfer](https://python.quantecon.org/information_transfer.html) | normalnie | Planista i agent: kiedy opłaca się mówić prawdę i dlaczego lepsza informacja może zaszkodzić. Najdłuższy artykuł działu, wybrać ćwiczenia. Tło: asymetria informacji, Varian, rozdz. 37, PDF s. 745. |
| 32. [Information and Market Equilibrium](https://python.quantecon.org/information_market_equilibrium.html) | normalnie | Ceny ujawniające informację (price revelation) i uczenie się z cen. |
| 33. [Incorrect Models](https://python.quantecon.org/mix_model.html) | normalnie | Czego uczy się agent ze złym modelem: granicę wyznacza dywergencja KL. Mieszaniny rozkładów: Bishop, *PRML*, rozdz. 9.2, PDF s. 450. |

### Maj 2028

Uczenie się, przetrwanie na rynku i cena informacji.

| Temat | Tryb | Na czym się skupić |
|---|---|---|
| 34. [Bayesian versus Frequentist Decision Rules](https://python.quantecon.org/navy_captain.html) | normalnie | Czy intuicja kapitana marynarki była słuszna: reguła bayesowska a częstościowa w problemie z tematu 26. |
| 35. [Merging of Opinions: The Blackwell-Dubins Theorem](https://python.quantecon.org/merging_of_opinions.html) | normalnie | Kiedy różne przekonania początkowe zbiegają się pod wpływem danych, a kiedy nie (twierdzenie Kakutaniego). Martyngały: Privault, rozdz. 10.2, PDF s. 275. |
| 36. [Survival and Long-Run Dynamics under Recursive Preferences](https://python.quantecon.org/survival_recursive_preferences.html) | normalnie | Temat 23 z preferencjami rekurencyjnymi (recursive preferences): przetrwać może też ten, kto się myli. Wybrać ćwiczenia z 8. |
| 37. [The Design and Price of Information](https://python.quantecon.org/pricing_information.html) | normalnie | Sprzedawca informacji: jak zaprojektować i wycenić eksperyment dla kupujących różnego typu. |

### Czerwiec 2028

Koniec działu o informacji i początek geometrii informacji.

| Temat | Tryb | Na czym się skupić |
|---|---|---|
| 38. [Market Diffusion with Two-Sided Learning](https://python.quantecon.org/market_diffusion.html) | normalnie | Dyfuzja nowego produktu, gdy uczą się obie strony rynku: najpierw za dużo eksperymentowania, potem za mało. |
| 39. [Exponential Family and Maximum Entropy](https://python.quantecon.org/exponential_families.html) | głębiej | Rodzina wykładnicza (exponential family), dwa układy współrzędnych i zasada maksymalnej entropii. Podstawa tematów 40-48. Bishop, *PRML*, rozdz. 2.4, PDF s. 133; Bishop, *Deep Learning*, rozdz. 3.4, PDF s. 113. |
| 40. [Information Projections](https://python.quantecon.org/information_projections.html) | głębiej | Rzuty informacyjne i „twierdzenie Pitagorasa” dla dywergencji KL; MLE jako rzut. Rzut ortogonalny i twierdzenie Pitagorasa w regresji: Bingham i Fry, rozdz. 3.6, PDF s. 99. |

### Lipiec 2028

Modele źle wyspecyfikowane i wybór momentów.

| Temat | Tryb | Na czym się skupić |
|---|---|---|
| 41. [Approximation Errors in Time Series Models](https://python.quantecon.org/approximation_errors.html) | normalnie | Co traci źle wyspecyfikowana autoregresja; rozłożone opóźnienia (distributed lags) i wyrównanie sezonowe. |
| 42. [Specification Tests](https://python.quantecon.org/specification_tests.html) | normalnie | Test Wu-Hausmana i test egzogeniczności Hansena-Sargenta: porównanie dwóch estymatorów. |
| 43. [Which Moments to Match?](https://python.quantecon.org/gallant_tauchen.html) | normalnie | Efektywna metoda momentów (efficient method of moments) Gallanta i Tauchena: dlaczego dopasowywać funkcję score. |
| 44. [Turbulence, Earnings Instability, and Indirect Inference](https://python.quantecon.org/turbulence_inference.html) | normalnie | Wnioskowanie pośrednie (indirect inference) na przykładzie niestabilności zarobków. |

### Sierpień 2028

Rzuty informacyjne w makroekonomii.

| Temat | Tryb | Na czym się skupić |
|---|---|---|
| 45. [Matching a Ramsey Model to a Descriptive Model](https://python.quantecon.org/ramsey_projection.html) | normalnie | Model Ramseya rzutowany na prosty model opisowy faktów o wzroście; funkcja wiążąca (binding function). |
| 46. [Hyperinflation and Information Projection](https://python.quantecon.org/info_projection.html) | normalnie | Model Cagana z tematu 32 kursu 2, tym razem od strony estymacji. |
| 47. [Rational Inattention and Endogenous Information](https://python.quantecon.org/rational_inattention.html) | głębiej | Racjonalna nieuwaga (rational inattention): informacja ma koszt mierzony entropią. |
| 48. [An Inattentive Permanent Income Consumer](https://python.quantecon.org/inattentive_permanent_income.html) | normalnie | Konsument z teorii dochodu permanentnego, który płaci za informację o własnym dochodzie. |

### Wrzesień 2028

Programowanie liniowe i pierwsze łańcuchy Markowa.

| Temat | Tryb | Na czym się skupić |
|---|---|---|
| 49. [Optimal Transport](https://python.quantecon.org/opt_transport.html) | normalnie | Problem transportowy jako program liniowy, problem dualny i pakiet POT. Powtórka tematu 45 z kursu 2. |
| 50. [Von Neumann Growth Model (and a Generalization)](https://python.quantecon.org/von_neumann_model.html) | normalnie | Model wzrostu von Neumanna, dualność i interpretacja jako gra dwuosobowa o sumie zerowej. Brak ćwiczeń, więc własny eksperyment. |
| 51. [Pareto Distributions and Aggregate Production Functions](https://python.quantecon.org/houthakker_aggregation.html) | normalnie | Agregacja Houthakkera: jak z rozkładu Pareto technologii powstaje funkcja Cobba-Douglasa. |
| 52. [Finite Markov Chains](https://python.quantecon.org/finite_markov.html) | szybko | Porównać z tematami 40-41 kursu 2; nowa jest okresowość (aperiodicity) i liczenie wartości oczekiwanych. Privault, rozdz. 6.5 (okresowość), PDF s. 168. |
| 53. [Inventory Dynamics](https://python.quantecon.org/inventory_dynamics.html) | szybko | Polityka zapasów (s, S) i jej rozkłady brzegowe. |

### Październik 2028

Liniowe modele przestrzeni stanów i dynamika rozkładów.

| Temat | Tryb | Na czym się skupić |
|---|---|---|
| 54. [Linear State Space Models](https://python.quantecon.org/linear_models.html) | głębiej | Model przestrzeni stanów (state space model), momenty, stacjonarność, prognozowanie. Narzędzie do tematów 55-64 i działu LQ. Bishop, *PRML*, rozdz. 13.3, PDF s. 655. |
| 55. [Samuelson Multiplier-Accelerator](https://python.quantecon.org/samuelson.html) | normalnie | Model z tematu 42 kursu 2, tym razem jako model przestrzeni stanów z szokami. |
| 56. [The Acceleration Principle and the Nature of Business Cycles](https://python.quantecon.org/chow_business_cycles.html) | normalnie | Zasada akceleracji, autokowariancje i widmo (spectrum): skąd biorą się cykle. |
| 57. [Kesten Processes and Firm Dynamics](https://python.quantecon.org/kesten_processes.html) | normalnie | Procesy Kestena generują grube ogony; prawo Gibrata dla wielkości firm. Powtórka tematu 11 z kursu 2. |
| 58. [Wealth Distribution Dynamics](https://python.quantecon.org/wealth_dynamics.html) | normalnie | Symulacja rozkładu majątku, krzywa Lorenza i Gini z tematu 5 kursu 2. |

### Listopad 2028

Filtr Kalmana.

| Temat | Tryb | Na czym się skupić |
|---|---|---|
| 59. [A First Look at the Kalman Filter](https://python.quantecon.org/kalman.html) | głębiej | Filtr Kalmana (Kalman filter) jako bayesowska aktualizacja rozkładu normalnego z tematu 13; zbieżność. Bishop, *PRML*, rozdz. 13.3.1, PDF s. 658. |
| 60. [Another Look at the Kalman Filter](https://python.quantecon.org/kalman_2.html) | normalnie | Firma uczy się produktywności pracownika; reprezentacja innowacyjna (innovations representation). |
| 61. [The Kalman Filter and Vector Autoregressions](https://python.quantecon.org/kalman_filter_var.html) | normalnie | Filtr Kalmana a proces Grama-Schmidta z tematu 3 i model VAR; faktoryzacja spektralna. Ukryte modele Markowa (hidden Markov models): Bishop, *PRML*, rozdz. 13.2, PDF s. 630. |
| 62. [Vector Autoregressions for Subsets of Variables](https://python.quantecon.org/var_subsets.html) | normalnie | Co się dzieje z VAR-em, gdy pominiemy część zmiennych. |

### Grudzień 2028

Pomiary i start działu o szukaniu pracy.

| Temat | Tryb | Na czym się skupić |
|---|---|---|
| 63. [Organization Capital](https://python.quantecon.org/organization_capital.html) | szybko | Informacja o pracownikach jako kapitał organizacyjny firmy. |
| 64. [Two Models of Measurements and the Investment Accelerator](https://python.quantecon.org/measurement_models.html) | normalnie | Błędy pomiaru w statystyce publicznej: dwa modele urzędu statystycznego. |
| 65. [Job Search I: The McCall Search Model](https://python.quantecon.org/mccall_model.html) | głębiej | Równanie Bellmana, iteracja funkcji wartości (value function iteration) i płaca rezerwacyjna (reservation wage). Najważniejsza metoda drugiej połowy kursu. Mankiw, rozdz. 7.2, PDF s. 226; dlaczego iteracja jest zbieżna: twierdzenie Banacha o punkcie stałym, skrypt AM II, rozdz. 3.1, PDF s. 62. |
| 66. [Job Search II: Search and Separation](https://python.quantecon.org/mccall_model_with_separation.html) | normalnie | Model z utratą pracy; uproszczenie przez zmianę zmiennych. |
| 67. [Job Search III: Search with Separation and Markov Wages](https://python.quantecon.org/mccall_model_with_sep_markov.html) | normalnie | Płace jako łańcuch Markowa; stopa bezrobocia z symulacji. |

### Styczeń 2029

Szukanie pracy: rozszerzenia.

| Temat | Tryb | Na czym się skupić |
|---|---|---|
| 68. [Job Search IV: Fitted Value Function Iteration](https://python.quantecon.org/mccall_fitted_vfi.html) | normalnie | Iteracja funkcji wartości z interpolacją, gdy stan jest ciągły. |
| 69. [Job Search V: Risk-Sensitive Preferences](https://python.quantecon.org/mccall_risk.html) | normalnie | Preferencje wrażliwe na ryzyko (risk-sensitive preferences) w modelu McCalla. |
| 70. [Job Search VI: Persistent and Transitory Wage Shocks](https://python.quantecon.org/mccall_persist_trans.html) | szybko | Szoki trwałe i przejściowe; długość bezrobocia. |
| 71. [Job Search VII: Modeling Career Choice](https://python.quantecon.org/career.html) | normalnie | Wybór zawodu i stanowiska: kiedy zmienić jedno, a kiedy oba. |
| 72. [Job Search VIII: On-the-Job Search](https://python.quantecon.org/jv.html) | normalnie | Szukanie lepszej pracy w trakcie zatrudnienia a inwestycja w kapitał ludzki. |
| 73. [Job Search IX: Search with Learning](https://python.quantecon.org/odu.html) | głębiej | Bezrobotny nie zna rozkładu płac i uczy się go po bayesowsku; łączy dział o szukaniu z działem o uczeniu się. |

### Luty 2029

Uczenie ze wzmocnieniem i optymalne oszczędzanie.

| Temat | Tryb | Na czym się skupić |
|---|---|---|
| 74. [Inventory Management via Q-Learning](https://python.quantecon.org/inventory_q.html) | normalnie | Q-learning: to samo zadanie co programowanie dynamiczne, ale bez znajomości modelu. |
| 75. [Risk-Sensitive Inventory Management via Q-Learning](https://python.quantecon.org/rs_inventory_q.html) | szybko | Temat 74 z preferencjami wrażliwymi na ryzyko. |
| 76. [Job Search X: Search with Q-Learning](https://python.quantecon.org/mccall_q.html) | normalnie | Model McCalla rozwiązany Q-learningiem; porównać z wynikiem z tematu 65. |
| 77. [Optimal Savings I: Cake Eating](https://python.quantecon.org/os.html) | głębiej | Problem jedzenia ciastka (cake eating): funkcja wartości, polityka optymalna i równanie Eulera (Euler equation). Mankiw, rozdz. 16.2, PDF s. 519; Varian, rozdz. 10, PDF s. 208. |
| 78. [Optimal Savings II: Numerical Cake Eating](https://python.quantecon.org/os_numerical.html) | normalnie | Iteracja funkcji wartości dla 77 i porównanie z rozwiązaniem analitycznym. |
| 79. [Optimal Savings III: Stochastic Returns](https://python.quantecon.org/os_stochastic.html) | normalnie | Losowe stopy zwrotu z oszczędności. |

### Marzec 2029

Metody rozwiązywania i problem wahań dochodu.

| Temat | Tryb | Na czym się skupić |
|---|---|---|
| 80. [Optimal Savings IV: Time Iteration](https://python.quantecon.org/os_time_iter.html) | normalnie | Iteracja po czasie (time iteration) na równaniu Eulera zamiast na funkcji wartości. |
| 81. [Optimal Savings V: The Endogenous Grid Method](https://python.quantecon.org/os_egm.html) | głębiej | Metoda siatki endogenicznej (endogenous grid method, EGM): dlaczego eliminuje szukanie pierwiastków. |
| 82. [Optimal Savings VI: EGM with JAX](https://python.quantecon.org/os_egm_jax.html) | szybko | Temat 81 w JAX-ie; porównać czasy. |
| 83. [The Income Fluctuation Problem I: Discretization and VFI](https://python.quantecon.org/ifp_discrete.html) | normalnie | Problem wahań dochodu (income fluctuation problem): oszczędzanie przy niepewnym dochodzie i ograniczeniu zadłużenia. |
| 84. [The Income Fluctuation Problem II: Optimistic Policy Iteration](https://python.quantecon.org/ifp_opi.html) | normalnie | Optymistyczna iteracja polityki (optimistic policy iteration) a iteracja funkcji wartości. |
| 85. [The Income Fluctuation Problem III: The Endogenous Grid Method](https://python.quantecon.org/ifp_egm.html) | normalnie | EGM dla problemu wahań dochodu, NumPy a JAX. |

### Kwiecień 2029

Koniec problemu wahań dochodu i sterowanie LQ.

| Temat | Tryb | Na czym się skupić |
|---|---|---|
| 86. [The Income Fluctuation Problem IV: Transient Income Shocks](https://python.quantecon.org/ifp_egm_transient_shocks.html) | normalnie | Szoki przejściowe i nierówność majątkowa z symulacji. |
| 87. [The Income Fluctuation Problem V: Stochastic Returns on Assets](https://python.quantecon.org/ifp_advanced.html) | normalnie | Losowe stopy zwrotu: skąd grube ogony rozkładu majątku. Łączy z tematem 57. |
| 88. [LQ Control: Foundations](https://python.quantecon.org/lqcontrol.html) | głębiej | Sterowanie liniowo-kwadratowe (LQ control) i równanie Riccatiego. Narzędzie do tematów 89-100. |
| 89. [Lagrangian for LQ Control](https://python.quantecon.org/lagrangian_lqdp.html) | normalnie | Ten sam problem przez lagranżian: dynamika stanu i zmiennej sprzężonej (costate), rozkład Schura. Mnożniki Lagrange'a: skrypt AM II, rozdz. 3.6, PDF s. 77. |
| 90. [Eliminating Cross Products](https://python.quantecon.org/cross_product_trick.html) | szybko | Krótka sztuczka algebraiczna i dualność sterowania LQ z filtrem Kalmana. |

### Maj 2029

Dochód permanentny.

| Temat | Tryb | Na czym się skupić |
|---|---|---|
| 91. [The Permanent Income Model](https://python.quantecon.org/perm_income.html) | głębiej | Model Halla: konsumpcja jako błądzenie losowe (random walk). Rozwija temat 21 z kursu 2. Mankiw, rozdz. 16.4-16.5, PDF s. 532-536. |
| 92. [Permanent Income II: LQ Techniques](https://python.quantecon.org/perm_income_cons.html) | normalnie | Temat 91 rozwiązany metodami LQ. |
| 93. [Robust Permanent Income and Pricing](https://python.quantecon.org/robust_permanent_income.html) | normalnie | Odporność (robustness) na błędy modelu i równoważność obserwacyjna z awersją do ryzyka; cena rynkowa ryzyka. |
| 94. [Certainty Equivalence](https://python.quantecon.org/theil_1.html) | normalnie | Zasada pewności ekwiwalentnej (certainty equivalence) Theila i Simona. |

### Czerwiec 2029

Niepewność modelu i wygładzanie konsumpcji.

| Temat | Tryb | Na czym się skupić |
|---|---|---|
| 95. [Certainty Equivalence and Model Uncertainty](https://python.quantecon.org/theil_2.html) | normalnie | Co z pewnością ekwiwalentną zostaje, gdy decydent nie ufa modelowi. |
| 96. [The LQ Permanent Income Model](https://python.quantecon.org/lq_permanent_income.html) | normalnie | Standardowy model LQ dochodu permanentnego; same ćwiczenia, więc dobra powtórka 91-92. |
| 97. [Consumption Smoothing with Incomplete and Complete Markets](https://python.quantecon.org/lq_bewley_complete_markets.html) | normalnie | Rynki niezupełne a zupełne (incomplete, complete markets): rozchodzenie się konsumpcji w przekroju. |
| 98. [Robust Consumption Smoothing and Precautionary Savings](https://python.quantecon.org/lq_robust_smoothing.html) | normalnie | Oszczędności przezornościowe (precautionary savings) z odporności; prawdopodobieństwo błędu wykrycia. |

### Lipiec 2029

Koniec działu LQ i początek ograniczonej racjonalności.

| Temat | Tryb | Na czym się skupić |
|---|---|---|
| 99. [A Robust LQ Bewley Model](https://python.quantecon.org/lq_robust_bewley.html) | normalnie | Gospodarka Bewleya z odpornymi agentami. |
| 100. [Production Smoothing via Inventories](https://python.quantecon.org/lq_inventories.html) | normalnie | Firma wygładza produkcję zapasami; seria przykładów LQ. |
| 101. [A Peculiar Definition of Bounded Rationality](https://python.quantecon.org/bounded_rationality.html) | normalnie | Oczekiwania racjonalne jako punkt stały i uczący się agenci, którzy do niego zmierzają. |
| 102. [Adaptive Agents in an Overlapping Generations Monetary Economy](https://python.quantecon.org/olg_adaptive_money.html) | normalnie | Model OLG z pieniądzem z tematów 29 i 34 kursu 2, z adaptacyjnymi agentami; który stan stacjonarny wybiera uczenie. Wybrać ćwiczenia z 7. |

### Sierpień 2029

Uczenie się i sztuczni agenci.

| Temat | Tryb | Na czym się skupić |
|---|---|---|
| 103. [Learning, Approximation, and Equilibrium Computation](https://python.quantecon.org/learning_approximation.html) | normalnie | Sparametryzowane oczekiwania (parameterized expectations): uczenie się jako metoda liczenia równowagi. |
| 104. [Exchange Rate Indeterminacy, Learning, and Experiments](https://python.quantecon.org/exchange_rate_learning.html) | normalnie | Nieoznaczoność kursu walutowego, uczenie metodą Newtona i dane z eksperymentów laboratoryjnych. |
| 105. [Networks, Genetic Algorithms, and Classifier Systems](https://python.quantecon.org/genetic_classifier.html) | normalnie | Perceptron, sieć Hopfielda, algorytm genetyczny i systemy klasyfikatorów. Perceptron: *The Elements of Statistical Learning*, rozdz. 4.5.1, PDF s. 149; Bishop, *PRML*, rozdz. 4.1.7, PDF s. 212. |
| 106. [Money as a Medium of Exchange among Artificially Intelligent Agents](https://python.quantecon.org/marimon_mcgrattan_sargent.html) | normalnie | Model Kiyotakiego-Wrighta: czy sztuczni agenci sami wybiorą pieniądz. Najdłuższy artykuł kursu, więc 1-2 ćwiczenia. |

### Wrzesień 2029

Ograniczona racjonalność i początek krzywej Phillipsa.

| Temat | Tryb | Na czym się skupić |
|---|---|---|
| 107. [1993 Prospects for Bounded Rationality in Macroeconomics](https://python.quantecon.org/prospects_bounded_rationality.html) | szybko | Esej podsumowujący dział; przeczytać i podyskutować. |
| 108. [The Rise and Fall of U.S. Inflation](https://python.quantecon.org/phillips_two_stories.html) | głębiej | Krzywa Phillipsa w danych i dwie interpretacje: triumf teorii czy szczęście; krytyka Lucasa (Lucas critique). Mankiw, rozdz. 14.2, PDF s. 457, i rozdz. 18.1 (krytyka Lucasa), PDF s. 575. |
| 109. [The Credibility Problem](https://python.quantecon.org/phillips_credibility.html) | głębiej | Równowaga Nasha a Ramseya: problem niespójności czasowej (time inconsistency) polityki pieniężnej. Mankiw, rozdz. 18.2, PDF s. 580, i dodatek do rozdz. 18, PDF s. 590. |
| 110. [Credible Government Policies](https://python.quantecon.org/phillips_credible_policies.html) | normalnie | Gra powtarzana, obiecane wartości (promised values) i metoda Abreu-Pearce'a-Stacchettiego. Gry powtarzane: Varian, rozdz. 28.5, PDF s. 555. |

### Październik 2029

Krzywa Phillipsa: oczekiwania i równowagi samopotwierdzające.

| Temat | Tryb | Na czym się skupić |
|---|---|---|
| 111. [Adaptive Expectations and the Phelps Problem](https://python.quantecon.org/phillips_adaptive.html) | normalnie | Problem Phelpsa przy oczekiwaniach adaptacyjnych, ścieżki dezinflacji i wskaźnik poświęcenia (sacrifice ratio). Mankiw, rozdz. 14.2, PDF s. 457-465. |
| 112. [Optimal Misspecified Beliefs](https://python.quantecon.org/phillips_misspecified.html) | normalnie | Przekonania optymalnie źle wyspecyfikowane w eksperymencie Bray. |
| 113. [Self-Confirming Equilibria](https://python.quantecon.org/phillips_self_confirming.html) | głębiej | Równowaga samopotwierdzająca (self-confirming equilibrium) i E-stabilność. Pojęcie na resztę działu. |
| 114. [Adaptive Learning and Escape Dynamics](https://python.quantecon.org/phillips_learning.html) | normalnie | Uczenie metodą najmniejszych kwadratów ze stałym wzmocnieniem (constant gain) i ucieczki od równowagi. |

### Listopad 2029

Ucieczki i ocena polityki.

| Temat | Tryb | Na czym się skupić |
|---|---|---|
| 115. [Escaping Nash Inflation](https://python.quantecon.org/phillips_escaping_nash.html) | normalnie | Cho, Williams i Sargent: ucieczka od inflacji Nasha jako problem sterowania. |
| 116. [Priors, Escapes, and Learning Cycles](https://python.quantecon.org/phillips_priors.html) | normalnie | Dryfujące przekonania śledzone filtrem Kalmana i cykle uczenia się. |
| 117. [Econometric Policy Evaluation](https://python.quantecon.org/phillips_policy_evaluation.html) | normalnie | Wiarygodność, dane i rekomendacje: krytyka Lucasa w praktyce. Mankiw, rozdz. 18.1, PDF s. 575. |
| 118. [Drifts and Volatilities](https://python.quantecon.org/phillips_drifts_volatilities.html) | normalnie | VAR ze zmiennymi współczynnikami i stochastyczną zmiennością (stochastic volatility): zła polityka czy pech. |

### Grudzień 2029

Koniec działu o krzywej Phillipsa i model Cassa-Koopmansa.

| Temat | Tryb | Na czym się skupić |
|---|---|---|
| 119. [Drifts and Volatilities after 2000](https://python.quantecon.org/phillips_drifts_volatilities_2.html) | szybko | Model z 118 na danych po 2000 roku; zanotować, co się zmieniło. |
| 120. [The Lost Conquest: Fed Policy in the 2020s](https://python.quantecon.org/phillips_lost_conquest.html) | normalnie | Inflacja z lat 2020. przez pryzmat całego działu. |
| 121. [Cass-Koopmans Model](https://python.quantecon.org/cass_koopmans_1.html) | głębiej | Problem planisty, metoda strzałów (shooting algorithm), własność autostrady (turnpike). Porównać ze złotą regułą Solowa: Mankiw, rozdz. 8.2, PDF s. 262. |
| 122. [Cass-Koopmans Competitive Equilibrium](https://python.quantecon.org/cass_koopmans_2.html) | głębiej | Ta sama alokacja jako równowaga konkurencyjna; ceny Hicksa-Arrowa i krzywa dochodowości (yield curve). Równowaga ogólna z produkcją: Varian, rozdz. 32, PDF s. 635. |

### Styczeń 2030

Podatki we wzroście i model jeziora.

| Temat | Tryb | Na czym się skupić |
|---|---|---|
| 123. [Cass-Koopmans Model with Distorting Taxes](https://python.quantecon.org/cass_fiscal.html) | normalnie | Podatki zniekształcające (distorting taxes) i warunek braku arbitrażu; ścieżki przejścia po zmianie polityki. |
| 124. [Two-Country Model with Distorting Taxes](https://python.quantecon.org/cass_fiscal_2.html) | szybko | Rozszerzenie 123 na dwa kraje. |
| 125. [A Lake Model of Employment and Unemployment](https://python.quantecon.org/lake_model.html) | szybko | Powtórka tematu 49 z kursu 2; nowa jest dynamika pojedynczego pracownika. Mankiw, rozdz. 7.1, PDF s. 223. |
| 126. [Lake Model with an Endogenous Job Finding Rate](https://python.quantecon.org/endogenous_lake.html) | normalnie | Model jeziora połączony z modelem McCalla; wpływ zasiłku na bezrobocie. |
| 127. [Rational Expectations Equilibrium](https://python.quantecon.org/rational_expectations.html) | głębiej | Równowaga z racjonalnymi oczekiwaniami (rational expectations equilibrium) i jej liczenie przez problem planisty. |

### Luty 2030

Inwestycje i szukanie w równowadze.

| Temat | Tryb | Na czym się skupić |
|---|---|---|
| 128. [Investment Under Uncertainty](https://python.quantecon.org/lucas_prescott_investment.html) | normalnie | Model Lucasa-Prescotta: inwestycje gałęzi i rekurencyjna równowaga konkurencyjna. |
| 129. [Equilibrium Search and Unemployment](https://python.quantecon.org/lucas_prescott_search.html) | normalnie | Model wysp Lucasa-Prescotta: szukanie pracy w równowadze całej gospodarki. Bardzo długi, wybrać ćwiczenia. |
| 130. [Optimal Growth Under Uncertainty and Tobin's q](https://python.quantecon.org/optimal_growth_uncertainty.html) | normalnie | Model Brocka-Mirmana i nieodwracalne inwestycje. Mankiw, rozdz. 17.1 (q Tobina), PDF s. 556. |
| 131. [Stability in Linear Rational Expectations Models](https://python.quantecon.org/re_with_feedback.html) | normalnie | Równania różnicowe rozwiązywane w przód i wstecz na modelu Cagana; brak ćwiczeń, więc własny eksperyment. |

### Marzec 2030

Gry dynamiczne i heterogeniczni agenci.

| Temat | Tryb | Na czym się skupić |
|---|---|---|
| 132. [Markov Perfect Equilibrium](https://python.quantecon.org/markov_perf.html) | normalnie | Doskonała równowaga Markowa (Markov perfect equilibrium) w duopolu liniowo-kwadratowym. Oligopol i równowaga Cournota: Varian, rozdz. 27, PDF s. 523, zwłaszcza 27.6-27.8, PDF s. 535-537. |
| 133. [Uncertainty Traps](https://python.quantecon.org/uncertainty_traps.html) | szybko | Pułapki niepewności: pesymizm hamuje inwestycje, a brak inwestycji utrzymuje pesymizm. |
| 134. [The Aiyagari Model](https://python.quantecon.org/aiyagari.html) | głębiej | Model Aiyagariego: problem wahań dochodu z tematów 83-87 w równowadze ogólnej, stopa procentowa z rynku kapitału. |
| 135. [The Aiyagari Model with Endogenous Grid Method](https://python.quantecon.org/aiyagari_egm.html) | normalnie | Temat 134 liczony EGM-em; porównać czasy i rozkład majątku. |
| 136. [Transitions in an Overlapping Generations Model](https://python.quantecon.org/ak2.html) | normalnie | Model OLG Auerbacha-Kotlikoffa i ścieżki przejścia po zmianie polityki fiskalnej. |

### Kwiecień 2030

Pokolenia i ubezpieczenia społeczne.

| Temat | Tryb | Na czym się skupić |
|---|---|---|
| 137. [A Long-Lived, Heterogeneous Agents, Overlapping Generations Model](https://python.quantecon.org/ak_aiyagari.html) | normalnie | Połączenie OLG z modelem Aiyagariego. |
| 138. [Two Computations to Fund Social Security](https://python.quantecon.org/two_computation.html) | normalnie | Dwa sposoby sfinansowania systemu emerytalnego i ich koszty dla pokoleń. Długi, wybrać ćwiczenia. |
| 139. [Social Security Trust Fund Depletion](https://python.quantecon.org/social_security_depletion.html) | normalnie | Wyczerpanie funduszu emerytalnego w USA: co zrobić i kto za to zapłaci. |
| 140. [Linear Quadratic Mean Field Games](https://python.quantecon.org/lq_mean_field_games.html) | normalnie | Gry pola średniego (mean field games) w wersji LQ: wielu małych graczy i równanie Riccatiego równowagi. |

### Maj 2030

Wycena aktywów: podstawy i estymacja.

| Temat | Tryb | Na czym się skupić |
|---|---|---|
| 141. [Linear Quadratic Mean Field Games: Extensions](https://python.quantecon.org/lq_mean_field_games_extensions.html) | szybko | Rozszerzenia 140; zanotować tylko, co nowego. |
| 142. [Asset Pricing: Finite State Models](https://python.quantecon.org/markov_asset.html) | głębiej | Stochastyczny czynnik dyskontowy (stochastic discount factor) i wycena przy łańcuchu Markowa. Podstawa działu. Varian, rozdz. 13 (aktywa ryzykowne), PDF s. 262. |
| 143. [Stochastic Consumption, Risk Aversion, and the Temporal Behavior of Asset Returns](https://python.quantecon.org/hansen_singleton_1983.html) | normalnie | Hansen i Singleton 1983: równanie Eulera przy rozkładzie log-normalnym i estymacja MLE. |
| 144. [Estimating Euler Equations by Generalized Method of Moments](https://python.quantecon.org/hansen_singleton_1982.html) | głębiej | Uogólniona metoda momentów (GMM): warunki momentów, instrumenty, asymptotyka. Rozwija metodę momentów z kursu 2. |

### Czerwiec 2030

Bańki i uczenie się na rynkach.

| Temat | Tryb | Na czym się skupić |
|---|---|---|
| 145. [Competitive Equilibria with Arrow Securities](https://python.quantecon.org/ge_arrow.html) | normalnie | Papiery Arrowa (Arrow securities) i rekurencyjna równowaga konkurencyjna. Konsumpcja warunkowa (contingent consumption): Varian, rozdz. 12.1, PDF s. 243. |
| 146. [Heterogeneous Beliefs and Bubbles](https://python.quantecon.org/harrison_kreps.html) | normalnie | Model Harrisona-Krepsa: bańka z różnicy przekonań i opcji odsprzedaży. Varian, rozdz. 11.6, PDF s. 234. |
| 147. [Speculative Behavior with Bayesian Learning](https://python.quantecon.org/morris_learn.html) | normalnie | Temat 146 z inwestorami, którzy uczą się po bayesowsku (Morris). |
| 148. [Rational Learning and Rational Expectations](https://python.quantecon.org/rational_learning_re.html) | normalnie | Kiedy racjonalne uczenie się prowadzi do racjonalnych oczekiwań. |

### Lipiec 2030

Uczenie się w modelach samoodnoszących się i struktura terminowa.

| Temat | Tryb | Na czym się skupić |
|---|---|---|
| 149. [Least Squares Learning in Self-Referential Models](https://python.quantecon.org/ls_learning.html) | normalnie | Dlaczego granicę uczenia opisuje równanie różniczkowe; pięć przykładów, w tym model pajęczyny z kursu 2. |
| 150. [Internal Rationality and Imperfect Market Knowledge](https://python.quantecon.org/adam_marcet.html) | normalnie | Adam i Marcet: racjonalni inwestorzy, którzy nie znają cen równowagi. |
| 151. [Affine Models of Asset Prices](https://python.quantecon.org/affine_risk_prices.html) | normalnie | Modele afiniczne, struktura terminowa stóp procentowych (term structure), premie za ryzyko i miara neutralna względem ryzyka. |
| 152. [The Recovery Theorem](https://python.quantecon.org/ross_recovery.html) | normalnie | Twierdzenie Rossa: czy z cen opcji da się odzyskać prawdziwe prawdopodobieństwa. |

### Sierpień 2030

Ryzyko długookresowe i dane panelowe.

| Temat | Tryb | Na czym się skupić |
|---|---|---|
| 153. [Long-term Risk: An Operator Approach](https://python.quantecon.org/long_run_risk_operator.html) | normalnie | Funkcjonały multiplikatywne i funkcje własne Perrona-Frobeniusa (temat 47 kursu 2) w wycenie ryzyka długookresowego. |
| 154. [Misspecified Recovery](https://python.quantecon.org/misspecified_recovery.html) | normalnie | Dlaczego twierdzenie z 152 zawodzi: składowa martyngałowa. |
| 155. [Pandas for Panel Data](https://python.quantecon.org/pandas_panel.html) | szybko | Ten sam artykuł co temat 18 kursu 1: uruchomić notatnik, przejrzeć różnice. |
| 156. [Linear Regression in Python](https://python.quantecon.org/ols.html) | szybko | Powtórka tematu 12 z kursu 2; nowa jest endogeniczność i zmienne instrumentalne (instrumental variables) w `linearmodels`. Bingham i Fry, rozdz. 3.1-3.3, PDF s. 75; *The Elements of Statistical Learning*, rozdz. 3.2, PDF s. 63. |
| 157. [Maximum Likelihood Estimation](https://python.quantecon.org/mle.html) | szybko | Powtórka tematu 13 z kursu 2; nowa jest regresja Poissona i `statsmodels`. Regresja Poissona: Bingham i Fry, rozdz. 8.4, PDF s. 205; *The Elements of Statistical Learning*, rozdz. 8.2.2, PDF s. 284. |

### Wrzesień 2030

Empiria bezrobocia i pieniądza, aukcje.

| Temat | Tryb | Na czym się skupić |
|---|---|---|
| 158. [A Linear Model of Unemployment](https://python.quantecon.org/unemployment_linear.html) | normalnie | Stopa naturalna a histereza (hysteresis) na danych z USA. Mankiw, rozdz. 14.2, PDF s. 468. |
| 159. [Unemployment Dynamics with Asymmetric Shocks](https://python.quantecon.org/unemployment_shocks.html) | normalnie | Asymetryczne szoki, estymacja bayesowska i porównanie modeli przez walidację krzyżową (cross-validation). *The Elements of Statistical Learning*, rozdz. 7.10, PDF s. 260. |
| 160. [Two Illustrations of the Quantity Theory of Money](https://python.quantecon.org/sargent_surico.html) | normalnie | Średnie ruchome Lucasa i ich krytyka: kiedy ilościową teorię pieniądza widać w danych. Mankiw, rozdz. 5.1, PDF s. 145. |
| 161. [First-Price and Second-Price Auctions](https://python.quantecon.org/two_auctions.html) | normalnie | Aukcje pierwszej i drugiej ceny, równoważność przychodów (revenue equivalence). Varian, rozdz. 17, PDF s. 341. |
| 162. [Multiple Good Allocation Mechanisms](https://python.quantecon.org/house_auction.html) | normalnie | Aukcja rosnąca dla wielu dóbr a planista; zamknięcie kursu. Projekt aukcji: Varian, rozdz. 17.2, PDF s. 343. |

### Pakiety

Większość pakietów dodamy już w kursach 1 i 2. Nowe dochodzą przy tematach:

| Temat | Pakiety |
|---|---|
| 8 | `prettytable` |
| 14 | `tabulate` |
| 15 | `kaleido` (do `plotly` z kursu 2) |
| 18 | `numpyro`, `arviz` |
| 19 | `pymc` |
| 49 | `pot` (importowany jako `ot`) |
| 53 | `scikit-learn` |
| 73 | `interpolation` |
| 156 | `linearmodels` |

- Wszystkie się instalują i importują na Pythonie 3.14 w Windows (sprawdzone 15 grudnia 2026).
- `pymc` bez kompilatora C++ działa w wolniejszym trybie. Dotyczy tylko tematu 19, a ten sam model liczy tam też NumPyro.
- `arviz` jest już w wersji 1.x, a artykuły mogą używać starszego interfejsu. Jeśli coś nie zadziała, poprawimy to w notatniku.
- Temat 162 przypina `prettytable<3.18`, a my mamy nowszą. Sprawdzimy przy tym temacie, czy to przeszkadza.
- Tematy 57, 108, 117-120, 143-144 i 155-160 pobierają dane z sieci, więc wyniki mogą się różnić od tych w artykule.
- JAX liczy u nas na procesorze, więc tematy z JAX-em (m.in. 65-72, 82-87, 134-138) będą wolniejsze niż w artykułach.

### Gdy zabraknie czasu

- Kurs 3 zaczyna się dopiero po skończeniu kursu 2. Jeśli kurs 2 się przedłuży, przesuwamy cały harmonogram.
- Najpierw skracamy 9, 12, 17, 90, 107, 119, 124, 141 i 155. Tematów 5, 13, 22, 54, 59, 65, 77, 81, 88, 91, 121, 127, 134 i 142 nie skracamy.
- Dział „Information Geometry” (39-48) jest najbardziej specjalistyczny w kursie. Jeśli okaże się za daleki od Twoich celów, to pierwszy kandydat, żeby przejść go w całości szybko.
- Punkty kontrolne: koniec marca 2028 przy temacie 29, koniec września 2028 przy 53, koniec marca 2029 przy 85, koniec września 2029 przy 110, koniec marca 2030 przy 136. Przy wyraźnym opóźnieniu ustalamy wspólnie, co skrócić albo przesunąć.

### Kurs uznajemy za skończony, gdy

- wszystkie 162 tematy mają plik TOPIC ze skrótem dyskusji i notatnik, który wykonuje się od początku do końca,
- potrafisz zapisać prosty problem decyzyjny (np. McCalla albo jedzenia ciastka) jako równanie Bellmana, rozwiązać go iteracją funkcji wartości i wyjaśnić, dlaczego ta iteracja jest zbieżna,
- potrafisz zapisać model w postaci przestrzeni stanów i użyć filtra Kalmana do śledzenia ukrytej zmiennej,
- potrafisz wyjaśnić, jak w modelu Aiyagariego powstaje równowaga i czym różni się od modelu z agentem reprezentatywnym,
- potrafisz wyjaśnić, czym jest proces ilorazu wiarygodności i jak z niego wynika uczenie się po bayesowsku.

## Kurs 4: Advanced Quantitative Economics with Python (październik 2030-sierpień 2032)

79 tematów w 23 miesiące, w kolejności z kursu: po 3 albo 4 tematy w miesiącu, średnio 3,4. Kurs urósł od czasu pierwotnego planu: ma 79 tematów, nie 76. Artykuły są tu dłuższe niż w kursie 3 (często 7-15 tysięcy słów), a wiele z nich to omówienia konkretnych prac naukowych, więc 3 tematy dostają miesiące z najdłuższymi artykułami, a 4 te z krótszymi albo blisko związanymi ze sobą. Wrzesień 2032 zostaje wolny jako zapas. Końcowe strony techniczne (Troubleshooting, References, Execution Statistics) pomijamy. Spis treści sprawdzony 16 grudnia 2026.

Tryby pracy jak w kursie 1. W tym kursie wiele artykułów nie ma ćwiczeń, a w długich ćwiczeń bywa kilkanaście; przy pierwszych robimy własny eksperyment, przy drugich wybieramy kilka. Kurs często wraca do kursu 3; przy takich tematach podaję, z którym tematem kursu 3 porównać. Odnośniki do książek z `sources/` podają rozdział i numer strony w pliku PDF (nie numer wydrukowany na stronie książki); przy tematach bez odnośnika w naszych PDF-ach nie ma pasującego rozdziału.

### Październik 2030

Narzędzia: rzuty, łańcuchy Markowa o ciągłej przestrzeni stanów i MCMC.

| Temat | Tryb | Na czym się skupić |
|---|---|---|
| 1. [Orthogonal Projections and Their Applications](https://python-advanced.quantecon.org/orth_proj.html) | głębiej | Twierdzenie o rzucie ortogonalnym (orthogonal projection theorem), baza ortonormalna, najmniejsze kwadraty jako rzut. Język całego kursu: prognoza to rzut. Bingham i Fry, rozdz. 3.6, PDF s. 99; *The Elements of Statistical Learning*, rozdz. 3.2, PDF s. 63; QR z tematu 3 kursu 3. |
| 2. [Continuous State Markov Chains](https://python-advanced.quantecon.org/stationary_densities.html) | głębiej | Jądro stochastyczne (stochastic kernel), gęstość stacjonarna i estymator „look-ahead”; stabilność. Uogólnia tematy 40-41 kursu 2. Miara i całka, potrzebne w części „Beyond densities”: skrypt AM II, rozdz. 4-5, PDF s. 84-110. |
| 3. [Markov Chain Monte Carlo](https://python-advanced.quantecon.org/mcmc.html) | głębiej | Jądro Metropolisa-Hastingsa, dlaczego jest ergodyczne i jak się zachowuje bez rozkładu sprzężonego. Teoria pod NumPyro z tematu 18 kursu 3. Bishop, *Deep Learning*, rozdz. 14.2, PDF s. 455 (Metropolis-Hastings: PDF s. 460); Bishop, *PRML*, rozdz. 11.2.2, PDF s. 561; Privault, rozdz. 7.3, PDF s. 189. |

### Listopad 2030

Oczekiwania adaptacyjne, programowanie dynamiczne i wygładzanie konsumpcji.

| Temat | Tryb | Na czym się skupić |
|---|---|---|
| 4. [Reverse Engineering a la Muth](https://python-advanced.quantecon.org/muth_kalman.html) | normalnie | Kiedy oczekiwania adaptacyjne są optymalne: filtr Kalmana z tematu 59 kursu 3 daje wzór Friedmana i Mutha. Brak ćwiczeń, więc własny eksperyment. Bishop, *PRML*, rozdz. 13.3.1, PDF s. 658. |
| 5. [Discrete State Dynamic Programming](https://python-advanced.quantecon.org/discrete_dp.html) | głębiej | Klasa `DiscreteDP`: iteracja funkcji wartości, iteracja polityki (policy iteration) i ich porównanie na modelu wzrostu. Podsumowuje metody z kursu 3. Dlaczego iteracja jest zbieżna: skrypt AM II, rozdz. 3.1, PDF s. 62. |
| 6. [Information and Consumption Smoothing](https://python-advanced.quantecon.org/cons_news.html) | normalnie | Szoki zapowiadane (news shocks): dwie reprezentacje tego samego procesu dochodu dają różną konsumpcję; problem odwracalności (invertibility). Mankiw, rozdz. 16.5, PDF s. 536. |
| 7. [Consumption Smoothing with Complete and Incomplete Markets](https://python-advanced.quantecon.org/smoothing.html) | normalnie | Model Barro i Halla w wersji z rynkami zupełnymi i z samym długiem jednookresowym. Porównać z tematem 97 kursu 3. Konsumpcja warunkowa: Varian, rozdz. 12.1, PDF s. 243. |

### Grudzień 2030

Wygładzanie podatków i problemy LQ ze skokami Markowa.

| Temat | Tryb | Na czym się skupić |
|---|---|---|
| 8. [Tax Smoothing with Complete and Incomplete Markets](https://python-advanced.quantecon.org/smoothing_tax.html) | normalnie | Temat 7 od strony rządu: zwroty z długu warunkowego (state-contingent debt) jako ubezpieczenie budżetu. Mankiw, rozdz. 19.5 (wygładzanie podatków), PDF s. 612. |
| 9. [Markov Jump Linear Quadratic Dynamic Programming](https://python-advanced.quantecon.org/markov_jump_lq.html) | głębiej | Problem LQ, w którym parametry zmieniają się według łańcucha Markowa: sprzężone równania Riccatiego. Narzędzie do tematów 10-12. Przypomnieć temat 88 kursu 3. |
| 10. [How to Pay for a War: Part 1](https://python-advanced.quantecon.org/tax_smoothing_1.html) | normalnie | Model Barro jako problem z tematu 9; zmienna stopa procentowa. |

### Styczeń 2031

Finansowanie wojny i optymalne opodatkowanie.

| Temat | Tryb | Na czym się skupić |
|---|---|---|
| 11. [How to Pay for a War: Part 2](https://python-advanced.quantecon.org/tax_smoothing_2.html) | normalnie | Obligacje o różnych terminach zapadalności (maturities) i restrukturyzacja długu. |
| 12. [How to Pay for a War: Part 3](https://python-advanced.quantecon.org/tax_smoothing_3.html) | szybko | Ryzyko rolowania długu (roll-over risk); krótki artykuł. |
| 13. [Optimal Taxation in an LQ Economy](https://python-advanced.quantecon.org/lqramsey.html) | głębiej | Problem Ramseya: rząd wybiera podatki, wiedząc, jak zareagują gospodarstwa domowe. Wstęp do działu „Dynamic Programming Squared”. Mankiw, rozdz. 19.5, PDF s. 612; mnożniki Lagrange'a: skrypt AM II, rozdz. 3.6, PDF s. 77. |

### Luty 2031

Modele z wieloma agentami.

| Temat | Tryb | Na czym się skupić |
|---|---|---|
| 14. [Default Risk and Income Fluctuations](https://python-advanced.quantecon.org/arellano.html) | głębiej | Model Arellano: kiedy kraj ogłasza niewypłacalność (default) i jak to wycenia rynek obligacji. Kryzys zadłużenia w strefie euro: Mankiw, rozdz. 19, PDF s. 640. |
| 15. [Globalization and Cycles](https://python-advanced.quantecon.org/matsuyama.html) | normalnie | Model Matsuyamy, Gardini i Sushko: dlaczego otwarcie handlu synchronizuje cykle innowacji między krajami. |
| 16. [Coase's Theory of the Firm](https://python-advanced.quantecon.org/coase.html) | normalnie | Granice firmy z kosztów transakcyjnych; równowaga jako punkt stały operatora. |

### Marzec 2031

Optymalny transport i początek dynamicznych gospodarek liniowych (DLE).

| Temat | Tryb | Na czym się skupić |
|---|---|---|
| 17. [Composite Sorting](https://python-advanced.quantecon.org/match_transport.html) | normalnie | Dopasowanie pracowników do zawodów jako optymalny transport z kosztem wklęsłym; problem dualny daje płace. Bardzo długi, brak ćwiczeń. Porównać z tematem 49 kursu 3. |
| 18. [Recursive Models of Dynamic Linear Economies](https://python-advanced.quantecon.org/hs_recursive_models.html) | głębiej | Rama Hansena i Sargenta: technologia, preferencje, informacja jako macierze. Sam tekst, bez kodu, ale na nim stoją tematy 19-26. Czytać na raty. |
| 19. [Growth in Dynamic Linear Economies](https://python-advanced.quantecon.org/growth_in_dles.html) | normalnie | Pierwsze użycie klasy `DLE`: problem planisty i kilka gospodarek wzrostu. |

### Kwiecień 2031

Krótkie zastosowania DLE.

| Temat | Tryb | Na czym się skupić |
|---|---|---|
| 20. [Lucas Asset Pricing Using DLE](https://python-advanced.quantecon.org/lucas_asset_pricing_dles.html) | szybko | Wycena aktywów w ramie DLE; krótki. |
| 21. [IRFs in Hall Models](https://python-advanced.quantecon.org/irfs_in_hall_model.html) | szybko | Funkcje reakcji na impuls (impulse response functions) w modelu Halla, także z dobrami trwałymi. Mankiw, rozdz. 16.5, PDF s. 536. |
| 22. [Permanent Income Model using the DLE Class](https://python-advanced.quantecon.org/permanent_income_dles.html) | szybko | Temat 91 kursu 3 w ramie DLE; porównać wyniki. |
| 23. [Gorman Aggregation](https://python-advanced.quantecon.org/gorman_heterogeneous_households.html) | głębiej | Kiedy wielu różnych konsumentów można zastąpić jednym: liniowe krzywe Engla i wagi Pareto. Długi, bez ćwiczeń. Krzywe Engla: Varian, rozdz. 6.2, PDF s. 123; popyt rynkowy jako suma indywidualnych: Varian, rozdz. 15.1, PDF s. 296. |

### Maj 2031

Rynki w DLE i dynamiczna podaż i popyt.

| Temat | Tryb | Na czym się skupić |
|---|---|---|
| 24. [Rosen Schooling Model](https://python-advanced.quantecon.org/rosen_schooling_model.html) | szybko | Podaż inżynierów z opóźnieniem z powodu nauki; ćwiczenia. |
| 25. [Cattle Cycles](https://python-advanced.quantecon.org/cattle_cycles.html) | szybko | Cykle hodowli bydła z opóźnień biologicznych. |
| 26. [Shock Non Invertibility](https://python-advanced.quantecon.org/hs_invertibility_example.html) | normalnie | Kiedy ekonometryk nie odtworzy szoków z danych; wraca problem z tematu 6. Brak ćwiczeń, więc własny eksperyment. |
| 27. [Dynamic Supply and Demand Curves](https://python-advanced.quantecon.org/supply_demand_var.html) | głębiej | Rynek z kosztami dostosowania po obu stronach, rozwiązany trzema sposobami; dlaczego VAR źle go odczytuje. Laboratorium dla tematów 28-31. |

### Czerwiec 2031

Kontrfaktyczne analizy polityki z funkcji reakcji na impuls.

| Temat | Tryb | Na czym się skupić |
|---|---|---|
| 28. [Induced Priors for Impulse Responses](https://python-advanced.quantecon.org/induced_priors.html) | normalnie | Jaki rozkład a priori na funkcje reakcji wynika z rozkładu na parametry modelu; restrykcje znaku (sign restrictions). Monte Carlo: Bishop, *Deep Learning*, rozdz. 14.1, PDF s. 445. |
| 29. [Policy Counterfactuals from Impulse Responses](https://python-advanced.quantecon.org/policy_counterfactuals.html) | głębiej | Wynik McKaya i Wolfa: skutki innej reguły polityki z reakcji na szoki polityki, bez pełnego modelu. Najdłuższy z tej serii, wybrać ćwiczenia. Krytyka Lucasa: Mankiw, rozdz. 18.1, PDF s. 575. |
| 30. [Invertibility and Policy Counterfactuals](https://python-advanced.quantecon.org/policy_invertibility.html) | normalnie | Jak oszacować potrzebne reakcje na impuls, gdy szok nie jest fundamentalny; projekcje lokalne (local projections). |

### Lipiec 2031

Reżimy polityki i niepewność modelu.

| Temat | Tryb | Na czym się skupić |
|---|---|---|
| 31. [Policy Regimes and the Lucas Critique](https://python-advanced.quantecon.org/policy_regimes.html) | normalnie | Dwa poziomy krytyki Lucasa przy przełączaniu reżimów; co z niej zostaje w metodzie z tematu 29. Najdłuższy artykuł kursu i ponad 10 ćwiczeń, więc wybrać 2-3. Mankiw, rozdz. 18.1, PDF s. 575. |
| 32. [Policy Counterfactuals in a New Keynesian Economy](https://python-advanced.quantecon.org/policy_counterfactuals_nk.html) | normalnie | Ta sama metoda w modelu nowokeynesowskim: sztywny kurs stopy, teoria fiskalna, forward guidance. |
| 33. [Risk and Model Uncertainty](https://python-advanced.quantecon.org/five_preferences.html) | głębiej | Pięć specyfikacji preferencji, od oczekiwanej użyteczności po preferencje mnożnikowe (multiplier preferences); awersja do ryzyka a awersja do błędnej specyfikacji. Klucz do działu. Oczekiwana użyteczność: Varian, rozdz. 12.3, PDF s. 249; dywergencja KL: Bishop, *Deep Learning*, rozdz. 2.5.5, PDF s. 71. |

### Sierpień 2031

Odporność.

| Temat | Tryb | Na czym się skupić |
|---|---|---|
| 34. [Etymology of Entropy](https://python-advanced.quantecon.org/entropy.html) | normalnie | Entropia od Shannona przez termodynamikę po wersję w dziedzinie częstotliwości. Sam tekst, bez kodu; porównać z tematem 21 kursu 3. Bishop, *Deep Learning*, rozdz. 2.5, PDF s. 66; Bishop, *PRML*, rozdz. 1.6, PDF s. 68. |
| 35. [Robustness](https://python-advanced.quantecon.org/robustness.html) | głębiej | Odporna polityka jako gra dwuosobowa o sumie zerowej ze „złośliwą naturą”; klasa `RBLQ`. Rozwija tematy 93 i 98 kursu 3. |
| 36. [Survey Data and Subjective Beliefs in Business Cycle Models](https://python-advanced.quantecon.org/subjective_beliefs_business_cycles.html) | normalnie | Kliny przekonań (belief wedges) z ankiet gospodarstw domowych i model pesymizmu. Długi, wybrać ćwiczenia. |
| 37. [Robust Markov Perfect Equilibrium](https://python-advanced.quantecon.org/rob_markov_perf.html) | szybko | Temat 132 kursu 3 z graczami, którzy nie ufają modelowi. Oligopol: Varian, rozdz. 27, PDF s. 523. |

### Wrzesień 2031

Szeregi czasowe w dziedzinie częstotliwości.

| Temat | Tryb | Na czym się skupić |
|---|---|---|
| 38. [Covariance Stationary Processes](https://python-advanced.quantecon.org/arma.html) | głębiej | Procesy ARMA, autokowariancja i gęstość spektralna (spectral density); związek przez transformatę Fouriera. Szeregi Fouriera: skrypt AM I, dodatek A, PDF s. 283. |
| 39. [Estimation of Spectra](https://python-advanced.quantecon.org/estspec.html) | normalnie | Periodogram, dlaczego jest niezgodnym estymatorem i jak go wygładzić. Wygładzanie jądrowe: *The Elements of Statistical Learning*, rozdz. 6.1, PDF s. 211. |
| 40. [Additive and Multiplicative Functionals](https://python-advanced.quantecon.org/additive_functionals.html) | normalnie | Rozkład procesu na trend, martyngał i składnik stacjonarny. Przygotowuje do tematów 153-154 kursu 3. Martyngały: Privault, rozdz. 10.2, PDF s. 275. |

### Październik 2031

Klasyczne sterowanie i filtrowanie oraz informacja w cenach.

| Temat | Tryb | Na czym się skupić |
|---|---|---|
| 41. [Classical Control with Linear Algebra](https://python-advanced.quantecon.org/lu_tricks.html) | normalnie | Problem sterowania rozwiązany przez faktoryzację wielomianów i rozkład LU zamiast równania Riccatiego. |
| 42. [Classical Prediction and Filtering With Linear Algebra](https://python-advanced.quantecon.org/classical_filtering.html) | normalnie | Prognoza Wienera-Kołmogorowa jako rozkład Choleskiego macierzy kowariancji. Porównać z filtrem Kalmana. |
| 43. [Knowing the Forecasts of Others](https://python-advanced.quantecon.org/knowing_forecasts_of_others.html) | normalnie | Model Townsenda: firmy prognozują ukryty szok z cen innej branży; jak ograniczyć „nieskończony regres” prognoz. Bez ćwiczeń. Filtr Kalmana: Bishop, *PRML*, rozdz. 13.3.1, PDF s. 658. |

### Listopad 2031

Rynki efektywne informacyjnie.

| Temat | Tryb | Na czym się skupić |
|---|---|---|
| 44. [Costly Information and Informationally Efficient Markets](https://python-advanced.quantecon.org/grossman_stiglitz.html) | głębiej | Paradoks Grossmana-Stiglitza: jeśli ceny ujawniają wszystko, nikt nie zapłaci za informację. Asymetria informacji: Varian, rozdz. 37, PDF s. 745. |
| 45. [Noisy Rational Expectations with Many Assets](https://python-advanced.quantecon.org/noisy_rational_expectations.html) | normalnie | Model Grossmana z zaszumioną podażą: cena jako niepełna statystyka dostateczna. Twierdzenie Bayesa dla rozkładu normalnego: Bishop, *PRML*, rozdz. 2.3.3, PDF s. 110. |
| 46. [A Single-Judge Solution to Beauty Contests](https://python-advanced.quantecon.org/single_judge.html) | normalnie | Konkurs piękności Keynesa: równowaga z wieloma graczami jako problem jednego „sędziego”. Równowaga Nasha: Varian, rozdz. 28.2, PDF s. 550. |

### Grudzień 2031

Informacja endogeniczna, Cagan i model Lucasa.

| Temat | Tryb | Na czym się skupić |
|---|---|---|
| 47. [Algebraic Equilibria with Endogenous Information](https://python-advanced.quantecon.org/algebraic_equilibria.html) | normalnie | Funkcje przenoszenia (transfer functions) wymierne i algebraiczne; dlaczego stan równowagi może nie być skończony. Bardzo długi, wybrać ćwiczenia. Pakiet `mpmath`. |
| 48. [Demand for Money during Hyperinflations under Rational Expectations](https://python-advanced.quantecon.org/cagan_rational_expectations.html) | normalnie | Sargent 1977: dlaczego estymator Cagana jest obciążony i jak go poprawić zmiennymi instrumentalnymi. Model Cagana z tematu 32 kursu 2; Mankiw, rozdz. 5.4, PDF s. 157. |
| 49. [Asset Pricing II: The Lucas Asset Pricing Model](https://python-advanced.quantecon.org/lucas_model.html) | głębiej | Model drzewa Lucasa: cena jako punkt stały operatora wyceny. Podstawa działu o wycenie aktywów. Porównać z tematem 142 kursu 3. |

### Styczeń 2032

Czynnik dyskontowy i granice wyceny.

| Temat | Tryb | Na czym się skupić |
|---|---|---|
| 50. [Elementary Asset Pricing Theory](https://python-advanced.quantecon.org/asset_pricing_lph.html) | głębiej | Równanie E m R = 1, reprezentacja beta, granica efektywna (mean-variance frontier) i wskaźnik Sharpe'a. Varian, rozdz. 13.1 i 13.4 (CAPM), PDF s. 262 i 269. |
| 51. [The Role of Conditioning Information in Asset Pricing](https://python-advanced.quantecon.org/hansen_richard_1987.html) | normalnie | Hansen i Richard: czynnik dyskontowy z twierdzenia Riesza w przestrzeni Hilberta; co traci ekonometryk bez informacji warunkowej. Rzut ortogonalny z tematu 1. |
| 52. [The Hansen-Jagannathan Bound](https://python-advanced.quantecon.org/hansen_jagannathan_1991.html) | głębiej | Dolna granica zmienności czynnika dyskontowego i zagadka premii za ryzyko (equity premium puzzle). |
| 53. [Two Modifications of Mean-Variance Portfolio Theory](https://python-advanced.quantecon.org/black_litterman.html) | normalnie | Model Blacka-Littermana jako aktualizacja bayesowska i jako regularyzacja; odporny wybór portfela. Varian, rozdz. 13.1, PDF s. 262; Bishop, *PRML*, rozdz. 2.3.3, PDF s. 110; regresja grzbietowa (ridge): *The Elements of Statistical Learning*, rozdz. 3.4.1, PDF s. 80. |

### Luty 2032

Ryzyko czy błędne przekonania i struktura kapitału.

| Temat | Tryb | Na czym się skupić |
|---|---|---|
| 54. [Doubts or Variability?](https://python-advanced.quantecon.org/doubts_or_variability.html) | normalnie | Premie za ryzyko jako cena niepewności modelu; prawdopodobieństwo błędu wykrycia (detection-error probability). Ponad 20 ćwiczeń, wybrać kilka. |
| 55. [Risk Aversion or Mistaken Beliefs?](https://python-advanced.quantecon.org/risk_aversion_or_mistaken_beliefs.html) | normalnie | Dlaczego dane o cenach nie odróżnią awersji do ryzyka od błędnych przekonań; prognozy ekspertów jako dodatkowa informacja. Iloraz wiarygodności z tematu 22 kursu 3. |
| 56. [Irrelevance of Capital Structures with Complete Markets](https://python-advanced.quantecon.org/BCG_complete_mkts.html) | normalnie | Twierdzenie Modiglianiego-Millera w modelu z papierami Arrowa: struktura finansowania firmy nie ma znaczenia. |

### Marzec 2032

Rynek akcji i finanse przedsiębiorstw.

| Temat | Tryb | Na czym się skupić |
|---|---|---|
| 57. [Equilibrium Capital Structures with Incomplete Markets](https://python-advanced.quantecon.org/BCG_incomplete_mkts.html) | normalnie | Model Bisina, Clementiego i Gottardiego: przy rynkach niezupełnych struktura kapitału już ma znaczenie. Długi, wybrać ćwiczenia. |
| 58. [A Competitive Entrepreneurial Model of a Stock Market](https://python-advanced.quantecon.org/entrepreneurial_stock_market.html) | normalnie | Czy rynek akcji prowadzi do efektywnego podziału ryzyka i kiedy jest w ogóle potrzebny. Mankiw, rozdz. 20.1, PDF s. 621. |
| 59. [Corporate Financial Structure and Managerial Incentives](https://python-advanced.quantecon.org/financial_structure_incentives.html) | normalnie | Gdy plan produkcji zależy od struktury finansowania, Modigliani-Miller przestaje działać; dług jako bodziec dla menedżera. Bodźce: Varian, rozdz. 37.7, PDF s. 756. |

### Kwiecień 2032

Programowanie dynamiczne do kwadratu (dynamic programming squared) i plany Ramseya.

| Temat | Tryb | Na czym się skupić |
|---|---|---|
| 60. [Optimal Unemployment Insurance](https://python-advanced.quantecon.org/un_insure.html) | normalnie | Model Shavella i Weissa i wersja Hopenhayna-Nicoliniego: obiecana wartość jako zmienna stanu. Mankiw, rozdz. 7.2, PDF s. 226; pokusa nadużycia (moral hazard): Varian, rozdz. 37.4, PDF s. 750. |
| 61. [Stackelberg Plans](https://python-advanced.quantecon.org/dyn_stack.html) | głębiej | Lider i naśladowca w dynamicznym duopolu: dwa równania Bellmana i niespójność czasowa planu lidera. Klucz do działu. Przywództwo ilościowe: Varian, rozdz. 27.2, PDF s. 525. |
| 62. [Machine Learning a Ramsey Plan](https://python-advanced.quantecon.org/calvo_machine_learn.html) | normalnie | Plan Ramseya w modelu Calvo liczony spadkiem gradientowym w JAX-ie, a potem interpretowany regresją. Spadek gradientowy: Bishop, *Deep Learning*, rozdz. 7.2, PDF s. 230. |
| 63. [Time Inconsistency of Ramsey Plans](https://python-advanced.quantecon.org/calvo.html) | głębiej | Ten sam model analitycznie: trzy protokoły czasowe, plan Ramseya a rząd Markowa. Mankiw, rozdz. 18.2, PDF s. 580. |

### Maj 2032

Wiarygodne plany i optymalne opodatkowanie z długiem.

| Temat | Tryb | Na czym się skupić |
|---|---|---|
| 64. [Sustainable Plans for a Calvo Model](https://python-advanced.quantecon.org/calvo_abreu.html) | szybko | Plany wiarygodne (sustainable plans) przez metodę Abreu; porównać z tematem 110 kursu 3. Gry powtarzane: Varian, rozdz. 28.5, PDF s. 555. |
| 65. [Optimal Taxation with State-Contingent Debt](https://python-advanced.quantecon.org/opt_tax_recur.html) | głębiej | Model Lucasa-Stokeya: rekurencyjny problem Ramseya z długiem warunkowym. Podstawa tematów 66-68. Mankiw, rozdz. 19.5, PDF s. 612. |
| 66. [Optimal Taxation without State-Contingent Debt](https://python-advanced.quantecon.org/amss.html) | normalnie | Model AMSS: tylko dług bezwarunkowy, więc rząd nie może się w pełni ubezpieczyć. |
| 67. [Fluctuating Interest Rates Deliver Fiscal Insurance](https://python-advanced.quantecon.org/amss2.html) | normalnie | Jak zmiany stóp procentowych zastępują brakujący dług warunkowy; przybliżenia BEGS. |

### Czerwiec 2032

Ryzyko fiskalne, model Changa i pokusa nadużycia.

| Temat | Tryb | Na czym się skupić |
|---|---|---|
| 68. [Fiscal Risk and Government Debt](https://python-advanced.quantecon.org/amss3.html) | szybko | Długookresowy poziom długu i tempo zbieżności; uzupełnienie 67. |
| 69. [Competitive Equilibria of a Model of Chang](https://python-advanced.quantecon.org/chang_ramsey.html) | normalnie | Zbiór par (obietnica, wartość) w równowadze konkurencyjnej liczony przez wielokąty; pakiety `polytope` i `cvxopt`. |
| 70. [Credible Government Policies in a Model of Chang](https://python-advanced.quantecon.org/chang_credible.html) | normalnie | Zbiór wiarygodnych par z tematu 69. Brak ćwiczeń, więc własny eksperyment. |
| 71. [Repeated Moral Hazard](https://python-advanced.quantecon.org/repeat_mh.html) | normalnie | Phelan i Townsend: optymalny kontrakt przy nieobserwowalnym wysiłku jako program liniowy na loteriach; `cvxpy`. Varian, rozdz. 37.4, PDF s. 750. |

### Lipiec 2032

Kontrakty międzynarodowe i polityka bez zobowiązań.

| Temat | Tryb | Na czym się skupić |
|---|---|---|
| 72. [International Lending with Moral Hazard and Risk of Repudiation](https://python-advanced.quantecon.org/atkeson_1991.html) | normalnie | Atkeson 1991: przepływy kapitału do kraju, który może zjeść pożyczkę albo odrzucić dług. Porównać z tematem 14. |
| 73. [Capital Flows Under Moral Hazard](https://python-advanced.quantecon.org/tsyrennikov_2013.html) | normalnie | Podejście przez warunki pierwszego rzędu (first-order approach) i stopa procentowa z równania Eulera. |
| 74. [Accounting for Monetary and Fiscal Policy](https://python-advanced.quantecon.org/dovis_accounting_mf.html) | normalnie | Dominacja fiskalna a monetarna przy częściowym zobowiązaniu do celu inflacyjnego; filtr cząsteczkowy (particle filter). Bishop, *PRML*, rozdz. 13.3.4, PDF s. 665; Mankiw, rozdz. 18.2, PDF s. 580. |
| 75. [Gradualism in Self-Enforcing Trade Agreements](https://python-advanced.quantecon.org/gradual_trade_agreements.html) | normalnie | Dlaczego umowy handlowe obniżają cła stopniowo, gdy nikt nie może się zobowiązać. |

### Sierpień 2032

Stopniowe reformy, pokusa i zobowiązanie.

| Temat | Tryb | Na czym się skupić |
|---|---|---|
| 76. [Institution Building Without Commitment](https://python-advanced.quantecon.org/organizational_equilibrium.html) | normalnie | Równowaga organizacyjna (organizational equilibrium): stopniowe reformy jako rozwiązanie problemu niespójności czasowej. Obciążenie teraźniejszością (present bias): Varian, rozdz. 30.3, PDF s. 600. |
| 77. [Gradual Liberalization in a Global Production Network](https://python-advanced.quantecon.org/gradual_liberalization_network.html) | normalnie | Temat 76 w modelu G7 z 30 sektorami i dobrami pośrednimi; bloki handlowe. |
| 78. [Temptation, Self-Control, and Consumption](https://python-advanced.quantecon.org/temptation_self_control.html) | normalnie | Preferencje Gula-Pesendorfera nad zbiorami opcji: pokusa i koszt samokontroli. Mankiw, rozdz. 16.6 (Laibson), PDF s. 539; Varian, rozdz. 30.3, PDF s. 600. |
| 79. [Commitment and Flexibility in Policy](https://python-advanced.quantecon.org/commitment_flexibility.html) | głębiej | Elastyczność a zobowiązanie: delegowanie decyzji, polityka pieniężna i mandaty agencji. Zamknięcie kursu i całego programu. Mankiw, rozdz. 18.2, PDF s. 580. |

### Pakiety

Większość pakietów dodamy już w kursach 1-3 (`quantecon`, `numba`, `jax`, `pandas`, `statsmodels`, `plotly`, `kaleido`). Nowe dochodzą przy tematach:

| Temat | Pakiety |
|---|---|
| 15 | `ipywidgets` |
| 47 | `mpmath` (przychodzi już z `sympy`, dodać jawnie) |
| 62 | `optax` |
| 69 | `polytope`, `cvxopt` |
| 71 | `cvxpy`, `highspy` |

- Wszystkie się instalują i importują na Pythonie 3.14 w Windows (sprawdzone 16 grudnia 2026).
- Tematy 18 i 34 nie mają kodu. Notatnik zrobimy z własnych eksperymentów, np. do tematu 34 policzymy entropię kilku rozkładów.
- Tematy 17, 33, 36 i 52 wczytują stałe pliki z repozytorium danych QuantEcon, a temat 54 pobiera bieżące dane z FRED, więc tam wyniki mogą się różnić od tych w artykule.
- JAX liczy u nas na procesorze, więc tematy 3, 62 i 72-74 będą wolniejsze niż w artykułach.

### Gdy zabraknie czasu

- Kurs 4 zaczyna się dopiero po skończeniu kursu 3. Jeśli kurs 3 się przedłuży, przesuwamy cały harmonogram.
- Wrzesień 2032 jest wolny i służy jako pierwszy zapas.
- Najpierw skracamy 12, 20-22, 24, 25, 37, 64 i 68. Tematów 1, 3, 5, 9, 13, 33, 35, 38, 49, 50, 61, 63 i 65 nie skracamy.
- Serie o kontrfaktycznych analizach polityki (28-32) i o informacji w cenach (44-47) to nowe i bardzo długie artykuły. Jeśli okażą się za dalekie od Twoich celów, to pierwsi kandydaci, żeby przejść je szybko.
- Punkty kontrolne: koniec marca 2031 przy temacie 19, koniec września 2031 przy 40, koniec marca 2032 przy 59. Przy wyraźnym opóźnieniu ustalamy wspólnie, co skrócić albo przesunąć.

### Kurs uznajemy za skończony, gdy

- każdy z 79 tematów ma plik TOPIC ze skrótem dyskusji i notatnik, który wykonuje się od początku do końca,
- potrafisz rozwiązać dyskretny problem decyzyjny iteracją funkcji wartości i iteracją polityki i powiedzieć, kiedy która metoda jest szybsza,
- potrafisz wyjaśnić, czym preferencje odporne różnią się od zwykłej awersji do ryzyka i jaką rolę gra w nich entropia,
- potrafisz wyprowadzić z równania E m R = 1 granicę Hansena-Jagannathana i wyjaśnić, co mówi o zagadce premii za ryzyko,
- potrafisz wyjaśnić, dlaczego plan Ramseya bywa niespójny czasowo i jak obiecane wartości (promised values) zamieniają go w problem rekurencyjny.
