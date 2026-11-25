# 🤝 Zasady Pracy Zespołu (Team Rules)

Zasady, które obowiązują nas podczas pracy z kodem i zadaniami.

## 1. Spotkania (Sync)
*   **Częstotliwość i termin:** `[ DECYZJA ZESPOŁU: np. Spotykamy się w każdy czwartek o 20:00 na Discordzie ]`.
*   Na każdym spotkaniu przeglądamy kolumny z tablicy Kanban.
*   **Komunikacja zespołu:** Discord i Messenger.

## 2. Tablica i zadania
*   Każde zadanie musi mieć swoje "Issue" na GitHubie.
*   Zawsze używamy dostępnych szablonów zadań.
*   Zabronione jest przesuwanie zadań do "Done", zanim Pull Request nie zostanie zmergowany.
*   Zadania i ich statusy śledzimy na gotowej tablicy GitHub Projects powiązanej z repozytorium.

## 3. Praca z Kodem (GitHub Flow)
*   Pracujemy w systemie małych gałęzi.
*   **Nazewnictwo gałęzi:**
    *   Nowe funkcje: `feat/krotka-nazwa` (np. `feat/roulette-wheel`)
    *   Poprawki błędów: `bug/krotka-nazwa` (np. `bug/wallet-negative-balance`)
    *   Inne (dokumentacja/zmiany w konfiguracji): `chore/krotka-nazwa`

## 4. Ochrona gałęzi `main`
*   Gałąź `main` jest zablokowana (Branch Protection).
*   Zakaz "Force Push".
*   Aby zmergować nową gałąź z `main`, potrzebny jest Pull Request oraz `[ DECYZJA ZESPOŁU: np. 1 zatwierdzenie / Approve od innego członka zespołu ]`.
