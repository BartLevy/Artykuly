# Notatki – scalenie z częścią prawną (6.12.2026)

Kopie stanu sprzed scalenia: `tresc_przed_merge.tex`, `main_przed_merge.tex`,
`bibliografia_przed_merge.bib`.

## 1. Pytania do Magdy usunięte z tekstu (dosłownie)

| # | Miejsce w starym tresc.tex | Treść | Status po scaleniu |
|---|---|---|---|
| 1 | Pomysł na artykuł | Magda: w pierwszej chwili chciałem wprowadzić definicję „odpowiednich środków technicznych i organizacyjnych”, która pojawia się w RODO. Ale faktycznie przy obowiązku usunięcia danych, to za mało. Brytyjczycy w swojej ustawie mają definicję „put beyond use” (wyłączenie z użycia), w praktyczny sposób określa co zrobić z danymi, których nie możemy usunąć. | Rozwiązane przez Magdę (M3): „beyond use” to **wytyczne ICO na gruncie UK GDPR, nie ustawa**; pojęcie nie jest zdefiniowane w RODO i ma znaczenie tylko prawnoporównawcze. |
| 2 | M1 | Magda: wyjaśniłem czytelnikom. | Nie wymaga działania. |
| 3 | Porównania skuteczności metod | Magda: to już pewna forma podsumowania, może dodamy do tabeli odpowiedzi. Musimy to przedyskutować. | **Otwarte.** Tabela kryteriów została, pod nią dodano akapit z oceną metod. Tabela z odpowiedziami dla M1–M5 nadal do decyzji. |
| 4 | jw. | Magda: usuwamy z artykułu ten punkt? Może być trudny dla osób nietechnicznych. | **Otwarte.** Sekcja na razie została (sekcja 6). |
| 5 | Pytania szczegółowe / Prawo | Magda: czy rozważania w tym kierunku mają sens? | Rozwiązane: pyt. 1 → sekcja 5 (anonimizacja, usunięcie kryptograficzne); pyt. 2 → 2.2 (dodany akapit pomostowy); pyt. 3 → sekcja 3 (WORM, art. 25). Sekcja „Pytania szczegółowe” usunięta. |
| 6 | Pytania szczegółowe / IT | Magda: wiemy, że praktycznie się nie da. | Sekcja usunięta. |
| 7 | IT pyt. 1 (odnalezienie danych w kopiach) | Magda: wstępnie odpowiedziane przy metodach. | Odpowiedź w M1/M2. |
| 8 | IT pyt. 2 (powrót danych po odtworzeniu) | Magda: wstępnie odpowiedziane przy metodach. | Odpowiedź w M3 (procedura odtwarzania, tekst Magdy). |
| 9 | IT pyt. 3 (granularność kluczy, KMS/HSM) | Magda: nie wiem czy to ma sens tu opisywać. Chodzi o to, że jeśli klucz będzie dla osoby, to kasując dane usunę wszystko co dotyczy osoby. Jeśli klucz będzie na umowę, to usunę dane umów. Nie mogę mieć kluczy łączonych. To problem logiczny. | Rozwiązane (runda 2): w M4 dopisano akapit – metoda wymaga możliwie najbardziej złożonej struktury kluczy (osoba × kategoria danych × okres retencji). |
| 10 | IT pyt. 4 (usuwanie danych z wytrenowanego modelu) | Magda: zrobię z tego podrozdział lub dodamy rozdział dyskusja. | **Otwarte – wrócimy.** Znaczniki `% TODO (AI)` w tresc.tex: po M5 (podrozdział) albo przed Wnioskami (sekcja „Dyskusja”). |
| 11 | Uwaga o kryptografii kwantowej | Magda: szyfrowanie RSA oparte jest na liczbach pierwszych, teoretycznie algorytm Shore dla komputerów kwantowych liczy liczby pierwsze z prędkością wykładniczą, a nie liniową. | Usunięte. Uwaga: ujęcie było nieprecyzyjne. Algorytm Shora **faktoryzuje** liczby (rozkłada je na czynniki pierwsze) w czasie wielomianowym, co daje wykładnicze przyspieszenie względem znanych algorytmów klasycznych. Treść merytoryczna jest w 5.4. |

Pozostałe pytania z dawnej sekcji „Styk prawa i IT”:
- „Jakie dowody powinien przedstawić administrator?” – częściowo (retencja, rozliczalność, rejestr żądań); osobnego fragmentu brak. **Otwarte.**
- „Obecny stan techniki czy przyszłe zagrożenia?” – omówione w 5.4 (motyw 26 RODO: „rozwój technologii”).

## 2. Nowa struktura

1. Wprowadzenie (dawne: Pomysł, Obowiązki, Pytanie badawcze, Hipotezy, Metody badawcze + teza Magdy)
2. Ramy prawne (Magda §1–4)
3. Nośniki WORM (Magda §5)
4. Techniczne metody M1–M5 (M3 + Magda §6, M4 + część §7)
5. Anonimizacja i trwałość usuwania kryptograficznego (Magda §7 + dawna „Uwaga o kryptografii kwantowej”)
6. Porównanie metod (tabela kryteriów + nowy akapit)
7. ~~Studium przypadku~~ – usunięte w rundzie 2
8. Wnioski (Magda §8 + dawny „Oczekiwany wkład”)

Usunięte sekcje: Pytania szczegółowe, Konspekt (zrealizowany strukturą powyżej).

## 3. Drobne poprawki NIEoznaczone na niebiesko

- usunięty fragment z literówką „…i odpowiedzieć na pyatnie, ,,Która metoda…''” (pytanie jest teraz w cytacie zaraz pod nim);
- brakująca kropka i spacje przed `\cite` (np. M1: „RODO)~\cite{rodo2016}.”), `\cite{a}\cite{b}` → `\cite{a}, \cite{b}`;
- „usunięcie” w M4: cudzysłowy ujednolicone do `,,…''`;
- studium przypadku: „backupie KMS” → „backupie KMS;”;
- lista „Wkład” w Wnioskach: małe litery i średniki;
- przypisy Magdy zamienione na `\cite[postnote]{…}`; w bibliografii przybyło 14 pozycji;
- `\DeclareBibliographyAlias{legislation}{misc}` w main.tex – wcześniej biber zgłaszał „No driver for 'legislation'” i akty prawne nie drukowały się poprawnie;
- ICO: zaktualizowany URL w .bib (wg Magdy), usunięty z niego dopisek `?utm_source=chatgpt.com`.

## 4. Do sprawdzenia / decyzji

- **Źródła Magdy do weryfikacji**: wytyczne EROD 02/2026 (anonimizacja, wersja do konsultacji), 02/2025 v2.0 (blockchain, „wersja ostateczna 7.07.2026”), Biuletyn UODO nr 11/2025, Datatilsynet (strony i daty). Dopisek `utm_source=chatgpt.com` w jednym linku sugeruje, że część odnośników pochodzi z ChatGPT – warto otworzyć każdy URL i sprawdzić numery punktów.
- **Weitzenboeck 2022**: w docx „J. Weitzenboeck i in.”; w .bib wpisano E. M. Weitzenboeck, P. Lison, M. Cyndecka, M. Langford – do potwierdzenia.
- Niespójność w docx: raport EROD raz „z 2026 r.”, raz „z 2025 r.” → ujednolicone na „raport z 2026 r. z akcji CEF 2025”.
- Akapity o raporcie EROD z §3 i §5 docx były prawie identyczne → scalone w 2.3; w sekcji 3 zostało jedno zdanie odsyłające.
- Nadal częściowe powtórzenia o raporcie EROD: Wprowadzenie, 2.3, M2 („Raport EROD przypomina…”), M3. Do przeczytania i ewentualnego skrócenia.
- ~~Sześć vs siedem kryteriów~~ – runda 2: we wprowadzeniu „różne kryteria”, bez liczenia, dodana trwałość w czasie.
- H3 („M4 najlepszym rozwiązaniem dla WORM”) – dodano warunek identyfikowalności; rozważyć złagodzenie „najlepszym”.
- ~~Studium przypadku, „test wyboru metody”~~ – usunięte w rundzie 2 (tekst, abstrakt, lista wkładu).
- NIST SP 800-57 (zarządzanie kluczami) – wspomniany w metodach badawczych, brak w .bib.
- Abstract EN – przetłumaczony w rundzie 2 (na niebiesko), do przeczytania przez autorów.
- Tytuł: Magda miała podtytuł „Kopie zapasowe, retencja, anonimizacja i granice obowiązku usunięcia danych” – niewykorzystany.

## 5. Powtórzenia o raporcie EROD (CEF 2025) – wprowadzone w rundzie 3 (numery linii sprzed zmiany)

Zasada: raport opisujemy raz w części prawnej (2.3 – integralność kopii, 2.4 – retencja),
we wstępie zostaje tylko motywacja, a w metodach tylko to, co techniczne, z odesłaniem.

| Miejsce (tresc.tex) | Treść | Propozycja |
|---|---|---|
| Wprowadzenie, l. 44–51 | wyniki akcji: połowa organów, brak procedur, rotacja, wyłączanie kopii | **zostawić** (motywacja) |
| Wprowadzenie, l. 56–58 | potrzeba wytycznych „bez zbędnej zwłoki” | **zostawić**, a usunąć to samo zdanie z 2.3 (l. 272–274) |
| Wprowadzenie, l. 93–94 | EROD zaleca weryfikację i wykazanie usunięcia | zostawić (nie powtarza się) |
| 2.3, l. 263–280 | integralność kopii, rejestr żądań, ponowne przywrócenie danych | **miejsce główne** – zostawić (bez zdania z l. 272–274) |
| 2.4, l. 327–331 | cykliczne nadpisywanie, brak precyzyjnego okresu retencji | zostawić |
| 3, l. 422–426 | odesłanie do raportu | zostawić |
| M1, l. 471–477 | nie wiedzą, gdzie są dane; systemy legacy, chmura | zostawić (unikalne) |
| M2, l. 515–518 | „Raport EROD przypomina, że kopie chronią integralność… może być niewskazane” | **skrócić** do: „Jak wskazano w części 2, ze względu na integralność kopii modyfikowanie jej może być niewskazane.” Resztę akapitu (zachowanie kopii jako całości, losowe ciągi znaków, ponowna weryfikacja) zostawić |
| M3, l. 540–542 | „EROD odnotowuje, że modyfikowanie kopii nie zawsze jest wskazane…” | **usunąć**, zastąpić odesłaniem „(zob. część 2)” |
| M3, l. 570–574 | „EROD odnotowała, że praktyki są niejednolite, a brak okresów retencji…” | **usunąć** zdanie (powtarza 2.4) |
| M3, l. 595–597 | brak procedur i przeszkolonego personelu | zostawić (krótkie, techniczno-organizacyjne) |

## 6. Runda 4 – przejście na przypisy (\footcite)

- Wszystkie `\cite` → `\footcite`; sąsiednie cytowania połączone w jeden przypis `\footcites` (51 przypisów: 40 pojedynczych, 11 łączonych).
- Styl biblatex przeniesiony 1:1 z rozdziału `../umk/rozdzial.tex` (`verbose-trad2`, wzór Wydawnictwa UMK: pełny opis → „Tamże” / „dz. cyt.”; akty prawne przy kolejnym powołaniu skrótem, np. „RODO”; bibliografia alfabetyczna, bez numerów). Usunięty alias `legislation→misc` (styl ma własny sterownik).
- Wyroki TSUE (Digi, Breyer) przeniesione do typu `@legislation` (tytuł prosto, kolejne powołanie: „wyrok TSUE w sprawie C-77/21 (Digi)”).
- Dodane `shorttitle` dla 12 pozycji (krótsze „dz. cyt.”).
- `narzedzia/tex2json.py`: dodana obsługa `\footcites` (eksport do docx).

## 7. Runda 5 – rozwinięcia skrótów (tylko tekst główny; abstrakty i noty bez zmian)

- RODO (Wprowadzenie, 1. akapit), NIST, NIS2 i DORA (akapit o metodzie badawczej; w 2.3 zostały same skróty, przypisy przeniesione do pierwszego użycia), ICO (pełna nazwa w M1, w M3 sam skrót), UK GDPR („brytyjskiej wersji RODO”).
- Przed hipotezami dodane objaśnienie symboli M1–M5.
- DEK (ang. data encryption key), AES-256 (Advanced Encryption Standard), RSA (Rivest, Shamir, Adleman).
- PESEL – bez rozwinięcia (decyzja autora).
- Bibliografia: „European Data Protection Board” → „Europejska Rada Ochrony Danych” (autor/instytucja, 6 miejsc; tytuły angielskich dokumentów bez zmian).
- Do rozważenia: abstrakty PL/EN nadal bez rozwinięć RODO/GDPR, NIS2, DORA.
