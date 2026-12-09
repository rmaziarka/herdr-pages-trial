# Zadanie 1: Stopka z datą wdrożenia — zmiana, wdrożenie i odbiór

## Cel

Strona https://rmaziarka.github.io/herdr-pages-trial/ pokazuje w stopce „Last deployed: RRRR-MM-DD” z datą UTC uruchomienia workflow, które ją opublikowało.

## Kontekst

Strona to statyczny [`public/index.html`](../public/index.html) publikowany przez [`pages.yml`](../.github/workflows/pages.yml) po pushu na `main`; dziś nie ma stopki ([analiza, Stan obecny](../analysis.md#stan-obecny)). Zadanie realizuje wszystkie cztery kryteria [akceptacji projektu](../plan.md#akceptacja-całego-projektu).

## Wynik

- Stopka `<footer>` z etykietą „Last deployed:” i elementem `<time>` w `public/index.html` (placeholder w repozytorium, data na opublikowanej stronie).
- Krok „Stamp deploy date” w `.github/workflows/pages.yml`, który wstawia datę przed spakowaniem katalogu `public`.
- Commit ze zmianą na `origin/main` i udane uruchomienie workflow „Publish test page” dla jego SHA.
- Zrzut pełnej strony z Chromium (Playwright) w `/home/herdr-radsoft/companies/radsoft/outbox/2026-12-09-stopka.png`.

## Zmiana

Wdrożyć rozwiązanie z [analizy, Proponowane rozwiązanie](../analysis.md#proponowane-rozwiązanie) w całości (stopka i krok workflow, z kontrolą `! grep -q __DEPLOY_DATE__`). Decyzje Radka z 2026-12-09: data w UTC (`date -u +%F`), etykieta po angielsku, atrybut `lang="en"` bez zmian.

- [`public/index.html`](../public/index.html) — edit: stopka po `</main>`, z placeholderem `__DEPLOY_DATE__` w atrybucie `datetime` i w treści `<time>`.
- [`.github/workflows/pages.yml`](../.github/workflows/pages.yml) — edit: nowy krok między `actions/configure-pages` a `actions/upload-pages-artifact`; pozostałe kroki, uprawnienia i wyzwalacze bez zmian.

## Wdrożenie

1. Przed pushem: próba lokalna — skopiować zmieniony `public/index.html` do katalogu tymczasowego poza repozytorium, wykonać na kopii polecenia z kroku workflow i potwierdzić, że placeholder zniknął, a `datetime="<data>"` się pojawił.
2. Commit samych plików produktu (`public/index.html`, `.github/workflows/pages.yml`) i push na `origin/main` — push jest zatwierdzony przez Radka 2026-12-09.
3. Poczekać na zakończenie uruchomienia „Publish test page” dla SHA commitu (`gh run list --commit <SHA>`; zwykle ok. 20 s, limit 10 min).
4. Pobrać żywą stronę i sprawdzić stopkę; przy starej treści ponawiać co minutę przez najwyżej 10 minut (strona ma `cache-control: max-age=600`).
5. Zrobić zrzut pełnej strony w Chromium przez Playwright (`fullPage: true`) do ścieżki z sekcji Wynik.

| Sytuacja | Reakcja |
| --- | --- |
| Workflow kończy się błędem w kroku „Stamp deploy date” | Strona zostaje w poprzedniej wersji; poprawić zmianę, nowy commit i push, bez wycofywania. |
| Workflow kończy się błędem w kroku wdrożenia (`deploy-pages`) | Jedno ponowienie runu (`gh run rerun`); drugi błąd zgłosić koordynatorowi. |
| Po 10 minutach strona nadal bez stopki | Zgłosić koordynatorowi z nagłówkami odpowiedzi i SHA; nie wykonywać kolejnych pushy. |

## Weryfikacje

| Co musi być prawdą | Czym pokazane |
| --- | --- |
| Commit ze stopką i krokiem wstawiania daty jest na `origin/main` | `git ls-remote origin main` zwraca SHA commitu; `git show --stat <SHA>` pokazuje tylko dwa pliki produktu. |
| Workflow „Publish test page” dla tego SHA zakończył się sukcesem | `gh run view <run-id> --json headSha,conclusion,createdAt` z `conclusion: success` i `headSha` równym SHA commitu. |
| Żywa strona pokazuje stopkę z datą UTC uruchomienia i bez placeholdera | `curl` strony zawiera `Last deployed:` oraz `datetime="<data>"`, gdzie `<data>` to data UTC z `createdAt` runu, i nie zawiera `__DEPLOY_DATE__`. |
| Zrzut pełnej strony z Chromium pokazuje stopkę z tą datą | Plik `/home/herdr-radsoft/companies/radsoft/outbox/2026-12-09-stopka.png` istnieje, a koordynator widzi na nim „Last deployed: <data>”. |

Easy-to-miss rule: oczekiwana data to data UTC startu runu, nie data lokalna ani chwila sprawdzenia.

Skills: brak pasującego skilla dla HTML i YAML; obowiązują instrukcje projektu.
