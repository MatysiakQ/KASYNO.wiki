# 📋 Kanban projektu

## Stan konfiguracji

Docelowo używamy **GitHub Projects (Projects v2)** powiązanego z repozytorium `MatysiakQ/KASYNO`. Obecne issue’y mają już etykiety statusu jako bezpieczny fallback do czasu utworzenia tablicy.

## Kolumny / statusy

1. **Backlog** — pomysł lub zadanie niegotowe do rozpoczęcia.
2. **Ready** — kryteria akceptacji i zależności są jasne, można zaczynać.
3. **In Progress** — ktoś aktualnie pracuje nad zadaniem.
4. **In Review** — istnieje Pull Request i czeka na review.
5. **QA** — review przeszło, trwa testowanie.
6. **Blocked** — zadanie ma przeszkodę; komentarz musi wyjaśniać jaką.
7. **Done** — PR zmergowany do `main`, testy przeszły, dokumentacja zaktualizowana.

## Pola projektu

- **Status:** powyższe wartości,
- **Priority:** high / medium / low,
- **Area:** frontend / backend / database / security / documentation / devops,
- **Size:** S / M / L,
- **Milestone:** np. `MVP 0.1 — przygotowanie i fundamenty`,
- **Assignee:** osoba odpowiedzialna,
- **Iteration:** ustalany przez zespół po spotkaniu.

## Widoki

- **MVP Board:** widok Board, grupowanie po Status, filtr `milestone:MVP 0.1`.
- **Backlog:** widok Table, sortowanie po Priority i Size.
- **Bugs:** filtr `label:bug`.
- **Documentation:** filtr `label:documentation`.

## Reguły pracy

- Jedna osoba nie ma więcej niż 1–2 zadań w `In Progress`.
- Issue przechodzi do `Ready` dopiero po dopisaniu kryteriów akceptacji.
- Każde zadanie w `In Review` musi mieć Pull Request.
- `Done` tylko po merge do `main`; nie zamykamy issue ręcznie przed merge.
- `Blocked` wymaga komentarza z przyczyną, właścicielem i następnym krokiem.
- Zmiana statusu powinna odpowiadać rzeczywistemu stanowi pracy.

## Utworzenie tablicy

Osoba z uprawnieniami do Projects tworzy projekt użytkownika lub organizacji:

1. GitHub → Projects → **New project** → Board.
2. Nazwa: `KASYNO — Development Board`.
3. Dodaj repozytorium `MatysiakQ/KASYNO` jako źródło issue’ów.
4. Zostaw statusy w kolejności z tej strony; dodaj `Blocked` i `QA`.
5. Dodaj pola `Priority`, `Area`, `Size`, `Milestone`, `Assignee`.
6. Dodaj widoki `MVP Board`, `Backlog`, `Bugs`, `Documentation`.
7. Włącz automatyczne dodawanie nowych issue’ów z repozytorium.
8. Przypnij issue #1–#6 do projektu i ustaw ich status na `Backlog`.

Jeśli Projects v2 nie jest dostępne dla konta, używamy tymczasowo statusowych etykiet `status:*` i filtrowania issue’ów.
