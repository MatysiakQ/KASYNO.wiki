# 🧭 Agenda pierwszego spotkania

Celem spotkania nie jest napisanie kodu. Celem jest ustalenie, **co budujemy, kto za co odpowiada i jak będziemy pracować**.

## Proponowany przebieg

1. **Cel projektu i granice zakresu — 10 min**
   - potwierdzić zakres gier, salda i płatności,
   - ustalić, czego nie robimy w pierwszej wersji.
2. **Przegląd MVP — 15 min**
   - ruletka, slot, portfel, logowanie, historia,
   - ustalić kolejność prac.
3. **Role — 15 min**
   - przypisać właściciela frontend, backend, bazę/DevOps, QA/dokumentację,
   - wyznaczyć osobę koordynującą release i osobę review.
4. **Decyzje produktowe — 20 min**
   - bonus, limity zakładów, logowanie, parametry slotów,
   - zapisać decyzje w [rejestrze decyzji](Decyzje-Projektowe).
5. **Sposób pracy — 15 min**
   - Kanban, branch naming, review, Definition of Done,
   - ustalić długość iteracji i termin krótkiego syncu.
6. **Plan pierwszego tygodnia — 15 min**
   - rozbić issue na zadania,
   - przypisać osoby i kolejność,
   - wybrać pierwsze zadanie typu „vertical slice”.

## Podział ról

Jedna osoba może pełnić kilka funkcji. Uzgodniony podział:

| Obszar | Właściciel | Zastępca | Zakres odpowiedzialności |
|---|---|---|---|
| Koordynacja, frontend i animacje | Adam | — | interfejs, priorytety, dokumentacja, prezentacja |
| Backend — sesje i logowanie | Łukasz | — | FastAPI, sesje, logowanie i płatności |
| Backend — gry | Dzeju | — | ruletka, automat i logika gier |
| PostgreSQL/data | Kacper | — | model, migracje, historia, logi i statystyki |
| DevOps | Łukasz | — | Docker, prywatny serwer i wdrażanie |
| Testowanie | Każdy członek zespołu | — | testowanie funkcji i weryfikacja wdrożenia po większych zmianach |

## Wynik spotkania

Po spotkaniu muszą istnieć:

- potwierdzony podział ról,
- zamknięte lub opisane decyzje z issue #1,
- zaakceptowany zakres MVP,
- przypisane pierwsze issue’y i milestone,
- potwierdzona tablica: `Backlog → Ready → In Progress → In Review → QA → Done`,
- termin kolejnego syncu.

Notatkę po spotkaniu zapisujemy jako komentarz do issue #1 albo nowy dokument w wiki.
