<!-- state
Project state: Done — analiza przeszła przegląd w świeżym kontekście, a Radek przyjął ją, zlecając plan według niej i rozstrzygając strefę czasową (UTC); brak otwartych decyzji.
Next action: Realizacja według [plan.md](plan.md); właściciel: koordynator planu.
Decision owner: Radek — decyduje, czy i jak dodać stopkę z datą ostatniego wdrożenia na stronie testowej herdr-pages-trial.
Stop condition: Analiza kończy się, gdy wiadomo, skąd wziąć datę ostatniego wdrożenia, gdzie i jak wstawić ją do stopki w formacie YYYY-MM-DD oraz jakie są ryzyka; albo gdy dowody pokażą, że repozytorium nie zawiera mechanizmu wdrożenia — wtedy wynik opisuje tę lukę.
Open questions: brak. Strefę czasową (UTC, `date -u +%F`) i angielską etykietę rozstrzygnął Radek 2026-12-09 w poleceniu /phase-plan.
Brief: czytelnik — Radek, właściciel repozytorium; typ — propozycja zmiany (references/writing-change-proposal.md), sekcje: Wniosek, Stan obecny, Problem, Proponowane rozwiązanie, Przykład, Warunki i decyzje. Format daty wybrany przez Radka 2026-12-09 w menu wyboru: „Tylko data ISO” (2026-12-09).
Evidence: commit 0a9f33d; `gh run list` i `gh run view 48265649195` odczytane 2026-12-09; `gh api repos/rmaziarka/herdr-pages-trial/pages` (build_type: workflow). Nie sprawdzono strony na żywo w przeglądarce ani nie uruchomiono workflow ze zmianą.
Review: przegląd w świeżym kontekście 2026-12-09 — fakty zgodne ze źródłami, struktura poprawna; poprawiono kontrolę po wdrożeniu (nie mogła przejść), zawężono cel (data bez godziny nie odróżnia wdrożeń z tego samego dnia), przeniesiono otwartą decyzję do Wniosku, zmieniono zabezpieczenie na brak placeholdera i dodano opóźnienie cache Pages. Follow-up review: self-check autorki.
-->

# Stopka z datą ostatniego wdrożenia — analiza

## Wniosek

- **Zadanie:** strona testowa herdr-pages-trial ma pokazywać w stopce datę ostatniego wdrożenia w formacie ISO bez godziny, np. `2026-12-09`.
- **Rozwiązanie:** dodać do `public/index.html` element `<footer>` z placeholderem i w workflow `pages.yml`, przed krokiem `upload-pages-artifact`, podmienić placeholder na datę uruchomienia workflow (`date -u +%F`).
- **Powód:** datę trzeba nadawać w chwili wdrożenia, a nie brać z commita — ostatnie wdrożenie uruchomiono ręcznie (`workflow_dispatch`) 5 minut po commicie, więc data commita nie oznacza daty wdrożenia.
- **Strefa czasowa:** data liczona w UTC (`date -u +%F`); etykieta stopki po angielsku.
- **Ograniczenie:** data bez godziny pokazuje dzień wdrożenia, ale nie odróżnia dwóch wdrożeń z tego samego dnia.

```mermaid
flowchart LR
  A["push na main<br/>lub ręczne uruchomienie"] --> B["checkout<br/>(public/index.html z placeholderem)"]
  B --> C["NOWY krok: wstaw datę<br/>date -u +%F → stopka"]
  C --> D["upload-pages-artifact<br/>(katalog public)"]
  D --> E["deploy-pages<br/>→ rmaziarka.github.io/herdr-pages-trial"]
```

## Stan obecny

- Strona to jeden statyczny plik [`public/index.html`](public/index.html) bez stopki i bez kroku budowania; tekst jest po angielsku (`lang="en"`).
- Wdrażanie prowadzi [`.github/workflows/pages.yml`](.github/workflows/pages.yml): uruchamia się po pushu na `main` i ręcznie (`workflow_dispatch`), pakuje katalog `public` (`upload-pages-artifact`, `path: public`) i publikuje go przez `deploy-pages`. GitHub Pages działa w trybie `build_type: workflow` (odczyt API z 2026-12-09), więc zawartość strony to dokładnie to, co workflow spakuje.
- Historia uruchomień (odczyt 2026-12-09): push 08:51:08Z i `workflow_dispatch` 08:56:15Z — oba na tym samym commicie `0a9f33d`.

## Problem

Strona nie podaje, kiedy ją ostatnio wdrożono, więc test akceptacyjny ani człowiek nie widzi, z którego dnia pochodzi oglądana wersja. Informacji nie da się zapisać na stałe w repozytorium: data musi powstać przy każdym uruchomieniu workflow, także ręcznym bez nowego commita.

## Proponowane rozwiązanie

1. **Stopka w `public/index.html`** — po `</main>`:

   ```html
   <footer>
     <p>Last deployed: <time datetime="__DEPLOY_DATE__">__DEPLOY_DATE__</time></p>
   </footer>
   ```

   Etykieta jest po angielsku, bo strona ma `lang="en"`; polska etykieta („Ostatnie wdrożenie:”) wymagałaby też zmiany `lang` na `pl`.

2. **Nowy krok w `pages.yml`** — między `configure-pages` a `upload-pages-artifact`:

   ```yaml
         - name: Stamp deploy date
           run: |
             DEPLOY_DATE="$(date -u +%F)"
             sed -i "s/__DEPLOY_DATE__/${DEPLOY_DATE}/g" public/index.html
             ! grep -q __DEPLOY_DATE__ public/index.html
   ```

   Podmiana zmienia tylko kopię roboczą na runnerze; w repozytorium zostaje placeholder. `! grep -q __DEPLOY_DATE__` przerywa workflow, gdy placeholder został w pliku, więc strona z niewypełnionym placeholderem nie trafi na produkcję.

Data oznacza chwilę zbudowania artefaktu — kilkanaście sekund przed publikacją (całe uruchomienie trwa ok. 20 s). Gdy `deploy-pages` się nie powiedzie, na stronie zostaje poprzednia wersja z poprzednią datą, więc stopka nie pokaże daty wdrożenia, które nie doszło do skutku.

## Przykład

Przykład hipotetyczny: workflow ze zmianą uruchomiony 2026-12-10 o 08:56 UTC → krok „Stamp deploy date” zapisuje `2026-12-10` → strona pod https://rmaziarka.github.io/herdr-pages-trial/ pokazuje „Last deployed: 2026-12-10”. Sprawdzenie po wdrożeniu: `curl -s https://rmaziarka.github.io/herdr-pages-trial/ | grep 'datetime="2026-12-10"'`. GitHub Pages zwraca `cache-control: max-age=600` (odczyt 2026-12-09), czyli trzyma stronę w cache do 10 minut, więc sprawdzenie zaraz po wdrożeniu może zwrócić poprzednią wersję — trzeba ponowić je po kilku minutach.

## Warunki i decyzje

| Kwestia | Skutek | Kto rozstrzyga |
|---|---|---|
| **Strefa czasowa: UTC.** Data powstaje poleceniem `date -u +%F`. | Wdrożenie między 0:00 a 1:00 (zimą) lub 2:00 (latem) czasu polskiego pokaże poprzedni dzień; format nie zawiera strefy, więc czytelnik jej nie zobaczy. | Rozstrzygnięte przez Radka |
| Dwa wdrożenia tego samego dnia wyglądają w stopce identycznie (np. oba uruchomienia z 2026-12-09, odstęp 5 min). | Test, który musi rozpoznać konkretne wdrożenie, nie oprze się na stopce; potrzebowałby godziny albo numeru uruchomienia (`github.run_id`) np. w atrybucie `data-` lub komentarzu HTML. | Radek, jeśli taki test powstanie |
| Placeholder `__DEPLOY_DATE__` widać, gdy ktoś otworzy `public/index.html` lokalnie. | Tylko kosmetyka; nie trafia na stronę dzięki kontroli `! grep -q __DEPLOY_DATE__`. | — |
| Strona jest fixture'em testów akceptacyjnych Herdr ([README](README.md)). | Jeśli któryś test porównuje całą treść strony, nowa stopka zmieni oczekiwany wynik. Repozytorium nie zawiera takich testów; nie sprawdzono testów poza nim. | Radek |
