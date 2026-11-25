# 💰 Ekonomia i Portfel

Saldo i stawki są prowadzone w złotych polskich. Łączna suma wygranych prezentowana w profilu gracza jest pokazywana w pesos.

## Zarządzanie saldem

- Użytkownik zakłada konto i otrzymuje saldo początkowe — kwota do ustalenia.
- Użytkownik może wpłacać pieniądze; planowane są płatności kartą. BLIK nie będzie obsługiwany.
- Po wyzerowaniu salda aplikacja wyświetla okno zachęcające do wpłaty.
- W notatkach przewidziano również możliwość pożyczki na wysoki procent; szczegóły pozostają do ustalenia.
- Po potwierdzeniu numeru telefonu użytkownik otrzymuje codzienny darmowy obrót.
- Za uzupełnienie pełnego profilu przewidziano dodatkowe 5% do depozytu.
- Bonusy do wpłat mogą być przyznawane okresowo.
- Link afiliacyjny może przyznawać nowemu graczowi 10% do depozytu.
- Wzmocnienie konta `is_boosted` działa jako mnożnik szansy na wygraną i może obowiązywać przez określoną liczbę gier.

## Rozliczanie rozgrywek

- Backend waliduje stawkę i dostępne saldo przed rozstrzygnięciem gry.
- Zmiany salda są rozliczane po stronie serwera.
- Po zakończeniu sesji saldo jest aktualizowane na podstawie zapisanych zdarzeń.
- Historia powinna pozwalać odtworzyć wynik rozgrywek i zmiany salda.
- System powinien chronić saldo przed nieprawidłowym rozliczeniem przy równoległych żądaniach.
- Szczegóły kwoty krytycznej, aktualizacji salda i przechowywania zdarzeń wymagają doprecyzowania.

## Konto

- Logowanie odbywa się za pomocą adresu poczty elektronicznej i hasła.
- Konto ma status aktywności, na przykład `is_active`.
- Czas przejścia w stan nieaktywny, odnawianie konta i usuwanie danych wymagają ustalenia.
