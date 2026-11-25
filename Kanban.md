# 📋 Kanban projektu

## Stan konfiguracji

Używamy gotowej tablicy **GitHub Projects (Projects v2)** powiązanej z repozytorium `MatysiakQ/KASYNO`. Etykiety statusu na issue’ach są dodatkową informacją o stanie pracy.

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

## Konfiguracja tablicy

Tablica jest gotowa i powiązana z repozytorium. Używa statusów oraz pól opisanych powyżej. Issue #1–#6 należą do początkowego backlogu; nowe issue’y dodajemy do tablicy i aktualizujemy ich status zgodnie z rzeczywistym postępem.
