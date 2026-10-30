# 🎡 Zasady Gier: Ruletka

W MVP implementujemy **ruletkę europejską**: liczby od 1 do 36 oraz jedno zielone `0` (łącznie 37 pól).

## Wypłaty

| Zakład | Wypłata |
|---|---:|
| Straight Up (1 numer) | 35:1 |
| Split (2 numery) | 17:1 |
| Street (3 numery) | 11:1 |
| Corner (4 numery) | 8:1 |
| Six Line (6 numerów) | 5:1 |
| Kolumna / tuzin | 2:1 |
| Czerwone/czarne, parzyste/nieparzyste, 1–18/19–36 | 1:1 |

Wypłata jest liczona jako wygrana plus zwrot pierwotnego zakładu. Zakłady obejmujące `0` nie wygrywają dla zakładów prostych.

## Parametry do zatwierdzenia

- minimalny zakład,
- maksymalny zakład,
- czas fazy obstawiania,
- tryb solo lub multiplayer.

Do czasu decyzji parametry pozostają konfiguracją, a nie wartościami zaszytymi w kodzie.
