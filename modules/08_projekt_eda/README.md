# Projekt zaliczeniowy: Mini-audytor jakości danych (*Data Quality Checker*) + raport przed i po czyszczeniu

**Przedmiot:** Wprowadzenie do data science  
**Forma realizacji:** praca własna poza godzinami zajęć (szacowany czas: 4–8 godzin)  
**Środowisko:** Python 3.14, Jupyter Notebook, `NumPy`, `pandas >= 3.0`, `matplotlib`, Git

---

## 1. Cel projektu

Celem mini-projektu jest połączenie w jednym, spójnym zadaniu praktycznych umiejętności ze wszystkich modułów kursu (Moduły 0–7):
- organizacji projektu w **Git** i dokumentacji w **Markdown** (Moduły 0–1),
- pisania czytelnego, modularnego kodu w Pythonie — **kolekcje**, ***comprehensions***, **funkcje** z krótkimi docstringami i *type hintami*, obsługa **wyjątków** oraz praca z **plikami** (Moduły 2–5),
- obliczeń statystycznych w **`NumPy`** (Moduł 6),
- czyszczenia, przekształcania i agregacji danych w **`pandas 3.x`** oraz wizualizacji w **`pandas` i czystym `matplotlib`** (Moduł 7).

Zbudujesz zestaw reużywalnych funkcji tworzących **mini-audytor jakości danych (*Data Quality Checker*)**, przetestujesz go na dedykowanym zbiorze `../../data/transakcje_audyt.csv`, zapiszesz wygenerowany raport do pliku oraz zaprezentujesz **porównanie danych przed i po czyszczeniu** na wykresach i krótkim raporcie analitycznym.

> **Wariant rozszerzony (opcjonalny):** po uruchomieniu audytora na domyślnym `data/transakcje_audyt.csv` możesz dodatkowo przetestować swoje funkcje na dowolnym drugim pliku CSV (np. `data/zamowienia_sklep.csv` lub własnym zbiorze z [dane.gov.pl](https://dane.gov.pl/) / Kaggle), aby pokazać ich uniwersalność.

---

## 2. Opis zbioru danych (`data/transakcje_audyt.csv`)

Plik `data/transakcje_audyt.csv` zawiera **250 wierszy i 9 kolumn** opisujących transakcje sklepu internetowego z I półrocza 2025 r.:

| Kolumna | Opis |
| :--- | :--- |
| `id_transakcji` | Identyfikator transakcji (`TRX-2001`, …) |
| `data_transakcji` | Data transakcji (`RRRR-MM-DD`) |
| `miasto` | Miasto dostawy |
| `kategoria` | Kategoria produktowa (`Elektronika`, `Dom`, `Sport`, `Książki`) |
| `kanal_sprzedazy` | Kanał sprzedaży (`Sklep WWW`, `Aplikacja`, `Marketplace`) |
| `kwota_pln` | Wartość brutto transakcji przed rabatem [PLN] |
| `rabat_proc` | Udzielony rabat procentowy |
| `czas_dostawy_dni` | Czas realizacji dostawy w dniach |
| `ocena_klienta` | Ocena wystawiona przez klienta (skala 1–5) |

Zbiór zawiera celowo wprowadzone, realistyczne problemy jakościowe (duplikaty, braki `NaN`, niespójną wielkość liter i białe znaki, wartości ujemne oraz wyraźne obserwacje odstające), które Twoje narzędzie powinno **automatycznie wykryć i zaraportować**.

---

## 3. Wymagania funkcjonalne (co musi zawierać projekt)

### Część A — Funkcje mini-audytora jakości danych (Python + `NumPy` + `pandas`)
Przygotuj w notatniku `szablon_projektu.ipynb` (możesz też opcjonalnie wydzielić je do pliku `.py`) co najmniej **4 własne, udokumentowane funkcje** (z krótkim docstringiem i adnotacjami typów *type hints*):

1. **`wczytaj_csv_bezpiecznie(sciezka: Path) -> pd.DataFrame`**
   - Wczytuje plik CSV z użyciem `pathlib.Path`.
   - Obsługuje `FileNotFoundError` (czytelny komunikat / ponowne zgłoszenie lub obsługa) oraz weryfikuje, czy wczytana ramka nie jest pusta (w przeciwnym razie zgłasza `ValueError`).
2. **`wykryj_odstajace_iqr(wartosci: np.ndarray, mnoznik: float = 1.5) -> dict`**
   - Wykorzystuje **`NumPy`** (`np.percentile(..., [25, 75])`) na niepustych wartościach numerycznych do obliczenia $Q_1$, $Q_3$, rozstępu ćwiartkowego $\text{IQR} = Q_3 - Q_1$ oraz granic $[Q_1 - 1.5 \cdot \text{IQR},\; Q_3 + 1.5 \cdot \text{IQR}]$.
   - Zwraca słownik zawierający granice, liczbę wykrytych wartości odstających oraz ich udział procentowy.
3. **`audytuj_jakosc_danych(df: pd.DataFrame) -> dict`**
   - Generuje słownikowy raport jakości dla dowolnej ramki `DataFrame`:
     - liczba wierszy, kolumn oraz dokładnych duplikatów,
     - słownik procentowego udziału braków (`NaN`) per kolumna (wykorzystaj ***dict comprehension***!),
     - wykrycie kolumn tekstowych zawierających niespójne spacje lub zróżnicowaną wielkość liter (np. porównanie liczby unikalnych wartości przed i po `.str.strip().str.title()`),
     - wyniki audytu wartości odstających (wywołanie `wykryj_odstajace_iqr` dla kolumn numerycznych).
4. **`zapisz_raport_audytu(raport: dict, sciezka_json: Path, sciezka_md: Path) -> None`**
   - Zapisuje wynik audytu do pliku **JSON** (`json.dump(..., ensure_ascii=False, indent=2)`) oraz zwięzłego raportu tekstowego / **Markdown** (`with open(..., mode="w", encoding="utf-8")`) w katalogu `../../data/output/`.

### Część B — Czyszczenie danych i porównanie *przed vs po* (`pandas 3.x`)
- Napisz funkcję `wyczysc_transakcje(df: pd.DataFrame) -> pd.DataFrame`, która (z poszanowaniem *Copy-on-Write* w `pandas 3.x`):
  - usuwa dokładne duplikaty,
  - normalizuje zapis napisów w kolumnach `miasto` i `kategoria`,
  - świadomie obsługuje braki danych (np. `rabat_proc` → `0.0`, `miasto` → `"Nieznane"` lub usunięcie, `ocena_klienta` → pozostawiona jako `NaN` z uzasadnieniem!),
  - parsuje `data_transakcji` do `datetime` i wyznacza kolumnę pochodną `kwota_netto_po_rabacie`,
  - obsługuje błędne kwoty ujemne (`kwota_pln <= 0`) oraz wskazuje/filtruje (lub przycina) wartości odstające z wyraźnym uzasadnieniem decyzji biznesowej.
- Uruchom ponownie `audytuj_jakosc_danych(df_clean)` i zestaw kluczowe metryki **przed vs po czyszczeniu** w przejrzystej tabeli.
- Wykonaj min. **2 agregacje `groupby().agg()`** (np. przychód i średnia ocena wg kategorii oraz wg miast / kanałów sprzedaży).

### Część C — Wizualizacja (`pandas .plot()` + czysty `matplotlib`)
Przygotuj min. **3 czytelne, dobrze opisane wykresy** (tytuł, nazwy i jednostki na osiach, siatka), w tym co najmniej **jeden wykres wykonany w czystym `matplotlib`** (`fig, ax = plt.subplots(...)`) i zapisany do pliku PNG (`fig.savefig(..., dpi=150, bbox_inches="tight")`):
1. **Wykres jakości danych:** np. procent braków danych per kolumna (`barh`) albo porównanie liczby „wariantów” nazw miast przed i po normalizacji.
2. **Wykres rozkładu i wartości odstających:** np. zestawienie dwóch paneli (`1 × 2`) w czystym `matplotlib` — histogram `kwota_pln` **przed** (z zaznaczoną linią progu IQR `ax.axvline(...)`) oraz **po** czyszczeniu.
3. **Wykres biznesowy po czyszczeniu:** np. łączny przychód wg kategorii lub miesięczny trend sprzedaży (`bar` / `line`).

### Część D — Wnioski i organizacja projektu (Git + Markdown)
- Zwięzłe podsumowanie w ostatniej sekcji notatnika oraz w pliku `README.md` Twojego repozytorium:
  - jakie błędy jakościowe wykrył audytor i jak wpłynęłyby na wyniki, gdyby je pominąć (np. różnica średniej `kwota_pln` przed vs po czyszczeniu!),
  - 3–4 najważniejsze wnioski biznesowe ze zbioru.
- Praca oddana w repozytorium Git z plikiem `.gitignore` oraz min. **4 sensownymi commitami** dokumentującymi etapy pracy (np. inicjalizacja → funkcje audytora → czyszczenie i analiza → wykresy i wnioski).

---

## 4. Rubryka oceniania (100 pkt)

| Obszar oceny | Maks. pkt | Kryteria szczegółowe |
| :--- | :---: | :--- |
| **1. Git i dokumentacja Markdown** | **15 pkt** | Poprawny `.gitignore`, min. 4 sensowne commity, czytelny `README.md` (opis projektu, uruchomienie, główne wnioski) |
| **2. Jakość kodu Pythona (Moduły 2–5)** | **25 pkt** | Min. 4 własne funkcje z docstringami i *type hintami*, *comprehensions*, obsługa wyjątków (`try/except`, `raise`), zapis raportów do plików (`pathlib`, `with open`), styl PEP 8, czyste wykonanie *Restart & Run All* |
| **3. Audyt i czyszczenie (`NumPy` + `pandas 3.x`)** | **30 pkt** | Poprawna implementacja IQR w `NumPy`, wykrycie braków/duplikatów/niespójnych tekstów, poprawne i uzasadnione czyszczenie (z poszanowaniem *Copy-on-Write*), min. 2 agregacje `groupby` |
| **4. Wizualizacja (`pandas` + `matplotlib`)** | **20 pkt** | Min. 3 czytelne wykresy z opisami osi i tytułami, porównanie przed/po czyszczeniu, min. 1 wykres w czystym `matplotlib` zapisany do PNG |
| **5. Wnioski analityczne** | **10 pkt** | Konkretne wnioski poparte liczbami (w tym ocena wpływu błędów jakościowych na metryki biznesowe) |

**Progi zaliczenia:** zaliczenie od **51 pkt**.

---

## 5. Lista kontrolna przed oddaniem projektu

- [ ] Uruchomiono w Jupyterze **Restart Kernel and Run All Cells** — wszystkie komórki wykonują się od góry do dołu bez błędów.
- [ ] Wszystkie funkcje posiadają zwięzły *docstring* i adnotacje typów (*type hints*).
- [ ] Pliki robocze generowane przez kod trafiają do katalogu ignorowanego przez `.gitignore` (np. `data/output/`).
- [ ] W repozytorium znajduje się uzupełniony notatnik, `README.md` oraz min. 4 czytelne commity w historii Git.
