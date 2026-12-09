# Stopka z datą ostatniego wdrożenia na stronie testowej

Project state: In progress - realizacja zadania 1 (zmiana lokalna, recenzje, potem push i wdrożenie).

Next action: Zmiana stopki i kroku workflow przez workera, potem dwie niezależne recenzje; właściciel: koordynator.

## Questions for the owner

| Asked | Question | Recommendation | Blocks |
| --- | --- | --- | --- |

- Strona https://rmaziarka.github.io/herdr-pages-trial/ pokazuje w stopce „Last deployed: RRRR-MM-DD” z datą UTC wdrożenia, nadawaną przy każdym uruchomieniu workflow.
- Zakres: `public/index.html` i `.github/workflows/pages.yml`; Ticket: none.
- Wymagania i rozwiązanie: [analysis.md](analysis.md#proponowane-rozwiązanie); format daty, strefa UTC (`date -u +%F`) i angielska etykieta są decyzjami Radka z 2026-12-09.

## Akceptacja całego projektu

| Oczekiwany wynik | Warunek akceptacji |
| --- | --- |
| Zmiana jest na `origin/main` | Commit ze stopką i krokiem wstawiania daty jest widoczny na `origin/main` (`git ls-remote origin main` zwraca jego SHA). |
| Wdrożenie tego commitu się udało | Uruchomienie workflow „Publish test page” dla SHA tego commitu kończy się statusem `success`. |
| Strona pokazuje dzisiejszą datę | Pobrana strona https://rmaziarka.github.io/herdr-pages-trial/ zawiera stopkę „Last deployed:” z datą równą `date -u +%F` z dnia wdrożenia i nie zawiera `__DEPLOY_DATE__`. |
| Zrzut strony w outbox | Zrzut pełnej strony z Chromium (Playwright) jest zapisany w `/home/herdr-radsoft/companies/radsoft/outbox/` i widać na nim stopkę z tą datą. |

## Zadania

| ID | Task | Outcome | Contract | Depends on | Wave | State | Acceptance evidence | Deployment | Owner action |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Stopka z datą wdrożenia — zmiana, wdrożenie i odbiór | Opublikowana strona ze stopką „Last deployed: <data UTC>”, udany workflow dla commitu i zrzut z Chromium w outbox | [tasks/task-1-deploy-date-footer.md](tasks/task-1-deploy-date-footer.md) | - | 1 | In progress | - | - | brak; push na `main` jest zlecony w kryteriach akceptacji |

## Ryzyka realizacji

| Ryzyko | Gdzie obsłużone | Jak obsłużone |
| --- | --- | --- |
| Cache GitHub Pages — strona zwraca `cache-control: max-age=600`, więc sprawdzenie tuż po wdrożeniu może pokazać starą wersję | [Zadanie 1](tasks/task-1-deploy-date-footer.md) | Sprawdzenie treści i zrzut wykonywane z ponowieniem do 10 minut po zakończeniu workflow. |
| Zmiana daty UTC między wdrożeniem a sprawdzeniem ([analiza](analysis.md#warunki-i-decyzje)) | [Zadanie 1](tasks/task-1-deploy-date-footer.md) | Oczekiwana data to `date -u +%F` z chwili uruchomienia workflow (odczyt z czasu startu runu), nie z chwili sprawdzenia. |
| Push na `main` od razu publikuje stronę produkcyjną | [Zadanie 1](tasks/task-1-deploy-date-footer.md) | Przed pushem lokalna próba podmiany daty i kontroli placeholdera na kopii pliku; krok workflow przerywa wdrożenie, gdy placeholder zostanie w pliku. |
