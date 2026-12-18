# Zapis wypełnień formularzy

> **Wersja robocza.** Opisane tu operacje działają obecnie tylko w środowisku testowym; w środowisku produkcyjnym nie są jeszcze dostępne, a opis może się jeszcze zmienić.

API zapisuje wypełnienia formularzy (zasób QuestionnaireResponse): dodaje nowe wypełnienie (POST) i poprawia zapisane (PUT). Same formularze (Questionnaire) są tylko do odczytu - tworzy się je w aplikacji Medfile.

Wypełnienie ma tę samą postać co w odczycie: odpowiedzi, odpowiedzi kodowane i pola złożone opisuje strona [Formularze](./Przypadki-użycia-formularze.md#formularze). Zapisane wypełnienie odczytasz (GET) w tej samej postaci, w jakiej je wysłano. Ta strona opisuje to, co dotyczy tylko zapisu.

Wszystkie operacje obsługują formaty JSON i XML. Przykłady poniżej podano w formacie JSON, przykłady XML dostępne są w dokumentacji online Swagger UI ([https://medfile-api.uat.rstat.pl/fhirdoc](https://medfile-api.uat.rstat.pl/fhirdoc)).

> ![FHIR logo](https://fhir.org/assets/images/HL7_FHIR-stacked_1_0_0.png)
> __Dokumentacja zasobów FHIR__
>- QuestionnaireResponse - [https://www.hl7.org/fhir/questionnaireresponse.html](https://www.hl7.org/fhir/questionnaireresponse.html)
>- OperationOutcome - [https://www.hl7.org/fhir/operationoutcome.html](https://www.hl7.org/fhir/operationoutcome.html)

# Spis treści

- [Zapis wypełnień formularzy](#zapis-wypełnień-formularzy)
- [Spis treści](#spis-treści)
- [Rodzaje formularzy](#rodzaje-formularzy)
- [Dodawanie wypełnienia](#dodawanie-wypełnienia)
- [Odpowiedzi](#odpowiedzi)
  - [Odpowiedzi kodowane](#odpowiedzi-kodowane)
  - [Pola złożone](#pola-złożone)
  - [Załączniki w formularzu](#załączniki-w-formularzu)
- [Poprawianie wypełnienia](#poprawianie-wypełnienia)
- [Formularz Medsign wypełniony przez opiekuna](#formularz-medsign-wypełniony-przez-opiekuna)
- [Kody odpowiedzi i błędy](#kody-odpowiedzi-i-błędy)

# Rodzaje formularzy

Rodzaj formularza wynika z formularza (pole `useContext` zasobu Questionnaire). Od rodzaju zależy, które pola wypełnienia są wymagane i ile wypełnień można zapisać:

| Rodzaj | Wizyta (`encounter`) | Pacjent (`subject`) | `source` | Ile wypełnień | Poprawianie (PUT) |
|---|---|---|---|---|---|
| karta wizyty (`visit`) | wymagana; zapis ustawia kartę wizyty, patrz niżej | opcjonalny, pacjent wizyty | brak | jedno dla wersji formularza na wizytę | tak |
| formularz wizyty (`form`) | wymagana | opcjonalny, pacjent wizyty | brak | jedno dla wersji formularza na wizytę | tak |
| wywiad z pacjentem (formularz wywiadu, bez `useContext`) | brak (wywiad nie należy do wizyty) | wymagany | brak | jedno na pacjenta | tak |
| dokument Medsign (`medsign`) | opcjonalna, wizyta tego pacjenta | wymagany | pacjent albo opiekun, patrz [Formularz Medsign wypełniony przez opiekuna](#formularz-medsign-wypełniony-przez-opiekuna) | bez limitu | nie (409) |

Karta wizyty: kartę, z którą wizyta otwiera się w aplikacji Medfile, wskazuje pole `type` zasobu Encounter. Dodanie wypełnienia karty wizyty (POST) ustawia tę kartę jako kartę wizyty - także na wizycie z domyślną kartą wizyty Medfile (typ pusty albo `default`) i na wizycie, do której zapisano już inną kartę; wcześniejsze wypełnienie innej karty zostaje zapisane i można je odczytać. Poprawianie wypełnienia (PUT) nie zmienia karty wizyty. Domyślnej karty wizyty Medfile (formularz systemowy „Domyślna karta wizyty”) wypełnić nie można (`422`, kod `business-rule`): nie jest formularzem, jej treść (wywiad, objawy, badanie, zalecenia) jest częścią wizyty i odczytasz ją z zasobu Encounter. Formularze wizyty można dodawać do każdej wizyty.

Wypełnić można aktywną wersję formularza albo jego starszą wersję, dopóki formularz ma aktywną wersję. Wersji roboczej, formularza nieaktywnego i żadnej wersji formularza usuniętego wypełnić nie można (422).

# Dodawanie wypełnienia

```
POST /fhir/QuestionnaireResponse
Content-Type: application/fhir+json;fhirVersion=5.0
Accept: application/fhir+json
```

| Pole | Opis |
|---|---|
| `questionnaire` | wymagane; wersja formularza: jej adres kanoniczny, pole `url` z odczytu formularza (`http://www.medfile.pl/fhir/Questionnaire/{id}`), bez `\|{version}`. Inna postać (`{url}\|{version}`, `Questionnaire/{id}`) zwraca `422` z kodem `value`: przywrócenie wersji w aplikacji Medfile zmienia numery wersji |
| `status` | wymagane; zawsze `completed` |
| `subject` | pacjent, `Patient/{uuid}` - patrz [Rodzaje formularzy](#rodzaje-formularzy) |
| `encounter` | wizyta, `Encounter/{uuid}` - patrz [Rodzaje formularzy](#rodzaje-formularzy) |
| `author` | opcjonalne; lekarz konta, `Practitioner/{uuid}`; bez tego pola autorem jest użytkownik API. Autorem dokumentu Medsign jest zawsze użytkownik API |
| `source` | tylko dokument Medsign, patrz [Formularz Medsign wypełniony przez opiekuna](#formularz-medsign-wypełniony-przez-opiekuna) |
| `item` | odpowiedzi, patrz [Odpowiedzi](#odpowiedzi) |

Pole `id` w treści jest pomijane - identyfikator nadaje Medfile. Pole `authored` ustala Medfile (chwila zapisu).

Przykład żądania JSON:
```json
{
    "resourceType": "QuestionnaireResponse",
    "questionnaire": "http://www.medfile.pl/fhir/Questionnaire/00000000-0000-4000-8000-000000000301",
    "status": "completed",
    "encounter": { "reference": "Encounter/00000000-0000-4000-8000-000000000021" },
    "item": [
        {
            "linkId": "00000000-0000-4000-8000-000000000401",
            "item": [
                {
                    "linkId": "00000000-0000-4000-8000-000000000402",
                    "answer": [ { "valueString": "Kontrola" } ]
                },
                {
                    "linkId": "00000000-0000-4000-8000-000000000404",
                    "answer": [
                        {
                            "valueCoding": { "system": "http://hl7.org/fhir/sid/icd-10", "code": "J06.9", "display": "Ostre zakażenie górnych dróg oddechowych, nieokreślone" },
                            "item": [
                                { "linkId": "00000000-0000-4000-8000-000000000404.comment", "answer": [ { "valueString": "Kontrola za 7 dni" } ] }
                            ]
                        }
                    ]
                }
            ]
        }
    ]
}
```

Odpowiedź `201 Created` zawiera nagłówek `Location` z adresem nowego wypełnienia (`{base}/fhir/QuestionnaireResponse/{uuid}`), a w treści - zapisane wypełnienie w postaci takiej jak w odczycie (z `id`, `authored`, `author` i pacjentem wizyty).

Odpowiedzi można podać w arkuszach, tak jak zwraca je odczyt, albo bez arkuszy - wtedy Medfile przypisuje je do pól po `linkId`.

# Odpowiedzi

Typ wartości odpowiedzi jest taki sam jak w odczycie (patrz [Odpowiedzi](./Przypadki-użycia-formularze.md#odpowiedzi)). Przy zapisie obowiązują dodatkowo zasady:

| Pole formularza | Zapis |
|---|---|
| tekst (`string`, `text`) | `valueString` |
| data (`date`) | `valueDate` (`RRRR-MM-DD`) |
| godzina (`time`) | `valueTime`; zapisywana z dokładnością do minut, jak w Medfile (sekundy są pomijane) |
| liczba, suwak (`decimal`) | `valueDecimal`, w granicach `minValue` i `maxValue`; suwak - liczba całkowita |
| pole wyboru (`answerOption`) | `valueString` - etykieta opcji z `answerOption`; kilka odpowiedzi tylko przy `repeats` = `true`; przy `answerConstraint` = `optionsOrString` jedna odpowiedź może być własnym tekstem (opcja „inne”) |
| rysunek, podpis, schemat fizjoterapii (`attachment`) | `valueAttachment` z `contentType` `image/png` albo `image/jpeg` i obrazem w `data` (Base64) |
| rozpoznanie, procedura, lek, laktacja (`coding`) | patrz [Odpowiedzi kodowane](#odpowiedzi-kodowane) |
| pola złożone (`group`) | patrz [Pola złożone](#pola-złożone) |
| załącznik (`reference`) | patrz [Załączniki w formularzu](#załączniki-w-formularzu) |
| nagłówek, opis (`display`) | bez odpowiedzi |

- Pole wymagane (`required` = `true`) musi mieć odpowiedź.
- Nieznany `linkId`, pole podane dwa razy, odpowiedź złego typu, wartość spoza listy albo poza zakresem → `422`. Medfile zwraca wszystkie błędy naraz, każdy ze wskazaniem pola w `expression`, np. `QuestionnaireResponse.item.where(linkId='{linkId}').answer[0]`.

## Odpowiedzi kodowane

Rozpoznanie, procedurę, lek i laktację podaje się tak, jak zwraca je odczyt (patrz [Odpowiedzi kodowane](./Przypadki-użycia-formularze.md#odpowiedzi-kodowane)): `valueCoding` z systemem i kodem; laktację z systemem ICD-10, jak rozpoznanie. Lek bez kodu EAN podaje się jako `valueString` z nazwą leku w postaci zwracanej przez odczyt.

- Medfile nie sprawdza kodów w słownikach: zapisuje kod i nazwę (`display`) tak, jak je podano, a odczyt je zwraca. Za poprawność kodu i nazwy odpowiada system, który je wysyła.
- Każda pozycja w odczycie ma `id` odpowiedzi - identyfikator pozycji w Medfile. Odpowiedź z `id` wskazuje zapisaną pozycję (patrz [Poprawianie wypełnienia](#poprawianie-wypełnienia)), odpowiedź bez `id` dodaje nową. W POST odpowiedzi nie mają `id`.
- Nowa pozycja wymaga nazwy (`display`); bez niej → `422` (`required`). Pozycja wskazana przez `id` zachowuje swoją nazwę, więc `display` można w niej pominąć.
- System kodu musi być systemem pola (`code-invalid`); kod dłuższy niż 16 znaków (EAN leku: 18) → `422` (`too-long`).
- Lek z kodem EAN zapisuje się z EAN i nazwą, bez opisu ze słownika leków (postać, opakowanie, poziomy odpłatności).
- Uzupełnienia odpowiedzi (komentarz, status kliniczny i strona ciała rozpoznania, wynik procedury, dawkowanie, odpłatność, ilość, okres) podaje się jako elementy podrzędne odpowiedzi (`answer.item`, `valueString`) o `linkId` `{linkId pola}.{klucz}`. Status kliniczny i stronę ciała zapisuje się tak, jak je podano (do 31 znaków), bez sprawdzania w słowniku P1; uzupełnienie pominięte w odpowiedzi zostaje puste.
- Zmiana rozpoznań i procedur wizyty wysłanej do P1 oznacza wizytę jako wymagającą ponownej wysyłki, tak jak w aplikacji Medfile.

## Pola złożone

Pole złożone nie ma własnej odpowiedzi - odpowiedzi mają jego elementy podrzędne (`item.item`) o `linkId` `{linkId pola}.{klucz}`, tak jak w odczycie (patrz [Pola złożone](./Przypadki-użycia-formularze.md#pola-złożone)). Wartości spoza list pola (kody, zęby, stany) i liczby spoza zakresu pola Medfile odrzuca (`422`); pozostałe zapisuje tak, jak zapisuje je aplikacja Medfile, a odczyt zwraca je w tej postaci.

| Pole | Elementy podrzędne | Uwagi |
|---|---|---|
| `pregnancy` | `observationStatus` i `pregnancyStatus` (wymagane, kody z `answerOption`); daty `11778-8`, `11779-6`, `11780-4` (`valueDate`); `multiple` (`valueBoolean`); `terminationOfPregnancy` | pominięte `multiple` odczyt zwraca jako `false` |
| `blood-type` | `bloodGroup` (SNOMED CT, kod ze słownika) | |
| `allergy-intolerance` | `clinicalStatus`, `allergyType`, `allergyCategory`, `allergyCode` (wymagane); `recordedDate` (`valueDateTime`); `allergyNote` (`valueString`); `allergyReaction` (kilka kodów SNOMED CT) | pominięte `recordedDate` = chwila zapisu |
| `vision-prescription` | `far` i `near`, w każdej `right` i `left`, w nich wartości soczewki (`valueString`) | wartości liczbowe (np. `1.5`); oś od -180 do 180; pominięte wartości liczbowe odczyt zwraca jako `0` |
| `goa-items` | powtarzana grupa `position`: `qty` (liczba całkowita, co najmniej 1), `goa_code`, `factor` (co najmniej 0) - wymagane; `vat_rate`; `goa_name`, `gross_price`, `total_value_gross` | kod musi jednoznacznie wskazywać pozycję słownika GOA albo pozycję własną konta; nazwę i ceny wylicza Medfile (podane są pomijane) |
| `dental-id`, `dental-2-id` | powtarzana grupa `tooth`: `tooth.id` (wymagany) i `tooth.state` (powtarzane `valueString`) | ząb i stan z diagramu Medfile; ząb ani stan nie może się powtórzyć |

W polach złożonych kody porównywane są po systemie i kodzie z listy pola; `display` jest informacyjny, odczyt zwraca nazwę z listy Medfile.

## Załączniki w formularzu

Pole załącznika przyjmuje `valueReference` do załącznika tego samego pacjenta: `DocumentReference/{uuid}`. Załącznik dodaje się najpierw (patrz [Załączniki](./Przypadki-uzycia-załączniki.md#załączniki)), a w wypełnieniu tylko się na niego wskazuje.

- Załącznik innego pacjenta albo przypięty do innego wypełnienia → `422`.
- Załącznik pominięty przy poprawianiu wypełnienia (PUT) jest odpinany od formularza, ale zostaje w załącznikach pacjenta.

# Poprawianie wypełnienia

```
PUT /fhir/QuestionnaireResponse/{uuid}
Content-Type: application/fhir+json;fhirVersion=5.0
Accept: application/fhir+json
```

Treścią jest całe wypełnienie z `id` równym `{uuid}` z adresu - najlepiej pobrane wcześniej przez GET i zmienione. Odpowiedź `200 OK` zawiera wypełnienie po zmianie, w postaci takiej jak w odczycie.

- PUT zastępuje wszystkie odpowiedzi: pole pominięte w żądaniu zostaje wyczyszczone. Rozpoznania, procedury i leki tego pola są usuwane, załącznik jest odpinany od formularza (nie usuwany).
- Rozpoznania, procedury i leki dopasowywane są do zapisanych po `id` odpowiedzi, które zwraca odczyt: odpowiedź z `id` zachowuje pozycję (z nowymi uzupełnieniami), odpowiedź bez `id` dodaje nową pozycję, a zapisana pozycja, której `id` nie podano, jest usuwana. Wypełnienie pobrane przez GET i odesłane bez zmian niczego więc nie zmienia, a odpowiedzi bez `id` zastępują zapisane pozycje nowymi.
- `id` pozycji, której to pole wypełnienia nie ma, albo podane dwa razy → `422` (`not-found`, `structure`). Pozycja wskazana przez `id` zachowuje swój kod: inny kod to nowa pozycja, bez `id` (inaczej `422`, `business-rule`).
- Po zmianie pozycje wracają w kolejności zapisu w Medfile (rozpoznanie główne pierwsze).
- PUT nie zmienia formularza, pacjenta, wizyty, autora ani `source` - inne wartości → `422`. Pominięte `subject`, `encounter` i `author` zostają bez zmian.
- Medfile nie sprawdza wersji wypełnienia (`If-Match`): wygrywa ostatni zapis.
- Wypełnienia na zamkniętej wizycie ani dokumentu Medsign nie można poprawić (`409`).

# Formularz Medsign wypełniony przez opiekuna

Bez pola `source` (albo z `source` = `Patient/{uuid}` pacjenta z pola `subject`) dokument Medsign jest wypełniony przez pacjenta. Gdy odpowiadał opiekun, podaje się go jako zasób RelatedPerson osadzony w wypełnieniu (`contained`), z relacją ze słownika HL7 v3 RoleCode (`http://terminology.hl7.org/CodeSystem/v3-RoleCode`):

| Opiekun | Relacja | Na karcie pacjenta w Medfile |
|---|---|---|
| przedstawiciel ustawowy | `GUARD` | przedstawiciel ustawowy |
| rodzic | `PRN` | rodzic (pierwszy, gdy wpisano obu) |

Opiekun musi być wpisany na karcie pacjenta w Medfile; jego dane pochodzą z karty, osadzony zasób RelatedPerson zawiera tylko odwołanie do pacjenta i relację. To ta sama postać, którą zwraca odczyt (patrz [Odbiorca formularza Medsign](./Przypadki-użycia-formularze.md#odbiorca-formularza-medsign)).

Przykład żądania JSON:
```json
{
    "resourceType": "QuestionnaireResponse",
    "contained": [
        {
            "resourceType": "RelatedPerson",
            "id": "source",
            "patient": { "reference": "Patient/00000000-0000-4000-8000-000000000001" },
            "relationship": [
                { "coding": [ { "system": "http://terminology.hl7.org/CodeSystem/v3-RoleCode", "code": "GUARD" } ] }
            ]
        }
    ],
    "questionnaire": "http://www.medfile.pl/fhir/Questionnaire/00000000-0000-4000-8000-000000000311",
    "status": "completed",
    "subject": { "reference": "Patient/00000000-0000-4000-8000-000000000001" },
    "source": { "reference": "#source" },
    "item": [ ]
}
```

Po zapisie dokument ma w Medfile status „wypełniony”, a w aplikacji pojawia się powiadomienie o wypełnieniu dokumentu. Medfile nie wysyła SMS ani e-maila „pacjent wypełnił dokument” - dokument zapisało API, nie pacjent. W historii zmian źródłem zapisu jest API.

# Kody odpowiedzi i błędy

| Kod | Znaczenie |
|---|---|
| `201 Created` | POST zapisał wypełnienie; nagłówek `Location` wskazuje nowe wypełnienie |
| `200 OK` | PUT zapisał zmiany |
| `400 Bad Request` | treść nie jest poprawnym zasobem QuestionnaireResponse; PUT bez `id` albo z innym `id` niż w adresie |
| `404 Not Found` | PUT: na koncie nie ma takiego wypełnienia |
| `409 Conflict` | wypełnienie tej wersji formularza już istnieje dla wizyty (wywiad: dla pacjenta) - kod `duplicate`, komunikat wskazuje zapisane wypełnienie, popraw je przez PUT; wizyta jest zamknięta albo PUT dokumentu Medsign - kod `conflict`; to samo wypełnienie (formularz i wizyta, wywiad: formularz i pacjent) zapisuje w tej chwili inne żądanie, np. ponowienie po przekroczeniu czasu - kod `lock-error`, ponów żądanie za chwilę: dostaniesz `201` albo `duplicate` |
| `422 Unprocessable Entity` | niepoprawne dane: formularz, pacjent, wizyta, autor, `source` albo odpowiedzi |

Treścią odmowy jest zasób OperationOutcome: `code` określa rodzaj błędu (`required`, `value`, `code-invalid`, `too-long`, `structure`, `not-found`, `business-rule`, `conflict`, `duplicate`, `lock-error`), a `expression` - miejsce w wypełnieniu. Medfile sprawdza żądanie w kolejności: formularz (`422`); status, odwołania i odpowiedzi (`422`, wszystkie błędy naraz); zamknięta wizyta (`409`, kod `conflict`); na końcu powtórzenie (`409`, kod `duplicate` albo `lock-error`). PUT przed tym sprawdza `id` w treści (`400`), istnienie wypełnienia (`404`) i to, czy nie jest dokumentem Medsign (`409`).

Przykład odpowiedzi `422` (JSON):
```json
{
    "resourceType": "OperationOutcome",
    "issue": [
        {
            "severity": "error",
            "code": "required",
            "diagnostics": "The item 00000000-0000-4000-8000-000000000402 is required.",
            "expression": [ "QuestionnaireResponse.item.where(linkId='00000000-0000-4000-8000-000000000402')" ]
        },
        {
            "severity": "error",
            "code": "code-invalid",
            "diagnostics": "The item 00000000-0000-4000-8000-000000000404 takes codes of the system http://hl7.org/fhir/sid/icd-10.",
            "expression": [ "QuestionnaireResponse.item.where(linkId='00000000-0000-4000-8000-000000000404').answer[0]" ]
        }
    ]
}
```

Inne błędy (np. chwilowa niedostępność bazy) kończą się kodem `400 Bad Request` z komunikatem tekstowym (`text/plain`), tak jak w pozostałych operacjach API.
