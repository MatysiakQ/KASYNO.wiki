# 🧭 Agenda pierwszego spotkania

Celem spotkania nie jest napisanie kodu. Celem jest ustalenie, **co budujemy, kto za co odpowiada i jak będziemy pracować**.

## Proponowany przebieg

1. **Cel projektu i granice zakresu — 10 min**
   - potwierdzić, że MVP używa wyłącznie wirtualnych żetonów,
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

## Macierz ról do uzupełnienia

Jedna osoba może mieć kilka ról. Każdy obszar powinien mieć właściciela i zastępcę.

| Obszar | Właściciel | Zastępca | Zakres odpowiedzialności |
|---|---|---|---|
| Koordynacja projektu | Do ustalenia | Do ustalenia | priorytety, spotkania, blokery |
| Frontend React/TypeScript | Do ustalenia | Do ustalenia | widoki, stan UI, integracja API |
| Backend Python | Do ustalenia | Do ustalenia | API, reguły gier, autoryzacja |
| PostgreSQL/data | Do ustalenia | Do ustalenia | model, migracje, transakcje, backup |
| QA/testy | Do ustalenia | Do ustalenia | scenariusze, regresja, kryteria akceptacji |
| DevOps/CI | Do ustalenia | Do ustalenia | workflowy, środowiska, deployment |
| Dokumentacja | Do ustalenia | Do ustalenia | wiki, decyzje, README, changelog |

## Wynik spotkania

Po spotkaniu muszą istnieć:

- uzupełniona macierz ról,
- zamknięte lub opisane decyzje z issue #1,
- zaakceptowany zakres MVP,
- przypisane pierwsze issue’y i milestone,
- potwierdzona tablica: `Backlog → Ready → In Progress → In Review → QA → Done`,
- termin kolejnego syncu.

Notatkę po spotkaniu zapisujemy jako komentarz do issue #1 albo nowy dokument w wiki.
