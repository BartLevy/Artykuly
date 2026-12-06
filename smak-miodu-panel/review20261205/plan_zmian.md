# Plan zmian: recenzja Foods, runda 1 (5 grudnia 2026)

Zmiany w tekście oznaczono kolorem niebieskim (`\rev{}` i środowisko `revised`, definicje w `main.tex`).
Oryginalne pliki przed zmianami: `original/`. Odpowiedź do recenzentów: `response_to_reviewers.txt`.

## Recenzent 1

| Nr | Czego dotyczy | Miejsce | Zakres zmian w LaTeX | Treść w odpowiedzi / braki |
|---|---|---|---|---|
| R1.1 | Zmysły jako detektory pierwszej linii, ograniczenia przy standaryzacji | Wstęp, akapit 1 | Nowe zdanie otwierające (Piana2004, KE2015PlanKontroli); dopisane ograniczenia przy decyzji o zgodności | Opis zmiany; brak braków |
| R1.2 | Wykrycie wady a jej opis i kwalifikacja, potrzeba panelu szkolonego | Wstęp (nowy akapit przed celem), Dyskusja 4.1 | Akapit: detekcja vs kompetencja (Piana2004, sipos2021panel); zdanie w 4.1 | Opis zmiany; brak braków |
| R1.3 | Co oznacza „analiza mikroskopowa”, czy wykonano analizę pyłkową | 2.1 | Doprecyzowano: analiza melisopalinologiczna, Lab1 i Lab2, 500 ziaren (Lab2); usunięto zdanie o analizach „przed badaniem” | Dane z ODER 23/2026 (`../wyniki`) |
| R1.4 | Przechowywanie, stan wizualny przy zakupie | 2.1, Ograniczenia | Akapit: stanu przy zakupie nie zapisano; stan w dniu oceny laboratoryjnej z raportów (barwa, krystalizacja, fermentacja) | Uzupełnione (5.12.2026): oryginalne opakowania, bez filtracji i podgrzewania, do laboratoriów w sterylnych pojemnikach plastikowych |
| R1.5 | Charakterystyka panelu: tabela, przeniesienie do metod | 3.1 → 2.2 | Podsekcję 3.1 przeniesiono do 2.2, dodano Tabelę 2 | Opis zmiany; liczby z dotychczasowego tekstu |

## Recenzent 2

| Nr | Czego dotyczy | Miejsce | Zakres zmian w LaTeX | Treść w odpowiedzi / braki |
|---|---|---|---|---|
| R2.1 | Czy laboratoria znały pochodzenie i producenta | 2.3, Ograniczenia | Etykieta: numer zlecenia + numer partii; brak informacji o producencie, marce, deklarowanym pochodzeniu; znany tylko płatnik. Lab1–Lab3 oceniały organoleptykę razem z własną analizą pyłkową (ocena nie była czysto organoleptyczna) | Potwierdzone przez autora i raporty |
| R2.2 | Różne definicje typowości | 2.3, Ograniczenia | Wyjaśnienie: porównania tylko na kategorii N („nietypowy dla miodu”); układ odniesienia (miód / pożytek) wpływa wyłącznie na T vs L | Argumentacja metodyczna |
| R2.3 | Korelacja zależna od P3 | 2.4, 3.3, koniec sekcji 3, abstrakt | Dokładny test permutacyjny: p = 0,076 (bez P3: 0,178; średni kod: 0,019); leave-one-out: ρ od 0,62 do 0,93, p < 0,05 w 3 z 7 podzbiorów; nowa interpretacja | Nowe obliczenia (skrypt w scratchpadzie, na kodzie `submission-en/code`) |
| R2.4 | Równe wagi laboratoriów, analiza bez Lab4 | 2.3, 2.4, 3.2, 3.3, 4, 4.3, 5, abstrakt | Uzasadnienie równych wag; analiza wrażliwości: κ 0,60 / 0,33; pełna zgodność 5/7 i 3/7; werdykt większości bez zmian; κ konsument–lab 0,13; AUC bez zmian | Nowe obliczenia |
| R2.5 | Subiektywność kodowania | 2.3, nowy Dodatek B, 4.3 | Uzasadnienie reguły „niższa z ocen” (dyrektywa: zapach LUB smak) i kodu L dla Lab4; reguły i kody cząstkowe w Tabeli A2; trzy warianty kodowania | **Do omówienia z autorem:** czy kodowanie sprawdzała dodatkowo ręcznie druga osoba (obecnie nie deklarujemy tego) |
| R2.6 | Dane fizykochemiczne i pyłkowe | 2.1 (Tabela 1), 4.2 | Tabela 1: przewodność (Lab1–3), pyłek (Lab1; Lab2), drożdże, pochodzenie botaniczne i geograficzne; rozbieżność przewodności Lab2 dla P6, P7; usunięto niepoparte danymi „wszystkie próbki spełniały wymagania” | Wilgotności, HMF, diastazy i cukrów nie oznaczano w zleceniach (napisano to wprost) |
| R2.7 | Za mocne wnioski | Abstrakt, 4.2, 4.3, 5 | Zawężenie wniosków do badanych warunków (7 partii, 4 laboratoria), wymóg potwierdzenia w badaniu międzylaboratoryjnym; złagodzone sformułowania | Opis zmian zdanie po zdaniu |

## Niejasności i braki danych

1. R1.4: uzupełnione przez autora.
2. R2.5: decyzja autora, czy deklarować dodatkową ręczną weryfikację kodowania (wymaga jej faktycznego wykonania).
3. Przewodność P6 i P7 w Lab2 (0,84 i 0,76 mS/cm) wobec 0,07–0,11 mS/cm w Lab1 i Lab3: rozbieżność potwierdzona w oryginalnych raportach, przyczyny nie da się ustalić z dokumentacji.
4. `out.tex` poprawiono ręcznie w tej kopii; przy ponownym uruchomieniu `code/app.py` zmiany trzeba przenieść do `code/template.latex`, a nowe liczby (bez Lab4, test dokładny) do kodu.
