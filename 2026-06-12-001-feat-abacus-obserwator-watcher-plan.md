---
title: "feat: Abacus Obserwator — lokalny watcher folderów z mostem do narzędzi webowych"
type: feat
status: active
date: 2026-06-12
origin: docs/dev-brainstorms/2026-06-12-abacus-obserwator-requirements.md
---

# feat: Abacus Obserwator — lokalny watcher folderów z mostem do narzędzi webowych

## Przegląd

Nowy projekt `abacus-obserwator`: aplikacja Python działająca w tle na komputerze biurowym (tray, autostart), która monitoruje skonfigurowane foldery, paruje pliki eksportowane z Enova w komplety (typ + okres z nazwy pliku), wysyła komplety do Supabase Storage i tworzy zadania w tabeli `obserwator_jobs`. Istniejący weryfikator rejestrów VAT (Streamlit) zostaje rozszerzony o listę zadań i pobieranie plików z Supabase zamiast ręcznego uploadu.

## Ujęcie problemu

Enova eksportuje pliki do folderów lokalnych, ale narzędzia webowe Abacus ich nie widzą — pliki trzeba ręcznie zbierać i wgrywać (zob. źródło: docs/dev-brainstorms/2026-06-12-abacus-obserwator-requirements.md).

## Śledzenie wymagań

- R1. Tray + autostart + powiadomienia → Unit 4
- R2. Konfiguracja reguł (folder + komplet + narzędzie) → Unit 2
- R3. Parowanie po nazwach (typ + okres), firma = folder → Unit 2
- R4. Upload do Supabase Storage + rekord zadania → Unit 3
- R5. Przenoszenie do `wyslane/`, idempotencja → Unit 3
- R6. Lista zadań i weryfikacja on-demand w istniejącym weryfikatorze → Unit 5
- R7. Stan "oczekuje" dla niekompletnych zestawów → Unit 2 i 4
- R8. Wykrywanie "plik gotowy" → Unit 2

## Granice scope'u

Przeniesione ze źródła: 1-2 foldery testowe (bez auto-wykrywania 200 podfolderów, ale konfiguracja na to gotowa); bez workera w chmurze; parowanie wyłącznie po nazwach; jedno narzędzie docelowe; bez instalatora .exe.

## Kontekst i research

### Relevantny kod i wzorce

- Wzorzec Streamlit + Supabase + auth przez `st.secrets` — jak w `generator-masowych-pism` (Steps 1–2).
- Wzorzec produktowy UX: SaldeoPULPIT (tray, autostart, powiadomienie po wysyłce, plik `.lock` w folderze).
- Istniejący weryfikator rejestrów VAT — kod do zlokalizowania na początku Unit 5 (repo do wskazania przez Marcina przy implementacji).

### Referencje zewnętrzne

- Biblioteki: `pystray` + `Pillow` (ikona tray), `plyer` lub `win10toast` (powiadomienia Windows), `supabase-py` (Storage + Postgres), `PyYAML`, wbudowane `sqlite3`.

## Kluczowe decyzje techniczne

- **Skan cykliczny (co 30 s) zamiast watchdog/eventów**: foldery mogą leżeć na dysku sieciowym, gdzie eventy systemowe bywają zawodne; pętla skanująca jest trywialna w debugowaniu i naturalnie obsługuje "skan zaległości przy starcie" oraz wykrywanie stabilności rozmiaru. Rozstrzyga pytanie odroczone ze źródła.
- **"Plik gotowy" = ten sam rozmiar i mtime w dwóch kolejnych skanach**: nie wymaga blokowania pliku, działa niezależnie od tego, jak Enova zapisuje. Rozstrzyga pytanie odroczone ze źródła.
- **Konfiguracja w `config.yaml`**: lista reguł; każda reguła ma `folder`, `narzedzie`, `firma_id`, listę `wymagane_pliki` (każdy: `typ`, `regex` nazwy z grupą nazwaną `okres`). Dodanie firmy = dodanie wpisu, bez zmiany kodu (kryterium sukcesu). Sekrety Supabase w osobnym `.env`, nie w yaml.
- **Lokalny SQLite (`state.db`) jako rejestr przetworzonych plików**: druga linia obrony obok przenoszenia do `wyslane/` — chroni przed podwójną wysyłką, gdy przeniesienie się nie powiedzie (np. plik otwarty w Excelu). Tabela: hash + ścieżka + timestamp + job_id.
- **Plik `.lock` w monitorowanym folderze** (PID + hostname): blokada przed drugą instancją, usuwany przy czystym zamknięciu, przejmowany po sprawdzeniu żywotności PID. Przejęte ze wzorca SaldeoPULPIT.
- **Tabela `obserwator_jobs` w istniejącym projekcie Supabase** (nie nowy projekt): weryfikator już tam ma dostęp; prefiks `obserwator_` unika kolizji nazw z innymi narzędziami Abacus.
- **Timeout kompletu — tylko sygnalizacja**: po 24 h niekompletny zestaw oznaczany w trayu jako "zaległy" (tooltip + powiadomienie), bez wysyłki częściowej. Zgodnie z domyślną decyzją ze źródła.

## Otwarte pytania

### Rozwiązane podczas planowania

- Watchdog vs skan: skan cykliczny (wyżej).
- Mechanizm "plik gotowy": stabilność rozmiaru/mtime (wyżej).
- `.lock`: przejęty (wyżej).
- Timeout kompletu: sygnalizacja bez wysyłki (wyżej).

### Odroczone do implementacji

- Dokładne regexy nazw eksportów Enova — wymagają przykładowych prawdziwych nazw plików; Unit 2 startuje od nazw dostarczonych przez Marcina.
- Lokalizacja i struktura kodu istniejącego weryfikatora rejestrów VAT — Unit 5 zaczyna od jego inspekcji.
- Czy `service_role` key czy `anon` + RLS dla watchera — do rozstrzygnięcia po przejrzeniu konfiguracji istniejącego projektu Supabase (bezpieczniejszy wariant: dedykowany klucz z politykami INSERT-only na `obserwator_jobs` i write-only na bucket).

## Implementation Units

- [ ] **Unit 1: Fundament Supabase — tabela zadań i bucket**

**Cel:** Miejsce docelowe dla plików i zadań, z którego korzysta watcher (zapis) i weryfikator (odczyt).

**Wymagania:** R4, R6

**Zależności:** Brak

**Pliki:**
- Stwórz: `supabase/migrations/001_obserwator_jobs.sql`
- Stwórz: `docs/supabase-setup.md` (instrukcja klikana w panelu Supabase — bez CLI, zgodnie z preferencją pracy przez interfejsy webowe)

**Podejście:**
- Tabela `obserwator_jobs`: `id uuid pk`, `firma_id text`, `okres text`, `narzedzie text`, `pliki jsonb` (lista: typ, ścieżka w storage, oryginalna nazwa), `status text` (`nowe` / `w_trakcie` / `zakonczone` / `blad`), `created_at`, `processed_at`, `wynik jsonb null`.
- Bucket `obserwator-pliki`, prywatny; ścieżki `{firma_id}/{okres}/{nazwa_pliku}`.
- Polityki: watcher może INSERT do tabeli i upload do bucketa; weryfikator czyta i aktualizuje status/wynik.

**Scenariusze testowe:**
- INSERT zadania z dwoma plikami w `pliki` jsonb przechodzi i jest widoczny w panelu.
- Upload pliku pod ścieżkę `ABC/2026-05/rejestr.xml` i pobranie go signed URL-em działa.

**Weryfikacja:** Ręcznie utworzone zadanie + plik w buckecie widoczne z poziomu SQL editora i Storage w panelu Supabase.

- [ ] **Unit 2: Silnik skanowania i parowania (rdzeń watchera, bez wysyłki)**

**Cel:** Czysta, testowalna logika: skan folderu → klasyfikacja plików wg reguł → wykrycie kompletu za ten sam okres → zgłoszenie kompletu do dalszego przetworzenia.

**Wymagania:** R2, R3, R7, R8

**Zależności:** Brak (równolegle z Unit 1)

**Pliki:**
- Stwórz: `obserwator/config.py` (model reguł, walidacja `config.yaml` przy starcie — czytelny błąd po polsku, która reguła i co jest źle)
- Stwórz: `obserwator/scanner.py` (skan folderu, stabilność rozmiaru/mtime między skanami)
- Stwórz: `obserwator/matcher.py` (regex → typ + okres; grupowanie po okresie; ocena kompletności)
- Stwórz: `obserwator/state.py` (SQLite: przetworzone pliki, oczekujące zestawy, znacznik czasu pierwszego pliku zestawu dla timeoutu 24 h)
- Stwórz: `config.example.yaml`
- Test: `tests/test_matcher.py`, `tests/test_scanner.py`

**Podejście:**
- Matcher przyjmuje listę nazw plików + regułę, zwraca: komplety (lista plików per okres), zestawy niekompletne (status "oczekuje"), pliki niepasujące do żadnego wzorca (ignorowane, logowane raz).
- Scanner trzyma w pamięci wynik poprzedniego skanu; plik "gotowy" dopiero gdy rozmiar i mtime niezmienione względem poprzedniego przebiegu.
- Plik już zarejestrowany w SQLite jako wysłany → pomijany nawet jeśli fizycznie wciąż w folderze.

**Notatka wykonawcza:** Matcher implementować test-first — to serce logiki i jedyne miejsce, gdzie błąd daje fałszywe pary.

**Scenariusze testowe:**
- Rejestr 2026-05 + dokumenty 2026-05 → jeden komplet.
- Rejestr 2026-05 + dokumenty 2026-04 → zero kompletów, dwa zestawy "oczekuje".
- Dwa komplety za różne okresy w jednym folderze naraz → dwa niezależne komplety.
- Plik rosnący między skanami → niegotowy, nie wchodzi do parowania.
- Plik o nazwie niepasującej do regexów → zignorowany, bez crasha.
- Duplikat (ten sam plik drugi raz, już w SQLite) → pominięty.

**Weryfikacja:** `pytest` zielony; uruchomienie silnika na folderze testowym z podrzuconymi plikami loguje poprawne komplety bez wysyłania czegokolwiek.

- [ ] **Unit 3: Dostarczanie — upload, zadanie, archiwizacja**

**Cel:** Komplet z Unit 2 trafia do Supabase (pliki + rekord `obserwator_jobs`), a lokalne pliki do `wyslane/`; operacja atomowa z perspektywy idempotencji.

**Wymagania:** R4, R5

**Zależności:** Unit 1, Unit 2

**Pliki:**
- Stwórz: `obserwator/uploader.py`
- Modyfikuj: `obserwator/state.py` (zapis job_id przy plikach)
- Test: `tests/test_uploader.py` (z mockiem klienta Supabase)

**Podejście:**
- Kolejność: upload wszystkich plików → INSERT zadania → zapis w SQLite → przeniesienie do `wyslane/`. Jeśli INSERT padnie po uploadzie, osierocone pliki w buckecie są nieszkodliwe (sprzątanie poza scope MVP); jeśli przeniesienie padnie, SQLite chroni przed ponowną wysyłką.
- Błędy sieci: retry z backoffem (3 próby), potem zestaw wraca do stanu "oczekuje" i próba w kolejnym cyklu skanu.

**Scenariusze testowe:**
- Szczęśliwa ścieżka: 2 pliki w buckecie, 1 rekord zadania, pliki w `wyslane/`, wpisy w SQLite.
- Padnięty upload drugiego pliku → brak rekordu zadania, zestaw pozostaje "oczekuje", kolejny cykl ponawia.
- Plik niemożliwy do przeniesienia (zablokowany) → zadanie istnieje, SQLite blokuje ponowną wysyłkę, ostrzeżenie w logu.

**Weryfikacja:** Podrzucenie kompletu do folderu testowego kończy się zadaniem `nowe` w Supabase i pustym folderem (poza `wyslane/`).

- [ ] **Unit 4: Aplikacja tray — pętla, UX, autostart, lock**

**Cel:** Opakowanie silnika w program "jak SaldeoPULPIT": ikona w zasobniku ze statusem, powiadomienia, autostart, `.lock`.

**Wymagania:** R1, R7 (widoczność "oczekuje"/"zaległe")

**Zależności:** Unit 2, Unit 3

**Pliki:**
- Stwórz: `obserwator/app.py` (pętla główna: skan co 30 s, orkiestracja scanner → matcher → uploader)
- Stwórz: `obserwator/tray.py` (pystray: ikona zielona/żółta/czerwona, menu: status, otwórz log, zamknij)
- Stwórz: `obserwator/lockfile.py`
- Stwórz: `docs/instalacja.md` (krok po kroku: Python, `pip install`, skrót w shell:startup — bez zakładania znajomości CLI ponad kopiuj-wklej)
- Test: `tests/test_lockfile.py`

**Podejście:**
- Stany ikony: zielona = działa; żółta = są zestawy "oczekuje"; czerwona = błąd konfiguracji/połączenia lub zestaw zaległy >24 h.
- Powiadomienie systemowe po każdej wysyłce ("Wysłano komplet: ABC, 2026-05 → Weryfikator VAT") — wzorzec Saldeo.
- Logi do pliku `obserwator.log` z rotacją.

**Scenariusze testowe:**
- Druga instancja na tym samym folderze → odmowa startu z komunikatem.
- `.lock` po crashu (martwy PID) → przejęcie przy starcie.
- Zestaw niekompletny >24 h → ikona czerwona + powiadomienie raz (nie co cykl).

**Weryfikacja:** Watcher uruchamia się po restarcie komputera, ikona widoczna, podrzucony komplet kończy się powiadomieniem i zadaniem w Supabase bez żadnej interakcji.

- [ ] **Unit 5: Integracja z istniejącym weryfikatorem rejestrów VAT**

**Cel:** Weryfikator pokazuje listę zadań `nowe`, a otwarcie zadania pobiera pliki z bucketa i uruchamia istniejącą logikę weryfikacji on-demand.

**Wymagania:** R6

**Zależności:** Unit 1 (+ Unit 3 dla realnych danych)

**Pliki:**
- Modyfikuj: pliki istniejącej apki weryfikatora — konkretne ścieżki do ustalenia po inspekcji jej repo na starcie unitu
- Stwórz (w repo weryfikatora): moduł `jobs.py` (odczyt `obserwator_jobs`, pobranie plików, aktualizacja statusu)
- Test (w repo weryfikatora): test integracji `jobs.py` z mockiem Supabase

**Podejście:**
- Nowa sekcja/zakładka "Zadania z Obserwatora": tabela zadań `nowe` (firma, okres, data), przycisk "Weryfikuj".
- Kliknięcie: status → `w_trakcie`, pobranie plików do tymczasowych ścieżek, wywołanie istniejącej funkcji weryfikującej tymi samymi argumentami co przy ręcznym uploadzie (zero zmian w logice weryfikacji), status → `zakonczone` + zapis podsumowania w `wynik`.
- Ręczny upload pozostaje bez zmian, równolegle.

**Scenariusze testowe:**
- Zadanie `nowe` widoczne na liście; po weryfikacji znika z listy i ma `wynik`.
- Błąd w trakcie weryfikacji → status `blad` z komunikatem, zadanie nie ginie.
- Brak zadań → czytelna pusta lista, nie wyjątek.

**Weryfikacja:** Pełna ścieżka end-to-end: eksport z Enova do folderu → powiadomienie watchera → zadanie w apce → klik → raport weryfikacji na ekranie, bez ręcznego dotykania plików (kryterium sukcesu ze źródła).

## Wpływ systemowy

- **Graf interakcji:** Watcher pisze tylko do `obserwator_jobs` i bucketa; weryfikator czyta/aktualizuje. Brak wpływu na inne narzędzia Abacus (prefiks `obserwator_`).
- **Propagacja błędów:** Sieć/Supabase niedostępne → zestawy czekają lokalnie, czerwona ikona; nic nie ginie, bo pliki zostają w folderze do skutku.
- **Ryzyka cyklu życia stanu:** Częściowy upload (mitigacja: kolejność operacji + SQLite, Unit 3); rozjazd `wyslane/` vs SQLite przy ręcznym grzebaniu w folderach — udokumentować w `docs/instalacja.md`, że `wyslane/` należy do aplikacji.
- **Pokrycie integracyjne:** Scenariusz end-to-end z Unit 5 jest jedynym testem całej ścieżki — wykonywany ręcznie na pilocie 1-2 folderów.

## Ryzyka i zależności

- Faktyczne nazwy eksportów Enova mogą się różnić od założeń — regexy w configu (nie w kodzie) ograniczają koszt korekty.
- Komputer z watcherem wyłączony podczas eksportu Enova → mitygacja wbudowana: skan przy starcie podejmuje zaległości.
- Dostęp watchera do Supabase z klucza na komputerze biurowym — wybrać klucz o minimalnych uprawnieniach (pytanie odroczone).

## Źródła i referencje

- **Dokument źródłowy:** docs/dev-brainstorms/2026-06-12-abacus-obserwator-requirements.md
- Wzorzec produktowy: SaldeoPULPIT (opis producenta)
- Powiązany kod: repo istniejącego weryfikatora rejestrów VAT (do wskazania), `generator-masowych-pism` (wzorzec Streamlit+Supabase)
