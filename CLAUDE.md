# CLAUDE.md

Repozytorium `noghosting-index` (organizacja GitHub `noghosting`, licencja MIT, **repo publiczne**).
Klocki dla job boardów do badania ghostingu kandydatów: jak często i na którym etapie rekrutacji
kandydaci zostają bez odpowiedzi.

**Źródło prawdy to [SPEC.md](SPEC.md).** Kod, wektory testowe, schemat i szablony mają być z nim
zgodne. Gdy kod i SPEC się rozjeżdżają, nie zmieniaj metodologii po cichu: wskaż rozbieżność
i zaproponuj poprawkę SPEC albo kodu.

## Model i podział odpowiedzialności (decyzje podjęte)

Te decyzje są ustalone. Nie podważaj ich bez konkretnego powodu; jeśli taki widzisz, powiedz
o nim wprost zamiast zmieniać podejście.

- **Model „jak Firebase/FirebaseUI”:** dostarczamy klocki (logika, hooki, przykłady UI). Job board
  sam implementuje i spina całość: baza, auth, RLS, wysyłka wiadomości.
- **Portal jest administratorem danych.** NoGhosting nie bierze odpowiedzialności za przepływ
  danych. Kod biblioteczny nie robi I/O, nie wysyła niczego i nie zakłada konkretnej bazy.
- **Do NoGhosting trafia wyłącznie zagregowany raport JSON** (na start plik, bez endpointu).
  Indeks NoGhosting powstaje z raportów portali.
- **Publikacja tylko jako zjawisko ogólne**, bez wskazywania firm. Wyróżnienia firm (lista
  pozytywna) są odłożone na później (SPEC, sekcja 15). Nie implementuj ich.
- **Zegar 14/30 dni zeruje się przy KAŻDEJ informacji od firmy o procesie** (także „decyzja
  w przyszłym tygodniu”), nie tylko przy zmianie etapu.
- **Etap śledzimy osobno** (`applied` / `in_process` / `final`) do oceny wagi: ghosting na etapie
  `final` jest najcięższy, po CV (`applied`) najlżejszy.
- **Raport:** wyniki osobno dla każdego etapu + jeden wskaźnik łączny z jawnymi wagami.
- **Kategorie:** portale mapują swoje kategorie ofert na listy kanoniczne. Wymiary poza etapem
  są opcjonalne.
- Stałe metodologii (14 / 30 dni, limit pytań, próg anonimizacji 20) są w SPEC; nie wolno ich
  parametryzować w sposób, który pozwoliłby portalowi zmienić je w raporcie do Indeksu.

## Pierwszy partner

Agregator ofert pracy, stack: React + TypeScript + Supabase (Edge Functions na Deno) + Postgres.
To wyznacza priorytety (ESM, kompatybilność z Deno przez `npm:`, przykład Supabase).

**Nazwy partnera NIE wpisujemy nigdzie w repo**: ani w kodzie, ani w komentarzach, przykładach,
testach, dokumentacji czy komunikatach commitów. W przykładach używaj neutralnych nazw
(np. `portal-partnerski`, `example-portal`).

## Zasady pracy

- **Git robi właściciel.** Zakaz: `commit`, `push`, `merge`, `checkout`, `switch`, `add`, `reset`,
  `stash`, `rebase` i wszystkiego, co zmienia stan repo. Dozwolony tylko git do odczytu
  (`status`, `diff`, `log`, `show`, `blame`).
- **Na koniec każdego etapu** zaproponuj komunikat commita w formacie Conventional Commits
  (`feat:`, `docs:`, `test:`, `chore:` …) z linią `Co-Authored-By`.
- **Etapy po kolei, z przerwą na akceptację właściciela** po każdym. Nie przechodź do następnego
  etapu bez zgody.
- **Rozmowa prozą**, nie formularze wyboru. Pytania i opcje opisuj w zwykłym tekście.
- **Biblioteki:** przed użyciem API sprawdź aktualną dokumentację (np. Context7), nie polegaj
  na pamięci.
- Język: SPEC i szablony RODO po polsku (szablony także EN); README, kod, identyfikatory i komentarze
  w kodzie po angielsku.

## Plan etapów

1. CLAUDE.md.
2. Otwarte kwestie z sekcji 16 SPEC (wagi 1/2/3, pytanie w 60. dniu, limit 8 pytań / 180 dni,
   lista `job_category`) → aktualizacja SPEC.
3. `test-vectors/`: przypadki JSON (zdarzenia + `now` → oczekiwany stan, etap, incydenty,
   harmonogram pytań), m.in. „rozmowa finałowa → decyzja w przyszłym tygodniu → 30 dni ciszy”
   (złamana obietnica), rezygnacja kandydata, późna odpowiedź po incydencie, limit pytań;
   zestawy agregacyjne z progiem 20 i ukrywaniem wtórnym.
4. Monorepo (npm workspaces) + paczka `@noghosting/ghosting-index`: czysty TypeScript,
   zero zależności runtime, zero I/O, ESM, działa w przeglądarce, Node i Deno (`npm:`).
   API: `deriveState(events, now)`, `dueCheckIns(applications, now)`, `applyAnswer`,
   `buildReport(records, opts)`. TDD: najpierw testy na `test-vectors/`.
5. Podścieżka `/server`: `signAnswerLink` / `verifyAnswerLink` (HMAC przez WebCrypto) dla linków
   „1 klik, bez logowania”.
6. `@noghosting/react`: hooki headless (`useApplyPrompt`, `useCheckIn`, `useTracker`) + przykładowe
   komponenty do skopiowania.
7. `schema/report.schema.json` i `templates/rodo/` (PL/EN: checkbox zgody na dobrowolne pytania,
   fragment klauzuli informacyjnej, rekomendacje retencji; oznaczone jako wzór do weryfikacji
   przez prawnika).
8. `examples/supabase/` jako ilustracja (nie gwarantowany element): tabela zdarzeń, edge function
   z harmonogramem.

## Zasady techniczne (dla etapów 4+)

- `@noghosting/ghosting-index`: bez zależności runtime, bez `Date.now()` w logice (czas zawsze
  przekazywany jako `now`), bez API specyficznych dla Node (`Buffer`, `fs`, `crypto` z Node).
  Kryptografia tylko przez WebCrypto (`globalThis.crypto.subtle`).
- Stan aplikacji jest wyliczany ze zdarzeń (`deriveState`), nie przechowywany jako źródło prawdy.
- Implementacja referencyjna MUSI przechodzić wszystkie `test-vectors/` w CI.
