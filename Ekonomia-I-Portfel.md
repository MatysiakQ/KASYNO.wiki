# 💰 Ekonomia i Portfel (Wallet)

Ten dokument opisuje cykl życia wirtualnej waluty, wspólnej dla ruletki i slotów.

## Zarządzanie Saldo
*   **Saldo startowe:** Nowo zarejestrowany gracz otrzymuje `[ DECYZJA ZESPOŁU: np. 1000 żetonów na start ]`.
*   **Doładowanie (Darmowy Bonus):** Jeśli saldo Gracza spadnie do 0, może on odebrać bonus.
*   **Limit Bonusu:** Bonus można odebrać `[ DECYZJA ZESPOŁU: np. raz na 24 godziny / kwota to 500 żetonów ]`.

## Ochrona przed oszustwami (Backend)
*   **Race Conditions:** Backend musi zaimplementować blokady transakcji. Jeżeli gracz ma 10 żetonów i kliknie przycisk "SPIN" (w slocie) 10 razy w ułamku sekundy, tylko pierwsze żądanie może zostać przetworzone.
*   **Walidacja:** Każde polecenie odjęcia żetonów, wywołane np. z maszyny slotowej, musi upewnić się, że `saldo >= kwota_zakładu` ZANIM zwróci wylosowany układ symboli.

## Ograniczenia i Autoryzacja
*   Wymagany sposób logowania: `[ DECYZJA ZESPOŁU: np. Logowanie przez Google OAuth / Discord OAuth ]`.
