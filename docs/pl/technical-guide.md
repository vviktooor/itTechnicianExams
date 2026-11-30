<p><a href="../technical-guide.md"><img alt="English" src="https://img.shields.io/badge/English-526077?style=flat-square"></a>&nbsp;<img alt="Polski" src="https://img.shields.io/badge/Polski-20C9B0?style=flat-square"></p>

# Instrukcja techniczna: itTechnicianExams

Autor: WR · [Powrót do README](../../README.pl.md)

## Architektura i zależności

| Ścieżka | Rola |
|---|---|
| `exams/<kod>-<rrrr>-<mm>-<zadanie>/sheet/` | `exam.pdf` i oryginalne materiały |
| `exams/<…>/solution/` | Strony HTML/PHP, CSS, przetworzone obrazy |
| `exams/<…>/answer/` | `kwerendy.txt` i wyniki kwerend `kwN.png` |
| `exams/exams.json` | Manifest: `entry`, `sql`, `database`, `pdf`, `queries`, `query_count` |
| `tools/queries.mjs` | Czyta `kwerendy.txt` (nagłówki `-- Zapytanie N:`); `check` sprawdza liczbę kwerend |
| `tools/screenshots.mjs` | Ładuje każdą bazę, robi zrzut strony i renderuje wynik każdej kwerendy |

Zależności: PHP `mysqli`, klient MariaDB, Node z Playwright (tylko narzędzia).

## API, baza danych, integracje, bezpieczeństwo

- Brak API i integracji. Każdy egzamin ma własną bazę z `sheet/*.sql` (albo `answer/kwiaciarnia.sql` w zadaniu z kwiaciarnią, gdzie eksport jest odpowiedzią).
- Bezpieczeństwo: rozwiązania odwzorowują egzamin (root bez hasła, `mysqli`); dane z formularzy są escapowane `mysqli_real_escape_string` lub rzutowane na liczby. Nie wystawiaj ich na publicznym serwerze.
- Obrazy wyników uruchamiają kwerendy po kolei na świeżej bazie; `CREATE USER` jest najpierw usuwany, żeby powtórki działały.

## Testy, utrzymanie i diagnostyka

```bash
git ls-files -z '*.php' | xargs -0 -n1 php -l
node tools/queries.mjs check
node tools/screenshots.mjs [katalog-egzaminu ...]
python3 .github/wr/repo_check.py .
```

CI uruchamia `php -l`, kontrolę plików z manifestu i `queries.mjs check`. Nowy egzamin: utwórz `sheet/`, `solution/`, `answer/`, dodaj wpis do manifestu z `query_count`, uruchom dla niego `screenshots.mjs` i dodaj wiersz w README.

---

Dokument jest aktualizowany przy każdym wydaniu.
