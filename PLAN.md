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
2. ...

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
| 12. [SciPy](https://python-programming.quantecon.org/scipy.html) | normalnie | Rozkłady, miejsca zerowe i punkty stałe (fixed points), optymalizacja, całkowanie. Przypomnieć matematykę stojącą za metodami. |
| 13. [Numba](https://python-programming.quantecon.org/numba.html) | głębiej | Kompilacja JIT, typowe pułapki, pętle równoległe. Wybrane z 6 ćwiczeń. |
| 14. [JAX](https://python-programming.quantecon.org/jax_intro.html) | głębiej | Programowanie funkcyjne, jawne klucze losowe, `jit`, `vmap`. Najbardziej nowy sposób myślenia w kursie. |
| 15. [NumPy vs Numba vs JAX](https://python-programming.quantecon.org/numpy_vs_numba_vs_jax.html) | normalnie | Kiedy które narzędzie: własna tabela wniosków z pomiarów na Twoim komputerze. |
| 16. [Adventures with Autodiff](https://python-programming.quantecon.org/autodiff.html) | głębiej | Różniczkowanie automatyczne a numeryczne i symboliczne; spadek gradientowy (gradient descent). Przypomnieć regułę łańcuchową. Doczytanie: *The Elements of Statistical Learning*, rozdz. 11.4, s. 395-397. |
| 17. [Pandas](https://python-programming.quantecon.org/pandas.html) | normalnie | Najdłuższy artykuł kursu. Wybieranie danych, `apply`, pobieranie danych z sieci; oba ćwiczenia. |
| 18. [Pandas for Panel Data](https://python-programming.quantecon.org/pandas_panel.html) | normalnie | MultiIndex, zmiana kształtu, łączenie, `groupby`; oba ćwiczenia. |
| 19. [Polars](https://python-programming.quantecon.org/polars.html) | szybko | Czytać jako porównanie z pandas; nowe jest wykonanie leniwe (lazy evaluation). |
| 20. [Writing Good Code](https://python-programming.quantecon.org/writing_good_code.html) | szybko | Refaktoryzacja złego kodu; ćwiczenie. |
| 21. [Writing Longer Programs](https://python-programming.quantecon.org/workspace.html) | szybko | Przejrzeć: edytory, JupyterLab, git. |
| 22. [More Language Features](https://python-programming.quantecon.org/python_advanced_features.html) | normalnie | Iteratory, generatory, dekoratory, adnotacje typów. |
| 23. [Debugging and Handling Errors](https://python-programming.quantecon.org/debugging.html) | szybko | Debugger w notatniku, obsługa wyjątków. |
| 24. [SymPy](https://python-programming.quantecon.org/sympy.html) | normalnie | Algebra i pochodne symboliczne; na koniec gospodarka wymiany z dwiema osobami (exchange economy), czyli pomost do kursu 2. |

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
