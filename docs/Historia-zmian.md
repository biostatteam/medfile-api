# Historia zmian

Zmiany w Medfile FHIR API i w dokumentacji, od najnowszych.

# Spis treści

- [Historia zmian](#historia-zmian)
- [Spis treści](#spis-treści)
- [Wersja 1.8 (w przygotowaniu)](#wersja-18-w-przygotowaniu)
- [Wersja 1.6 (2026-11-23)](#wersja-16-2026-11-23)
- [Wersja 1.5 (2026-11-23)](#wersja-15-2026-11-23)
- [Wersja 1.4 (2026-11-06)](#wersja-14-2026-11-06)
- [Wersja 1.3 (2026-10-26)](#wersja-13-2026-10-26)
- [Wersja 1.2 (2026-10-03)](#wersja-12-2026-10-03)
- [Wersja 1.1 (2026-09-23)](#wersja-11-2026-09-23)
- [Wersja 1.0 (2026-03-22)](#wersja-10-2026-03-22)

# Wersja 1.8 (w przygotowaniu)

### Nowe funkcje

- Formularze (wersja robocza, obecnie tylko w środowisku testowym): odczyt i wyszukiwanie formularzy (zasób Questionnaire) i wypełnionych formularzy (zasób QuestionnaireResponse) oraz wydruk wypełnionego formularza w formacie PDF (operacja `$print`). Każda wersja formularza jest osobnym zasobem Questionnaire z własnym adresem kanonicznym `url`, którym wypełnienie wskazuje wersję, na której je wypełniono; wszystkie wersje formularza zwraca wyszukiwanie po `identifier`. Arkusze formularza są grupami pól, a rozpoznania, procedury i leki zapisane w formularzu - odpowiedziami kodowanymi (ICD-10, ICF, ICD-9, GTIN) z identyfikatorem pozycji (`id`). Wyszukiwanie wypełnień wymaga parametru `patient`, `encounter` albo `_id`. Patrz [Formularze](./Przypadki-użycia-formularze.md#formularze).
- Formularze (wersja robocza, obecnie tylko w środowisku testowym): zapis wypełnień formularzy - dodawanie (`POST /fhir/QuestionnaireResponse`, odpowiedź `201 Created` z nagłówkiem `Location`) i poprawianie (`PUT /fhir/QuestionnaireResponse/{id}`, zastępuje wszystkie odpowiedzi). Obsługiwane są karty wizyty (zapis karty ustawia ją jako kartę wizyty, pole `type` zasobu Encounter; domyślnej karty wizyty, która nie jest formularzem, wypełnić nie można - jej treść jest w zasobie Encounter), formularze wizyty, wywiad z pacjentem i dokumenty Medsign (także wypełnione przez opiekuna). Odmowy zwracają kody `400`, `404`, `409` i `422` z zasobem OperationOutcome wskazującym błędne pole; dwa jednoczesne POST tego samego wypełnienia nie zapiszą go dwa razy - drugie dostaje `409` z kodem `lock-error` i może je ponowić. Patrz [Zapis wypełnień formularzy](./Przypadki-użycia-formularze-zapis.md#zapis-wypełnień-formularzy).

### Dokumentacja

- Nowa strona [Formularze](./Przypadki-użycia-formularze.md#formularze): wersje formularza, pola i rozszerzenia zasobów Questionnaire i QuestionnaireResponse, typy pól, pola złożone, odbiorca formularza Medsign, odpowiedzi kodowane, parametry wyszukiwania, wydruk i formularze systemowe.
- Nowa strona [Zapis wypełnień formularzy](./Przypadki-użycia-formularze-zapis.md#zapis-wypełnień-formularzy): rodzaje formularzy, dodawanie i poprawianie wypełnienia, zasady zapisu odpowiedzi, pól złożonych i załączników, formularz Medsign wypełniony przez opiekuna, kody odpowiedzi i błędy.
- Wspólny opis kluczy i tokenów oraz logowanie do aplikacji Medfile przeniesiono do osobnej dokumentacji [Medfile Auth Service API](https://github.com/biostatteam/medfile-auth). [Specyfikacja Medfile Auth Service](./Specyfikacja-Medfile-Auth-Service.md) opisuje teraz tylko dostęp do Medfile API (FHIR).

# Wersja 1.6 (2026-11-23)

### Dokumentacja

- Załączniki: opis [kategorii załącznika](./Przypadki-uzycia-załączniki.md#kategoria-załącznika) (pole `category` przy dodawaniu, aktualizowaniu i odczycie) i parametru wyszukiwania `category`.

# Wersja 1.5 (2026-11-23)

### Dokumentacja

- Nowa strona [Identyfikatory pacjenta](./Identyfikatory-pacjenta.md): obsługiwane identyfikatory pacjenta (PESEL, paszport, dowód osobisty, prawo jazdy, książeczka żeglarska, TZTC), budowa OID według słownika P1, kraje z identyfikatorem krajowym, dowodem osobistym i prawem jazdy.
- Pacjenci: odnośniki do strony [Identyfikatory pacjenta](./Identyfikatory-pacjenta.md) przy tworzeniu pacjenta i w parametrze wyszukiwania `identifier`.

# Wersja 1.4 (2026-11-06)

### Nowe funkcje

- Wiadomości SMS: odczyt i wyszukiwanie wiadomości SMS wysłanych do pacjenta i odebranych od pacjenta (zasób Communication) po pacjencie albo numerze telefonu oraz dacie wysłania. Numer telefonu dopasowywany jest niezależnie od zapisu (z prefiksem `+48`, `48` lub bez). Wiadomości z kodami logowania i hasłami do eksportu raportów nie są udostępniane. Patrz [Wiadomości SMS](./Przypadki-użycia-sms.md#wiadomości-sms).

### Dokumentacja

- Nowa strona [Wiadomości SMS](./Przypadki-użycia-sms.md#wiadomości-sms): pola zasobu, statusy, typy wiadomości, parametry wyszukiwania `patient`, `phone` i `sent`.

# Wersja 1.3 (2026-10-26)

### Nowe funkcje

- Recepty: odczyt i wyszukiwanie pozycji recept (zasób MedicationRequest) po pacjencie, wizycie i recepcie, wydruk recepty w formacie PDF (operacja `$print`) zgodny z tym, jak recepta została zamknięta - e-recepta z P1, recepta papierowa jako papierowa. Lek, dawkowanie i ubezpieczenie NFZ są częścią pozycji recepty. Patrz [Recepty](./Przypadki-użycia-recepty.md#recepty).
- Subskrypcje: powiadomienie o zamknięciu recepty - jeden raz na receptę, przy pierwszym wydruku recepty papierowej albo przy wystawieniu e-recepty w P1 (zdarzenie `fhir.subscription.topic.medicationrequest.closed`). Droga zamknięcia (`paper` | `p1`) w nagłówku `X-Medfile-Prescription-Closure` i w rozszerzeniu zdarzenia; filtr `closure` zawęża subskrypcję do jednej drogi. Patrz [Powiadomienia o zamknięciu recepty](./Przypadki-użycia-recepty.md#powiadomienia-o-zamknięciu-recepty).

### Dokumentacja

- Nowa strona [Recepty](./Przypadki-użycia-recepty.md#recepty): identyfikator pozycji recepty, pola zasobu, rozszerzenia, lek, ubezpieczenie NFZ, dawkowanie, wyszukiwanie, wydruk i powiadomienia.
- Subskrypcje: nowe zdarzenie zamknięcia recepty na liście obsługiwanych zdarzeń.

# Wersja 1.2 (2026-10-03)

### Nowe funkcje

- Usługi: dodawanie, odczyt, aktualizacja (PUT i PATCH), usuwanie i wyszukiwanie usług z cennika konta (zasób HealthcareService). Usługi Medfile są tylko do odczytu. Patrz [Usługi](./Przypadki-użycia-usługi.md#usługi).

### Dokumentacja

- Nowa strona [Usługi](./Przypadki-użycia-usługi.md#usługi): pola zasobu, rozszerzenia `healthcareservice-*`, usługi Medfile, parametry wyszukiwania.
- Wizyty: odnośnik do wyszukiwania usług przy ustalaniu UUID usługi wizyty.
- Słowniki: opis kategorii typu `services` jako kategorii usług.
- Swagger UI: przykłady żądań HealthcareService zgodne z obsługiwanym formatem (rozszerzenia `healthcareservice-*`, kategoria w polu `category`, XML w składni FHIR, osobne przykłady aktualizacji z polem `id`) oraz opis parametru wyszukiwania `name`.

# Wersja 1.1 (2026-09-23)

### Nowe funkcje

- Słowniki: odczyt słowników systemowych (CodeSystem `entity-category-type`, `entity-category`) oraz zarządzanie słownikami konta (ValueSet `entity-category`, `entity-tag`) operacjami `$add`, `$remove` i PATCH. Patrz [Słowniki](./Przypadki-użycia-słowniki.md#słowniki).
- Wizyty: odczyt i zmiana etykiet wizyty operacjami `$meta`, `$meta-add` i `$meta-delete`. Etykiety zwracane są również w polu `meta.tag` zasobu Appointment. Patrz [Etykiety (tagi) wizyty](./Przypadki-uzycia.md#etykiety-tagi-wizyty).
- Pacjenci: wyszukiwanie pacjentów po numerze telefonu (parametr `phone`).

### Zmiany wymagające uwagi integratorów

- Autoryzacja: ChildToken musi zawierać identyfikatory w formacie UUID (identyfikatory liczbowe są odrzucane) oraz datę wygaśnięcia `exp`. Patrz [Specyfikacja Medfile Auth Service](./Specyfikacja-Medfile-Auth-Service.md).
- Wyszukiwanie: parametry wyszukiwania przekazywane są wyłącznie w query string. Parametry w treści żądania (`application/x-www-form-urlencoded`) nie są odczytywane. Patrz [Wyszukiwanie zasobów](./Specyfikacja-protokolu.md#wyszukiwanie-zasobów).

### Dokumentacja

- Opis typów zdarzeń subskrypcji.
- Nowa sekcja [Kody odpowiedzi HTTP](./Specyfikacja-protokolu.md#kody-odpowiedzi-http).
- Uzupełnione opisy: wyszukiwanie załączników (DocumentReference), odczyt danych lekarza, parametry wyszukiwania subskrypcji, limity parametrów `_page` i `_count`.
- Poprawione przykłady: metoda i adres aktualizacji pacjenta (`PUT /fhir/Patient/{id}`) i lekarza (`PUT /fhir/Practitioner/{id}`), zasób w wyszukiwaniu pacjentów, format kodów kwalifikacji lekarza, nagłówki i placeholdery w przykładach załączników i subskrypcji.
- Dane w przykładach zastąpione danymi fikcyjnymi.
- Aplikacja demonstracyjna: wymagane PHP 8.2 - 8.4 z rozszerzeniem `sodium`, poprawiony format dat w tokenie JWT oraz nagłówek `Content-Type` w żądaniach wyszukiwania.

# Wersja 1.0 (2026-03-22)

Pierwsza publiczna wersja dokumentacji: pacjenci, wizyty, lekarze, załączniki, subskrypcje i lokalizacje.
