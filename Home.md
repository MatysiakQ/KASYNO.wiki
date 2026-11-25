# 🎰 Kasyno Online – Baza Wiedzy (Wiki)

Witamy w dokumentacji projektu **Kasyno Online**. Wiki opisuje zakres MVP, reguły biznesowe, architekturę, zasady gier i sposób pracy zespołu.

## 🎯 Cel projektu

Stworzenie webowej aplikacji kasynowej obejmującej ruletkę europejską i automat do gry. Użytkownicy będą mogli zakładać konta, korzystać z portfela, grać oraz przeglądać historię rozgrywek. Projekt zakłada płatności i depozyty; BLIK nie będzie obsługiwany.

Saldo i stawki są prowadzone w złotych polskich, natomiast łączna suma wygranych w profilu gracza jest prezentowana w pesos. Wynik gry i rozliczenie salda są obsługiwane przez backend.

## 🧭 Najważniejsze strony

- [Roadmapa i zakres MVP](Roadmapa-MVP)
- [Architektura i bezpieczeństwo](Architektura-I-Bezpieczenstwo)
- [Ekonomia i portfel](Ekonomia-I-Portfel)
- [Zasady gier: ruletka](Zasady-Gier-Ruletka)
- [Zasady gier: sloty](Zasady-Gier-Sloty)
- [Zasady pracy zespołu](Zasady-Pracy-Zespolu)
- [Definition of Done](Definition-of-Done)
- [Rejestr decyzji projektowych](Decyzje-Projektowe)
- [Agenda pierwszego spotkania](Agenda-Startowa)
- [Kanban projektu](Kanban)

## 📖 Słownik

- **Gracz (User):** zarejestrowany użytkownik aplikacji.
- **Saldo:** środki użytkownika prowadzone w złotych polskich.
- **Zakład (Bet):** kwota postawiona w pojedynczej rundzie.
- **Runda (Round):** pojedyncze rozstrzygnięcie zakładu.
- **RTP (Return to Player):** długoterminowy procent zakładów zwracany graczom.
- **Payline:** linia symboli, która może wygenerować wygraną w slocie.
- **Portfel (Wallet):** saldo gracza oraz historia operacji.

## ✅ Zasada nadrzędna

Każda zmiana stanu portfela musi być wykonana atomowo na backendzie, mieć identyfikator operacji i pozostawić ślad w historii transakcji.
