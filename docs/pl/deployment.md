<p><a href="../deployment.md"><img alt="English" src="https://img.shields.io/badge/English-526077?style=flat-square"></a>&nbsp;<img alt="Polski" src="https://img.shields.io/badge/Polski-20C9B0?style=flat-square"></p>

# Wdrożenie: itTechnicianExams

Autor: WR · [Powrót do README](../../README.pl.md)

## Wymagania i zależności

- PHP 8 z `mysqli` (działa XAMPP).
- MariaDB lub MySQL; lokalne konto `root` bez hasła, jak w arkuszach.
- Node 18+ z Playwright tylko do odtwarzania zrzutów i obrazów wyników kwerend.
- Uruchamiaj tylko na lokalnej maszynie testowej: konfiguracja egzaminacyjna (root bez hasła) nie nadaje się na serwer.

## Instalacja, konfiguracja, weryfikacja i rollback

Uruchomienie jednego egzaminu (nazwa bazy i strona startowa są w `exams/exams.json`):

```bash
git clone https://github.com/vviktooor/itTechnicianExams.git
cd itTechnicianExams
mysql -e "CREATE DATABASE wedkowanie CHARACTER SET utf8mb4"
mysql wedkowanie < exams/inf03-2022-06-anglers-portal/sheet/baza.sql
php -S localhost:8080 -t exams/inf03-2022-06-anglers-portal
# otwórz http://localhost:8080/solution/wedkuj.php
```

Katalog egzaminu jest katalogiem głównym serwera, więc strony z `solution/` mogą linkować do `../answer/` i `../sheet/`. W XAMPP skopiuj folder egzaminu do `htdocs/`.

Weryfikacja: strona wyświetla się bez ostrzeżeń PHP i pokazuje dane z bazy.
Rollback: usuń bazę i zaimportuj ją ponownie z `sheet/` (kwerendy z `answer/kwerendy.txt` zmieniają dane, np. `INSERT` i `ALTER TABLE`).

## Zdrowie usług i diagnostyka

- *Access denied for user 'root'*: rozwiązania łączą się jako `root` bez hasła, jak na egzaminie; użyj lokalnej instancji testowej.
- *Table '…' doesn't exist* w Linuksie: nazwy tabel rozróżniają wielkość liter; kwerendy używają małych liter jak w zrzutach baz.
- `node tools/screenshots.mjs` wypisuje `PASS`/`FAIL` dla każdej strony i zestawu kwerend; ostrzeżenie PHP na stronie to `FAIL`.

---

Dokument jest aktualizowany przy każdym wydaniu.
