# 🎰 Kasyno Online – Baza Wiedzy (Wiki)

Witamy w dokumentacji projektu **Kasyno Online**. Wiki opisuje zakres MVP, reguły biznesowe, architekturę, zasady gier i sposób pracy zespołu.

## 🎯 Cel projektu

Stworzenie webowej aplikacji symulującej kasyno z **wirtualną walutą**, obejmującej ruletkę europejską i sloty. Wynik gry jest rozstrzygany po stronie backendu, a frontend prezentuje wynik i animację.

Projekt nie obsługuje prawdziwych pieniędzy, wypłat ani depozytów.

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
- **Żeton (Token):** wirtualna waluta używana do gry.
- **Zakład (Bet):** kwota żetonów postawiona w pojedynczej rundzie.
- **Runda (Round):** pojedyncze rozstrzygnięcie zakładu.
- **RTP (Return to Player):** długoterminowy procent zakładów zwracany graczom.
- **Payline:** linia symboli, która może wygenerować wygraną w slocie.
- **Portfel (Wallet):** saldo gracza oraz historia operacji.

## ✅ Zasada nadrzędna

Każda zmiana stanu portfela musi być wykonana atomowo na backendzie, mieć identyfikator operacji i pozostawić ślad w historii transakcji.
