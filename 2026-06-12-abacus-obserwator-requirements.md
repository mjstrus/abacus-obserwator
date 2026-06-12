---
date: 2026-06-12
topic: abacus-obserwator-orkiestrator-plikow
---

# Abacus Obserwator — orkiestrator zdarzeń plikowych

## Problem

Narzędzia Abacus (np. weryfikator rejestrów VAT) wymagają ręcznego zebrania i wgrania plików. Enova potrafi sama eksportować pliki do folderów na dysku biurowym, ale nikt ich automatycznie nie podejmuje. Potrzebny jest lokalny "watcher" (wzorzec: SaldeoPULPIT), który obserwuje wskazane foldery, wykrywa skompletowanie zestawu plików i przekazuje je właściwemu narzędziu webowemu, gdzie człowiek ogląda wynik.

## Wymagania

- R1. Lokalna aplikacja desktopowa (Windows) działająca w tle: autostart, ikona w zasobniku systemowym, powiadomienia systemowe o wysłanych kompletach (wzorzec UX: SaldeoPULPIT).
- R2. Konfiguracja reguł: reguła = monitorowany folder + definicja kompletu (lista wymaganych plików wg wzorca nazwy i rozszerzenia) + narzędzie docelowe. MVP: 1-2 reguły dla folderów testowych.
- R3. Parowanie plików w komplet na podstawie nazwy pliku: typ pliku i okres odczytywane z przewidywalnych nazw eksportów Enova. Firma identyfikowana przez folder. Pliki z różnych okresów nie mogą zostać sparowane.
- R4. Po skompletowaniu: upload plików do Supabase Storage + utworzenie rekordu zadania (firma, okres, ścieżki plików, narzędzie, status, timestamp).
- R5. Pliki po wysłaniu przenoszone lokalnie do podfolderu `wyslane/` (idempotencja — brak podwójnego przetwarzania).
- R6. Narzędzie docelowe (pierwszy konsument: weryfikator rejestrów VAT, Streamlit) pokazuje listę nowych zadań; weryfikacja wykonuje się przy otwarciu zadania przez użytkownika; wynik oglądany w apce.
- R7. Plik niekompletny (czeka na parę) jest widoczny w stanie "oczekuje" — watcher nie wysyła nic, dopóki komplet nie jest pełny.
- R8. Watcher czeka, aż plik jest w pełni zapisany (Enova może pisać plik chwilę) — brak wysyłki plików w trakcie zapisu.

## Kryteria sukcesu

- Eksport rejestru VAT + XML dokumentów z Enova do folderu firmy ABC kończy się — bez żadnego kliknięcia — zadaniem widocznym w weryfikatorze, z poprawnie sparowanymi plikami za ten sam okres.
- Brak fałszywych par (różne okresy) i brak podwójnego przetworzenia tego samego pliku.
- Dodanie kolejnego folderu/firmy to edycja konfiguracji, nie zmiana kodu.

## Granice scope'u

- MVP: 1-2 foldery testowe; bez automatycznego wykrywania podfolderów 200 firm (ale architektura konfiguracji nie może tego blokować — model "folder-matka" jako kierunek docelowy).
- Bez workera w chmurze liczącego weryfikację w tle — weryfikacja on-demand w Streamlit.
- Bez czytania zawartości plików do parowania — wyłącznie nazwy (Enova daje przewidywalne nazwy).
- Jedno narzędzie docelowe na start (weryfikator rejestrów VAT); router do wielu narzędzi przewidziany w modelu reguł, nie w MVP UI.
- Bez instalatora .exe na MVP — wystarczy uruchamialny skrypt/pakiet Python na jednym komputerze biurowym.

## Kluczowe decyzje

- Watcher lokalny, narzędzia w chmurze, Supabase Storage + tabela `jobs` jako most: foldery są na dysku biurowym, a Streamlit Cloud nie widzi lokalnych dysków.
- Wynik oglądany przez człowieka w apce (nie pełna automatyzacja) — decyzja użytkownika.
- Parowanie po nazwach plików — nazwy z Enova są przewidywalne (typ + okres).
- Wzorzec produktowy i UX: SaldeoPULPIT (tray, autostart, powiadomienia, folder dedykowany).

## Zależności / Założenia

- Enova faktycznie eksportuje pliki automatycznie do wskazanych folderów (poza scope tego narzędzia — konfiguracja po stronie Enova).
- Komputer z watcherem jest włączony, gdy Enova eksportuje (lub watcher przy starcie skanuje zaległości — patrz pytanie odroczone).
- Istniejący/planowany weryfikator rejestrów VAT przyjmie wejście z Supabase zamiast ręcznego uploadu.

## Otwarte pytania

### Do rozwiązania przed planowaniem
- (brak)

### Odroczone do planowania
- [Dotyczy R3][Wymaga researchu] Dokładne wzorce nazw eksportów Enova (rejestr VAT, XML dokumentów) — przykładowe nazwy do zdefiniowania regexów.
- [Dotyczy R8][Techniczne] Mechanizm "plik gotowy": stabilny rozmiar przez N sekund vs. blokada pliku — do wyboru przy implementacji.
- [Dotyczy R1][Techniczne] Watchdog (event-driven) vs. skan co N minut; skan zaległości przy starcie watchera.
- [Dotyczy R1][Techniczne] Plik `.lock` w monitorowanym folderze (wzorzec SaldeoPULPIT) — ochrona przed dwiema instancjami watchera na tym samym folderze i sygnał "watcher aktywny". Tani, warto przejąć.
- [Dotyczy R7][Techniczne] Timeout kompletu — co gdy drugi plik nie pojawia się np. przez 24h (alert? wysyłka częściowa? nic?). Decyzja przy planowaniu, domyślnie: tylko status "oczekuje" widoczny w trayu.

## Następne kroki
→ /dev-plan do planowania technicznego implementacji
