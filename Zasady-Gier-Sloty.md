# 🍒 Zasady Gier: Sloty

Wynik każdego spinu jest generowany i rozliczany wyłącznie na backendzie. Frontend może animować wynik, ale nie może go obliczać ani modyfikować.

## Parametry do zatwierdzenia

- wymiary bębna,
- liczba i układ linii wygrywających,
- dostępne stawki,
- symbole i tabela wypłat,
- docelowe RTP.

## Wymagania techniczne

1. Backend pobiera i waliduje stawkę.
2. Backend atomowo pobiera zakład z portfela.
3. Backend generuje macierz symboli bez użycia danych z frontendu.
4. Backend oblicza wygraną z wersjonowanej tabeli wypłat.
5. Backend zapisuje wynik rundy i zwraca nowe saldo.

RTP jest parametrem projektowym i musi być potwierdzony testem statystycznym na dużej liczbie spinów; pojedyncza sesja nie jest dowodem osiągnięcia RTP.
