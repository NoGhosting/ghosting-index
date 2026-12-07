# NoGhosting Index: specyfikacja badania ghostingu dla job boardów

> Wersja specyfikacji: **0.1.0 (szkic)** · Status: do przeglądu · Licencja: MIT
>
> Dokument jest niezależny od technologii. Opisuje **co** portal ma mierzyć i **jak** liczyć wyniki,
> żeby raporty z różnych portali były porównywalne. Paczki `@noghosting/*` to referencyjna
> implementacja dla TypeScript/React. Portal w innym stacku implementuje tę specyfikację sam
> i sprawdza zgodność na wektorach testowych (`test-vectors/`).

Słowa **MUSI**, **POWINIEN** i **MOŻE** mają znaczenie jak w RFC 2119 (MUST / SHOULD / MAY).

---

## 1. Cel i zakres

**Cel:** zmierzyć, jak często i na którym etapie rekrutacji kandydaci zostają bez odpowiedzi
(ghosting), oraz jak domyka się pętla informacji zwrotnej. Wyniki publikujemy wyłącznie jako
zjawisko ogólne: skala, rozkład według etapów i kategorii, konsekwencje.

**W zakresie:**
- model danych aplikacji i zdarzeń,
- harmonogram pytań kontrolnych do kandydata,
- reguły klasyfikacji (kiedy zachodzi ghosting i na jakim etapie),
- metryki i ich mianowniki,
- reguły anonimizacji,
- format raportu przekazywanego do NoGhosting.

**Poza zakresem** (decyzje i implementacja portalu):
- logowanie i tożsamość kandydata, uprawnienia, polityki dostępu do bazy,
- przechowywanie danych, kopie zapasowe, retencja,
- wysyłka wiadomości (e-mail, push, SMS) i jej treść graficzna,
- podstawa prawna przetwarzania i klauzule informacyjne (są wzory w `templates/rodo/`).

## 2. Podział odpowiedzialności

Portal jest **administratorem danych** kandydatów. NoGhosting dostarcza metodologię i kod,
a otrzymuje wyłącznie zagregowany raport bez danych osobowych.

```mermaid
flowchart LR
  subgraph Portal["Job board (administrator danych)"]
    UI["UI portalu<br/>modal, tracker, pytania"]
    BE["Backend portalu<br/>baza, harmonogram, wysyłka"]
    LIB["@noghosting/ghosting-index<br/>(logika, bez I/O)"]
    UI <--> BE
    UI -. używa .-> LIB
    BE -. używa .-> LIB
  end
  K(("Kandydat")) <--> UI
  BE -- "raport JSON<br/>(zagregowany, bez danych osobowych)" --> NG["NoGhosting<br/>Indeks NoGhosting"]
  NG -- "publikacja: zjawisko ogólne,<br/>bez wskazywania firm" --> P(("Opinia publiczna"))
```

| Obszar | Portal | NoGhosting |
|---|---|---|
| Dane kandydatów, zgody, RODO | ✅ | ❌ (nie widzi) |
| Baza, harmonogram, wysyłka pytań | ✅ | ❌ |
| UI (modal, tracker, ekrany pytań) | ✅ (może użyć hooków i przykładów) | dostarcza klocki |
| Logika klasyfikacji i agregacji | używa paczki lub implementuje SPEC | ✅ utrzymuje |
| Raport kwartalny | generuje i przekazuje | odbiera, łączy, publikuje |

## 3. Przepływ

```mermaid
sequenceDiagram
  autonumber
  actor K as Kandydat
  participant UI as UI portalu
  participant BE as Backend portalu
  participant NG as NoGhosting

  K->>UI: „Aplikuj u źródła” (przejście do oferty)
  UI->>K: Modal: „Wysłałeś aplikację?” + checkbox udziału w badaniu
  K->>UI: Tak + zgoda
  UI->>BE: zapis aplikacji (etap = applied, anchor = teraz, consent_version)
  loop co dzień
    BE->>BE: dueCheckIns(now) → komu wysłać pytanie
    BE->>K: pytanie kontrolne (link podpisany, 1 klik)
    K->>BE: odpowiedź → applyAnswer()
  end
  Note over BE: brak informacji przez 30 dni<br/>od ostatniej informacji = ghosting na bieżącym etapie
  BE->>BE: buildReport(okres) (co kwartał)
  BE->>NG: raport JSON
```

## 4. Pojęcia

| Pojęcie | Definicja |
|---|---|
| **Aplikacja** | Jedna deklaracja kandydata, że zaaplikował na konkretną ofertę, ze zgodą na udział w badaniu. Aplikacje bez zgody nie wchodzą do badania. |
| **Etap** | Miejsce kandydata w procesie, deklarowane przez kandydata (sekcja 5). |
| **Informacja o procesie** | Każdy kontakt firmy z kandydatem dotyczący tej aplikacji: zaproszenie, przejście dalej, informacja o terminie („decyzja w przyszłym tygodniu”), odmowa, oferta. Automatyczne potwierdzenie przyjęcia CV **nie jest** informacją o procesie. |
| **Anchor** | Moment ostatniej informacji o procesie (na początku: moment aplikacji). Od niego liczony jest zegar. |
| **Pytanie kontrolne** | Krótkie pytanie do kandydata, wysyłane według harmonogramu (sekcja 6). |
| **Incydent ghostingu** | 30 dni bez informacji o procesie od anchora, gdy aplikacja nie jest zamknięta. Przypisany do etapu, na którym kandydat był w chwili ciszy. |
| **Złamana obietnica** | Incydent ghostingu, którego anchorem była informacja o terminie (`timeline_info`). |
| **Domknięcie** | Zakończenie aplikacji jawnym wynikiem: odmową albo ofertą. |

> **Definicja ghostingu (publikowana):** brak jakiejkolwiek informacji od firmy przez 30 dni
> od aplikacji lub od ostatniej informacji o procesie.

## 5. Etapy i waga

| Kod | Etap | Waga konsekwencji |
|---|---|---|
| `applied` | Po wysłaniu CV, przed pierwszym kontaktem merytorycznym | najniższa |
| `in_process` | Rozmowy, zadania, testy w toku | średnia |
| `final` | Po ostatnim etapie, oczekiwanie na decyzję lub ofertę | najwyższa |

- Etap MUSI być deklarowany przez kandydata przy każdej informacji o procesie, która go zmienia.
- Etap nigdy nie cofa się automatycznie. Kandydat MOŻE go poprawić.
- Waga wpływa wyłącznie na wskaźnik łączny (sekcja 9.3). Wyniki dla etapów są zawsze
  publikowane osobno.

## 6. Harmonogram pytań kontrolnych

Zegar startuje od **anchora** i jest **zerowany przy każdej informacji o procesie**
(nie tylko przy zmianie etapu).

| Dzień od anchora | Akcja |
|---|---|
| 14 | Pytanie kontrolne #1: „Czy firma odezwała się od ostatniego razu?” |
| 30 | Pytanie kontrolne #2: „Minęło 30 dni. Czy firma się odezwała?” |
| 30, brak informacji | Incydent ghostingu na bieżącym etapie. Koniec automatycznych pytań. |

Odpowiedzi na pytanie kontrolne:

| Kod | Odpowiedź kandydata | Skutek |
|---|---|---|
| `no_contact` | Cisza, brak odpowiedzi | bez zmian (dzień 30 → incydent) |
| `next_stage` | Przeszedłem dalej (+ nowy etap) | anchor = teraz, etap = nowy |
| `timeline_info` | Dostałem informację o procesie, bez decyzji (np. termin) | anchor = teraz, etap bez zmian |
| `rejected` | Odmowa | zamknięcie: domknięte |
| `offer` | Oferta | zamknięcie: domknięte |
| `withdrawn` | Sam zrezygnowałem | zamknięcie: wyłączone z mianowników ghostingu |

Zasady:
- Kandydat MOŻE zgłosić informację o procesie w dowolnej chwili (np. w trackerze), bez
  czekania na pytanie. Wtedy anchor = data zgłoszenia.
- Gdy informacja jest zgłoszona w odpowiedzi na pytanie, jej faktyczna data nie jest znana.
  Anchor = moment odpowiedzi. To **znane obciążenie** (zegar może startować do 14 dni później
  niż kontakt), które zaniża, a nie zawyża ghosting. Portal MOŻE zapytać o datę, wtedy
  anchor = podana data.
- **Limit:** najwyżej 8 pytań kontrolnych na aplikację i najwyżej 180 dni od aplikacji.
  Po przekroczeniu aplikacja jest zamykana jako `expired` (wyłączona z mianowników).
- **Późna odpowiedź:** gdy po incydencie kandydat sam zgłosi kontakt, incydent **zostaje**
  policzony, a dodatkowo zapisywana jest `late_reply`. Zegar startuje od nowa.
- Wartości 14 / 30 / 8 / 180 są stałymi metodologii. Portal NIE MOŻE ich zmieniać, jeśli raport
  ma wejść do Indeksu NoGhosting.

## 7. Stan aplikacji

```mermaid
stateDiagram-v2
  [*] --> active: aplikacja + zgoda
  active --> active: next_stage / timeline_info (anchor = teraz)
  active --> active: no_contact (dzień 14)
  active --> ghosted: 30 dni bez informacji
  ghosted --> active: late_reply (zgłoszone przez kandydata)
  active --> closed_rejected: rejected
  active --> closed_offer: offer
  active --> withdrawn: withdrawn
  active --> expired: limit 8 pytań / 180 dni
  ghosted --> [*]
  closed_rejected --> [*]
  closed_offer --> [*]
  withdrawn --> [*]
  expired --> [*]
```

Stan aplikacji jest **wyliczany** z listy zdarzeń, a nie przechowywany jako źródło prawdy.
Portal przechowuje zdarzenia; funkcja `deriveState(events, now)` zwraca bieżący stan.
Dzięki temu poprawka reguł w nowej wersji metodologii nie wymaga migracji danych.

## 8. Model danych

### 8.1 Aplikacja

| Pole | Typ | Wymagane | Opis |
|---|---|---|---|
| `id` | string | ✅ | identyfikator nadany przez portal (nie wychodzi poza portal) |
| `applied_at` | ISO 8601 UTC | ✅ | moment deklaracji aplikacji |
| `consent_version` | string | ✅ | wersja treści zgody, którą kandydat zaakceptował |
| `company_ref` | string | ✅ | identyfikator firmy w portalu (nie wychodzi poza portal) |
| `dimensions` | obiekt | ❌ | wymiary z sekcji 10 |

### 8.2 Zdarzenie

| Pole | Typ | Opis |
|---|---|---|
| `application_id` | string | |
| `at` | ISO 8601 UTC | moment zdarzenia (lub podana przez kandydata data kontaktu) |
| `type` | enum | `applied`, `check_in_sent`, `answer`, `self_report` |
| `answer` | enum | dla `answer` / `self_report`: kody z sekcji 6 |
| `stage` | enum | etap po zdarzeniu, gdy się zmienia |

## 9. Metryki

Okres raportu: kwartał kalendarzowy. Aplikacja wchodzi do okresu, gdy jej **wynik** (incydent,
domknięcie) nastąpił w tym okresie. Aplikacje w toku krótszym niż 30 dni od anchora nie wchodzą
do mianowników.

### 9.1 Ghosting według etapu

Dla etapu *s*:

```
ghosting_rate(s) = aplikacje z ≥1 incydentem na etapie s
                   ─────────────────────────────────────────────
                   aplikacje, które były na etapie s i miały tam rozstrzygnięcie
                   (incydent, przejście dalej, odmowa lub oferta)
```

Aplikacje `withdrawn` i `expired` są wyłączone z licznika i mianownika etapu, na którym
nastąpiło wyłączenie.

### 9.2 Pętla informacji zwrotnej

| Metryka | Definicja |
|---|---|
| `closure_rate` | odsetek aplikacji zakończonych odmową lub ofertą (wśród rozstrzygniętych) |
| `median_days_to_first_info` | mediana dni od aplikacji do pierwszej informacji o procesie |
| `stage_conversion` | odsetek aplikacji przechodzących `applied → in_process → final` |
| `broken_promise_rate` | odsetek informacji `timeline_info`, po których nastąpił incydent |
| `late_reply_rate` | odsetek incydentów, po których kandydat zgłosił późną odpowiedź |

### 9.3 Wskaźnik łączny

Średnia ważona ghostingu z etapów. **Wagi to decyzja redakcyjna, nie wynik pomiaru**,
i są publikowane razem z wynikiem.

```
ghosting_index = Σ w(s) · ghosting_rate(s) / Σ w(s)
```

| Etap | Waga (propozycja, do ustalenia) |
|---|---|
| `applied` | 1 |
| `in_process` | 2 |
| `final` | 3 |

Etap z ukrytą grupą (sekcja 11) wypada z obu sum; raport zaznacza wtedy wskaźnik jako niepełny.

## 10. Wymiary (kategorie)

Wymiary pozwalają pokazać rozkład wyników. Portal mapuje swoje kategorie na listy kanoniczne
i deklaruje w raporcie, które wymiary dostarcza.

| Poziom | Wymiar | Wartości kanoniczne |
|---|---|---|
| 0 (wymagany) | `stage` | sekcja 5 |
| 1 | `job_category` | `it`, `engineering`, `manufacturing`, `logistics`, `sales`, `customer_service`, `marketing`, `finance`, `hr`, `administration`, `legal`, `healthcare`, `education`, `construction`, `retail_hospitality`, `other` |
| 2 | `company_size` | `micro` (do 9), `small` (10–49), `medium` (50–249), `large` (250+) (klasy UE) |
| 2 | `region` | kod ISO 3166-2 (np. `PL-24` = śląskie) |
| 2 | `work_mode` | `onsite`, `hybrid`, `remote` |
| 2 | `seniority` | `intern`, `junior`, `mid`, `senior`, `manager` |

- `job_category` to **kategoria stanowiska z oferty**, nie branża firmy. Portale zwykle
  klasyfikują oferty według funkcji, a nie pracodawców według branży.
- Portal dostarcza tabelę mapowania (`mapping.json`: kategoria portalu → wartość kanoniczna).
  Kategoria bez mapowania → `other`.
- Wymiar, którego portal nie zna dla części ofert, przyjmuje wartość `unknown`.
- Przy łączeniu raportów z wielu portali agregowane są tylko wymiary wspólne dla wszystkich.

## 11. Anonimizacja

- **Próg grupy:** grupa (komórka tabeli) z mniej niż **20** rozstrzygniętymi aplikacjami jest
  ukrywana (`value: null`, liczność podana jako `"<20"`).
- **Ukrywanie wtórne:** jeśli w danym wymiarze ukryta jest dokładnie jedna grupa, a znana jest
  suma, jej wartość dałoby się odtworzyć z pozostałych. Wtedy ukrywana jest także najmniejsza
  z pozostałych grup.
- Odsetki zaokrąglane do pełnych procentów, liczności do dziesiątek.
- Raport **NIE MOŻE** zawierać identyfikatorów kandydatów, aplikacji ani firm, nazw firm,
  dat pojedynczych zdarzeń ani wolnego tekstu od kandydatów.
- Wyniki są publikowane jako zjawisko ogólne. Brak rankingów i wskazywania konkretnych firm.

## 12. Raport

Format: JSON zgodny z `schema/report.schema.json` (do przygotowania). Szkic:

```json
{
  "schema_version": "0.1.0",
  "methodology_version": "0.1.0",
  "portal": "portal-partnerski",
  "period": { "from": "2027-01-01", "to": "2027-03-31" },
  "generated_at": "2027-04-02T08:00:00Z",
  "dimensions_provided": ["stage", "job_category"],
  "totals": {
    "applications_resolved": 4810,
    "ghosting_index": { "value": 0.21, "weights": { "applied": 1, "in_process": 2, "final": 3 }, "complete": true },
    "closure_rate": 0.43,
    "median_days_to_first_info": 8
  },
  "by_stage": [
    { "stage": "applied", "n": 2140, "ghosting_rate": 0.36 }
  ],
  "breakdowns": {
    "job_category": [
      { "value": "it", "stage": "applied", "n": 1320, "ghosting_rate": 0.24 },
      { "value": "legal", "stage": "applied", "n": "<20", "ghosting_rate": null }
    ]
  }
}
```

Liczby w przykładzie są fikcyjne i ilustrują wyłącznie format.

## 13. Zgoda i RODO

- Udział w badaniu jest dobrowolny i wymaga osobnego checkboxa przy deklaracji aplikacji
  (nie może być domyślnie zaznaczony). Bez zgody aplikacja nie wchodzi do badania, a portal
  NIE WYSYŁA pytań kontrolnych.
- Portal zapisuje `consent_version` i moment zgody. Wycofanie zgody zamyka aplikację jako
  `withdrawn` i kończy wysyłkę pytań.
- Wzory treści (checkbox, fragment klauzuli informacyjnej, rekomendacje retencji) są
  w `templates/rodo/` (PL/EN). To wzory do weryfikacji przez prawnika portalu, nie porada prawna.
- Linki w pytaniach kontrolnych („1 klik, bez logowania”) MUSZĄ być podpisane (np. HMAC
  z kluczem portalu), żeby nie dało się spreparować odpowiedzi dla cudzej aplikacji.

## 14. Zgodność implementacji

Implementacja jest zgodna, gdy dla każdego pliku w `test-vectors/` (lista zdarzeń + `now`)
zwraca oczekiwany stan, etap, incydenty i harmonogram pytań, a dla zestawów agregacyjnych
oczekiwany raport. Paczka referencyjna przechodzi wszystkie wektory w CI.

## 15. Planowane (poza wersją 0.x)

- **Wyróżnienia firm** (`recognitions`): publiczna, wyłącznie pozytywna lista firm, które
  ghostują najmniej. Odłożone do czasu, aż badanie będzie szerzej znane, żeby nie wywołać
  sporu o cel badania. Kierunek metodologii: minimalna liczba aplikacji na firmę, ranking po
  dolnej granicy przedziału Wilsona, brak ghostingu na etapie `final`, kwalifikacja liczona
  u portalu; zasady zgody firmy ustalane z każdym portalem.
- Endpoint do przesyłania raportów (na start wystarcza plik JSON).
- Pytanie o informację zwrotną przy odmowie (czy podano powód).

## 16. Otwarte kwestie

1. Wagi wskaźnika łącznego (sekcja 9.3): propozycja 1/2/3 do zatwierdzenia.
2. Czy po incydencie wysyłać jeszcze jedno pytanie (np. dzień 60), żeby mierzyć późne odpowiedzi,
   czy polegać tylko na zgłoszeniach kandydata.
3. Limit 8 pytań / 180 dni: do sprawdzenia na realnych danych pierwszego portalu.
4. Lista `job_category`: do weryfikacji na kategoriach pierwszego portalu.
