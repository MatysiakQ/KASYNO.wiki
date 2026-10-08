# 🍒 Zasady Gier: Sloty (Automaty)

Ten dokument definiuje logikę działania wirtualnych maszyn slotowych. Pamiętamy, że **wynik każdego zakręcenia musi być generowany wyłącznie po stronie backendu** (Frontend zajmuje się tylko animacją).

## Mechanika Podstawowa
*   **Rodzaj maszyny:** `[ DECYZJA ZESPOŁU: np. Klasyczna maszyna owocowa 3x3 lub nowoczesny wideo slot 5x3 ]`.
*   **Ilość linii wygrywających (Paylines):** `[ DECYZJA ZESPOŁU: np. 5 linii: 3 poziome i 2 ukośne ]`.
*   **Wartość zakładu (Spin):** `[ DECYZJA ZESPOŁU: np. Gracz może ustawić stawkę 10, 50 lub 100 żetonów za jeden spin ]`.

## Tabela Symboli i Mnożników (Paytable)
*(Przykładowa tabela dla klasycznych owoców - do uzupełnienia/zmiany)*
*   **Wiśnie (Cherry):** `[ DECYZJA ZESPOŁU: np. 3 w linii = x2 zakładu ]`
*   **Cytryny (Lemon):** `[ DECYZJA ZESPOŁU: np. 3 w linii = x5 zakładu ]`
*   **Dzwonki (Bell):** `[ DECYZJA ZESPOŁU: np. 3 w linii = x10 zakładu ]`
*   **Siódemki (Lucky 7):** `[ DECYZJA ZESPOŁU: np. 3 w linii = x50 zakładu ]`

## Matematyka i Uczciwość
*   **RTP (Return to Player):** Algorytm serwera powinien celować w RTP na poziomie `[ DECYZJA ZESPOŁU: np. 95% ]`. Oznacza to, że z każdych postawionych 100 żetonów system w dłuższym czasie oddaje graczom 95 żetonów.
*   **Generowanie wyników:** Backend wykorzystuje bezpieczny generator liczb losowych (RNG) do ustalenia macierzy symboli PRZED rozpoczęciem animacji na frontendzie.
