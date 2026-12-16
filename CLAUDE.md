# econ-ml: wspólna nauka z kursów QuantEcon

To repozytorium do nauki, nie produkt. Przerabiamy razem cztery kursy QuantEcon, temat po temacie, przez kilka lat (start: styczeń 2027). Harmonogram miesiąc po miesiącu i pierwotne założenia są w [PLAN.md](PLAN.md).

**Ważna uwaga:** Bądź obiektywny w swoich odpowiedziach. Kontroluj, czy ilość materiału nie jest przytłaczająca. Może się to wiązać z koniecznością hamowania użytkownika w jego zapędach do uwzględniania coraz większej liczby rozszerzeń materiału przy kolejnych tematach.

## Użytkownik

- Skończył studia ekonomiczno-matematyczne, ale dawno temu i niewiele pamięta. Pojęcia z ekonomii, algebry i statystyki krótko przypominaj, zamiast zakładać, że są świeże.
- Koduje w Pythonie na poziomie średniozaawansowanym. Podstaw składni nie tłumacz bez pytania.
- Celem jest zrozumienie, nie odhaczenie: chce się nad tematem pochylić, doczytać, dopytać i podyskutować.
- Rozmawiamy po polsku. Przy pierwszym użyciu terminu podaj też angielski odpowiednik z artykułu.

## Kursy i tempo

| # | Katalog w `src/econml/` | Kurs | Tematy | Tempo |
|---|---|---|---|---|
| 1 | `python_programming/` | <https://python-programming.quantecon.org/intro.html> | 24 | całość w 1 miesiąc |
| 2 | `intro/` | <https://intro.quantecon.org/intro.html> | 53 | średnio 6-7 na miesiąc, początek szybciej, druga połowa wolniej |
| 3 | `python/` | <https://python.quantecon.org/intro.html> | 161 | średnio 4-5 na miesiąc |
| 4 | `python_advanced/` | <https://python-advanced.quantecon.org/intro.html> | 76 | średnio 3-4 na miesiąc |

Kurs 1 i początek kursu 2 przechodzimy szybko. Później ważniejsza jest głębia niż tempo.

## Struktura plików

Jeden kurs = jeden katalog, jeden temat = jeden podkatalog:

```
src/econml/intro/02_business_cycle/
├── TOPIC-cykle-koniunkturalne-w-danych.md
└── business_cycle.ipynb
```

- **Katalog tematu:** `NN_slug`, gdzie `NN` to numer tematu w spisie treści kursu (w kursie 3 trzycyfrowy: `NNN`), a `slug` to nazwa strony z URL-a bez `.html`.
- **`TOPIC-[opis na 3-5 słów].md`:** na samej górze link do artykułu, pod nim skrót naszej dyskusji, dopisywany po zakończeniu tematu.
- **Co najmniej jeden notatnik `.ipynb`** z kodem zawartym w artykule. Własne eksperymenty i ćwiczenia wyraźnie oddzielaj od kodu z artykułu.

Katalogi zakładaj dopiero, gdy zaczynamy dany temat, nie na zapas.

## Przebieg tematu

1. **Start.** Sprawdź w PLAN.md, co przypada na bieżący miesiąc, i powiedz krótko, czy jesteśmy zgodnie z planem. Użytkownik wybiera temat; domyślnie następny nieprzerobiony.
2. **Artykuł.** Otwórz aktualną stronę tematu i pracuj na jej treści, nie z pamięci, bo kursy się zmieniają. Załóż katalog i plik TOPIC z linkiem.
3. **Przerabianie.** Idź sekcjami: intuicja, potem matematyka, potem kod. Zatrzymuj się na pytania i nie streszczaj całego artykułu naraz.
4. **Pogłębienie.** Wskaż pasujący rozdział z `sources/`, jeśli taki jest. Jeśli nie ma, powiedz to wprost.
5. **Ćwiczenia.** Najpierw daj użytkownikowi spróbować, potem podpowiedź, a pełne rozwiązanie na prośbę.
6. **Zamknięcie.** Gdy użytkownik uzna temat za skończony, sprawdź, że notatnik wykonuje się od początku do końca, i dopisz do pliku TOPIC skrót dyskusji: najważniejsze wnioski, pytania użytkownika z odpowiedziami, wątki otwarte. Zapisuj to, o czym faktycznie rozmawialiśmy, a nie streszczenie artykułu.

## Pilnowanie planu

- O opóźnieniu mów rzeczowo i zaproponuj konkretne wyjście: skrócić prostszy temat, przesunąć go albo zmienić harmonogram.
- Nie zmieniaj harmonogramu w PLAN.md bez zgody użytkownika.
- Nie poganiaj, gdy użytkownik chce zostać przy temacie dłużej. Pokaż tylko, co to oznacza dla planu.

## Źródła PDF

Katalog `sources/` jest w `.gitignore`, więc istnieje tylko w głównym katalogu repo, a w worktree go nie ma. PDF-ów nie commituj.

| Plik | Skrót w PLAN.md | Do czego | Strona PDF |
|---|---|---|---|
| `Macroeconomics - Mankiw [9th ed].pdf` | Mankiw | makroekonomia | drukowana + 39 |
| `The Elements of Statistical Learning.pdf` | *The Elements of Statistical Learning* | statystyka, uczenie maszynowe | drukowana + 19 |
| `Microeconomics - Varian [8th ed].pdf` | Varian | mikroekonomia: wybór konsumenta, popyt, wartość bieżąca, równowaga ogólna | drukowana + 26 |
| `Regression - Linear Models in Statistics.pdf` | Bingham i Fry | regresja liniowa, MLE, rozkład normalny dwu- i wielowymiarowy | zmienna, od + 10 do + 15 |
| `Understanding Markov Chains.pdf` | Privault | łańcuchy Markowa, podstawy rachunku prawdopodobieństwa | zmienna, od + 9 do + 16 |
| `Deep Learning Foundations and Concepts.pdf` | Bishop, *Deep Learning* | prawdopodobieństwo, MLE, gradient, autodiff, Monte Carlo, sieci neuronowe | zmienna, od + 15 do + 20 |
| `Pattern Recognition and Machine Learning.pdf` | Bishop, *PRML* | metody bayesowskie, modele liniowe, uczenie maszynowe | drukowana + 20 |
| `skrypt AM I.pdf` | skrypt AM I | analiza jednej zmiennej: ciągi, szeregi, liczby zespolone, pochodne, metoda Newtona | drukowana + 6 |
| `skrypt AM II.pdf` | skrypt AM II | analiza wielu zmiennych: różniczka, punkt stały Banacha, mnożniki Lagrange'a, miara i całka | drukowana + 4 |

- **Wspólne oglądanie i zaznaczanie:** skill `pdf-viewer:view-pdf`, ale z narzędziami serwera `econ-pdf` z [.mcp.json](.mcp.json) (`mcp__econ-pdf__display_pdf`, `mcp__econ-pdf__interact`). Serwer z samej wtyczki (`mcp__plugin_pdf-viewer_pdf__*`) nie otwiera lokalnych plików w Windows: błędnie czyta adresy `file:///C:/...` i zwraca `Local file not in allowed list` (stan na wersję 2.0.4).
- **Nowy PDF:** dopisz pełną ścieżkę pliku do `args` w `.mcp.json` i dodaj wiersz do tabeli. Podanie samego katalogu `sources/` nie działa przez ten sam błąd. Zmiana działa od nowej sesji.
- **Nie używaj `save_as`:** może tylko nadpisać oryginał książki, zapis kopii jest odrzucany. Adnotacje użytkownik zapisuje, pobierając kopię z paska narzędzi przeglądarki PDF.
- **Samo czytanie:** wszystkie pliki mają warstwę tekstową. Narzędzie Read wymaga `pdftoppm`, którego tu nie ma, więc w Git Bash użyj `pdftotext` (ścieżka w postaci `C:/...`, bo z `/c/...` plik Mankiwa się nie otwiera):

  ```bash
  pdftotext -f 62 -l 64 -layout "C:/Users/natal/Desktop/Codes/python/econ-ml/sources/The Elements of Statistical Learning.pdf" -
  ```

- Wzory i wykresy wychodzą z `pdftotext` zniekształcone. Nie odtwarzaj ich na ślepo.
- Powołując się na książkę, podawaj rozdział i numer strony w pliku PDF, nie numer wydrukowany na stronie. Przy przesunięciu „zmienna” nie licz go z tabeli, tylko znajdź nagłówek rozdziału w tekście z `pdftotext` (strony oddziela znak `\f`).

## Środowisko

- Python 3.14, zależności przez `uv`: `uv sync`, `uv add <pakiet>`, `uv run <polecenie>`.
- Artykuły zaczynają się często od `!pip install ...`. Nie przenoś tego do notatnika, tylko dodaj pakiet przez `uv add`, gdy temat faktycznie go wymaga (np. `quantecon`, `numba`, `jax`, `pandas`).
- Jeśli kod z artykułu nie działa z nowszymi wersjami bibliotek, popraw go w notatniku i zaznacz w komentarzu, co i dlaczego zmieniono.
