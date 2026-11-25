# 🏗️ Architektura i bezpieczeństwo

## Stack technologiczny

- **Frontend:** React + TypeScript
- **Backend:** FastAPI
- **Baza danych:** PostgreSQL

## Podział odpowiedzialności

- **Frontend:** prezentuje stan, wysyła żądania i odtwarza animację wyniku.
- **Backend:** uwierzytelnia użytkownika, waliduje zakład, losuje wynik, rozlicza portfel i zapisuje historię.
- **Baza danych:** przechowuje użytkowników, portfele, rundy i transakcje.

Projekt jest uruchamiany w kontenerach Docker na prywatnym serwerze zespołu. Łukasz odpowiada za konfigurację serwera i wdrażanie.

Frontend nigdy nie może przesyłać wyniku gry ani kwoty wygranej jako wartości zaufanej.

## Minimalny przepływ rundy

1. Backend sprawdza sesję użytkownika i poprawność zakładu.
2. Backend blokuje portfel lub używa transakcji bazodanowej.
3. Backend sprawdza dostępne saldo i pobiera zakład.
4. Backend generuje wynik przy użyciu bezpiecznego RNG.
5. Backend oblicza wypłatę na podstawie reguł gry.
6. Backend zapisuje rundę i transakcje.
7. Backend zwraca wynik, wypłatę i nowe saldo.

## Wymagania bezpieczeństwa

- brak możliwości ujemnego salda,
- idempotency key dla żądań rozliczających rundę,
- ochrona przed race condition przy równoległych zakładach,
- walidacja wszystkich danych po stronie backendu,
- brak sekretów i kluczy w repozytorium,
- logowanie błędów bez ujawniania danych wrażliwych,
- testy jednostkowe wypłat oraz testy integracyjne transakcji.

## Kontrakt odpowiedzi rundy

Przykładowa odpowiedź API powinna zawierać: `roundId`, `game`, `bet`, `result`, `payout`, `balance` i `createdAt`. Błąd powinien mieć stabilny kod oraz komunikat przeznaczony dla użytkownika.
