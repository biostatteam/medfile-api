# Formularze

> **Wersja robocza.** Opisane tu operacje działają obecnie tylko w środowisku testowym; w środowisku produkcyjnym nie są jeszcze dostępne, a opis może się jeszcze zmienić.

Formularze Medfile udostępniane są jako dwa zasoby FHIR:

- **Questionnaire** - definicja (struktura) jednej wersji formularza: arkusze, pola, typy odpowiedzi i opcje wyboru,
- **QuestionnaireResponse** - jedno wypełnienie formularza (sesja formularza) z odpowiedziami, powiązane z pacjentem, wizytą i autorem.

Formularze tworzy użytkownik w aplikacji Medfile; API udostępnia je tylko do odczytu. Wypełnienia API odczytuje, wyszukuje i drukuje (PDF), a także zapisuje i poprawia - patrz [Zapis wypełnień formularzy](./Przypadki-użycia-formularze-zapis.md#zapis-wypełnień-formularzy). Każde wypełnienie jest jednym zasobem QuestionnaireResponse - dotyczy to jednakowo formularzy wizyty, formularzy pacjenta i formularzy Medsign.

Wszystkie operacje obsługują formaty JSON i XML. Przykłady poniżej podano w formacie JSON, przykłady XML dostępne są w dokumentacji online Swagger UI ([https://medfile-api.uat.rstat.pl/fhirdoc](https://medfile-api.uat.rstat.pl/fhirdoc)).

> ![FHIR logo](https://fhir.org/assets/images/HL7_FHIR-stacked_1_0_0.png)
> __Dokumentacja zasobów FHIR__
>- Questionnaire - [https://www.hl7.org/fhir/questionnaire.html](https://www.hl7.org/fhir/questionnaire.html)
>- QuestionnaireResponse - [https://www.hl7.org/fhir/questionnaireresponse.html](https://www.hl7.org/fhir/questionnaireresponse.html)
>- DocumentReference - [https://www.hl7.org/fhir/documentreference.html](https://www.hl7.org/fhir/documentreference.html)

# Spis treści

- [Formularze](#formularze)
- [Spis treści](#spis-treści)
- [Wersje formularza](#wersje-formularza)
- [Questionnaire - struktura formularza](#questionnaire---struktura-formularza)
  - [Pola zasobu Questionnaire](#pola-zasobu-questionnaire)
  - [Status formularza](#status-formularza)
  - [Rozszerzenia formularza](#rozszerzenia-formularza)
  - [Arkusze i pola formularza](#arkusze-i-pola-formularza)
  - [Typy pól](#typy-pól)
  - [Rozszerzenia pola](#rozszerzenia-pola)
  - [Pola złożone](#pola-złożone)
  - [Pobieranie formularza](#pobieranie-formularza)
  - [Wyszukiwanie formularzy](#wyszukiwanie-formularzy)
- [QuestionnaireResponse - wypełniony formularz](#questionnaireresponse---wypełniony-formularz)
  - [Pola zasobu QuestionnaireResponse](#pola-zasobu-questionnaireresponse)
  - [Odbiorca formularza Medsign](#odbiorca-formularza-medsign)
  - [Odpowiedzi](#odpowiedzi)
  - [Odpowiedzi kodowane](#odpowiedzi-kodowane)
  - [Pobieranie wypełnionego formularza](#pobieranie-wypełnionego-formularza)
  - [Wyszukiwanie wypełnionych formularzy](#wyszukiwanie-wypełnionych-formularzy)
  - [Wydruk wypełnionego formularza](#wydruk-wypełnionego-formularza)
- [Formularze systemowe](#formularze-systemowe)
- [Operacje nieobsługiwane](#operacje-nieobsługiwane)

# Wersje formularza

Formularze Medfile są wersjonowane. Zapisanie zmian w formularzu tworzy jego nową wersję, a poprzednia wersja przechodzi do historii. Każda wersja jest osobnym zasobem Questionnaire:

| Pole | Wersje formularza |
|---|---|
| `id` | inne dla każdej wersji |
| `url` | inny dla każdej wersji, `http://www.medfile.pl/fhir/Questionnaire/{id}` |
| `identifier` | wspólny dla wszystkich wersji formularza; po nim wyszukasz wszystkie wersje |
| `version` | numer wersji (liczba) |

Wypełniony formularz (QuestionnaireResponse) wskazuje dokładnie tę wersję, na której go wypełniono (`questionnaire` = `url` tej wersji), dlatego starsza odpowiedź zawsze odpowiada strukturze, na której powstała - także po zmianie formularza.

Pola formularza i arkusze zachowują `linkId` w kolejnych wersjach formularza, więc odpowiedzi do różnych wersji można zestawiać po `linkId`. Wersje utworzone przed udostępnieniem formularzy w API mogą mieć różne `linkId` tego samego pola.

# Questionnaire - struktura formularza

## Pola zasobu Questionnaire

| Pole | Opis |
|---|---|
| `id` | identyfikator wersji formularza (UUID) |
| `url` | adres kanoniczny wersji formularza, `http://www.medfile.pl/fhir/Questionnaire/{id}`, patrz [Wersje formularza](#wersje-formularza) |
| `identifier` | identyfikator formularza, `system` = `http://www.medfile.pl/fhir/NamingSystem/questionnaire-entity`; wspólny dla wszystkich wersji |
| `version` | numer wersji formularza |
| `title` | nazwa formularza |
| `description` | opis formularza |
| `status` | status wersji formularza, patrz [Status formularza](#status-formularza) |
| `publisher` | imię i nazwisko użytkownika, który dodał formularz; odwołanie do lekarza w rozszerzeniu `questionnaire-publisher` (patrz [Rozszerzenia formularza](#rozszerzenia-formularza)); formularze systemowe nie mają tego pola |
| `useContext` | rodzaj formularza: `code` = `questionnaire-context` (`system` = `http://www.medfile.pl/fhir/CodeSystem/usage-context-type`), `valueCodeableConcept` ze słownika `system` = `http://www.medfile.pl/fhir/CodeSystem/questionnaire-context`: `visit` - formularz wizyty, `form` - formularz pacjenta, `medsign` - formularz Medsign, `other` - inny; formularz bez rodzaju nie ma tego pola |
| `code` | kategoria formularza, `system` = `http://www.medfile.pl/fhir/CodeSystem/entity-category`, `code` = UUID kategorii (patrz [Słowniki](./Przypadki-użycia-słowniki.md#słowniki)) |
| `item` | arkusze i pola formularza, patrz [Arkusze i pola formularza](#arkusze-i-pola-formularza) |

Pola bez wartości są pomijane - zasób nie zawiera pustych napisów ani pustych elementów.

## Status formularza

| Status FHIR | Wersja formularza w Medfile |
|---|---|
| `active` | aktualna, aktywna wersja formularza |
| `retired` | wersja historyczna (zastąpiona nowszą) albo formularz usunięty w aplikacji Medfile |
| `draft` | wersja robocza |
| `unknown` | formularz nieaktywny |

Formularz usunięty w aplikacji Medfile nadal można odczytać (ze statusem `retired`), ponieważ mogą go wskazywać wcześniejsze wypełnienia.

## Rozszerzenia formularza

Adresy rozszerzeń mają postać `http://www.medfile.pl/fhir/StructureDefinition/{nazwa}`. Rozszerzenia typu `valueCoding` używają słownika `system` = `http://www.medfile.pl/fhir/CodeSystem/{nazwa}` (nazwa jak rozszerzenia).

| Nazwa | Element | Typ wartości | Opis |
|---|---|---|---|
| `questionnaire-owner` | Questionnaire | valueCoding | właściciel formularza: `system` - formularz systemowy Medfile (patrz [Formularze systemowe](#formularze-systemowe)), `account` - formularz konta |
| `questionnaire-publisher` | `publisher` | valueReference | użytkownik, który dodał formularz, `Practitioner/{uuid}` |

## Arkusze i pola formularza

Pole `item` odzwierciedla układ formularza w aplikacji Medfile:

- **Arkusz** (strona formularza) to element `item` typu `group` z tytułem arkusza w polu `text` i rozszerzeniem `http://hl7.org/fhir/StructureDefinition/questionnaire-itemControl` o kodzie `page`. Arkusz bez tytułu ma tytuł `Strona {numer}`. Arkusze występują w kolejności z aplikacji.
- **Pola** formularza znajdują się w elemencie `item` swojego arkusza, w kolejności z aplikacji. Pola nieprzypisane do żadnego arkusza występują na końcu, bezpośrednio w `Questionnaire.item`.

| Pole elementu | Opis |
|---|---|
| `linkId` | identyfikator pola lub arkusza (UUID), unikalny w formularzu i zachowywany w kolejnych wersjach. Pola złożone mają elementy podrzędne o `linkId` w postaci `{linkId pola}.{klucz}`, patrz [Pola złożone](#pola-złożone). |
| `text` | tytuł pola (bez znaczników HTML) |
| `type` | typ odpowiedzi, patrz [Typy pól](#typy-pól) |
| `required` | `true` - pole wymagane (nigdy pole usunięte w aplikacji Medfile, `inactive`) |
| `repeats` | `true` - pole przyjmuje wiele odpowiedzi |
| `answerOption` | opcje pola wyboru (`valueString` = etykieta opcji). Opcje nie mają kodów - odpowiedź zawiera etykietę wybranej opcji. |
| `answerConstraint` | `optionsOrString` - pole leku (lek spoza słownika podawany jest tekstem) |
| `initial` | wartość domyślna pola tekstowego |
| `code` | kod LOINC elementu podrzędnego pola złożonego (np. ciąża, grupa krwi), `system` = `http://loinc.org` |
| `extension` | rozszerzenia pola, patrz [Rozszerzenia pola](#rozszerzenia-pola) |

## Typy pól

Typ pola Medfile podawany jest w rozszerzeniu `questionnaire-item-field-type`, a typ odpowiedzi FHIR w polu `type`.

| Typ pola Medfile | `type` | Uwagi |
|---|---|---|
| `input` - pole tekstowe | `string` | |
| `text` - obszar tekstowy | `text` | |
| `inscription` - napis, `recommendations` - zalecenia | `text` | |
| `date` - data | `date` | |
| `time` - godzina | `time` | |
| `number` - liczba | `decimal` | `minValue`/`maxValue`, gdy pole ma zakres |
| `slider` - suwak | `decimal` | itemControl `slider`, `minValue`/`maxValue` |
| `select` - lista wyboru | `string` | `answerOption`, itemControl `drop-down` |
| `checkbox` - pola wyboru | `string` | `answerOption`; wielokrotny wybór: itemControl `check-box` i `repeats`, jednokrotny: itemControl `radio-button` |
| `upload` - załącznik | `reference` | `repeats`; odpowiedź wskazuje załącznik pacjenta (DocumentReference) |
| `pencil` - rysunek, `signature` - podpis, `physiotherapist` - diagram fizjoterapeutyczny | `attachment` | |
| `icd10` - rozpoznanie ICD-10 | `coding` | `repeats`, itemControl `autocomplete` |
| `icf10` - klasyfikacja ICF | `coding` | `repeats`, itemControl `autocomplete` |
| `procedure` - procedura ICD-9 | `coding` | `repeats`, itemControl `autocomplete` |
| `lactation` - laktacja | `coding` | `repeats`, itemControl `autocomplete` |
| `drug` - lek | `coding` | `repeats`, itemControl `autocomplete`, `answerConstraint` = `optionsOrString` |
| `pregnancy` - ciąża, `blood-type` - grupa krwi, `allergy-intolerance` - alergia, `vision-prescription` - recepta okularowa, `goa-items` - pozycje GOA, `dental-id`, `dental-2-id` - diagram zębów | `group` | elementy podrzędne, patrz [Pola złożone](#pola-złożone) |
| `title` - tytuł, `html-preview` - treść HTML | `display` | pole bez odpowiedzi |
| `other` - pozostałe typy | `text` | |

Rozszerzenia itemControl mają adres `http://hl7.org/fhir/StructureDefinition/questionnaire-itemControl` i kod ze słownika `http://hl7.org/fhir/questionnaire-item-control`. Zakres pola liczbowego podawany jest w rozszerzeniach `http://hl7.org/fhir/StructureDefinition/minValue` i `http://hl7.org/fhir/StructureDefinition/maxValue` (`valueDecimal`).

Lista typów pól może się rozszerzać - integracja nie powinna odrzucać formularza z nieznanym typem pola.

## Rozszerzenia pola

| Nazwa | Typ wartości | Opis |
|---|---|---|
| `questionnaire-item-field-type` | valueCode | typ pola Medfile, patrz [Typy pól](#typy-pól) |
| `questionnaire-item-field-status` | valueCode | `active` - pole aktywne, `inactive` - pole usunięte w aplikacji Medfile; pozostaje w formularzu, ponieważ mogą je zawierać wcześniejsze wypełnienia |
| `questionnaire-item-rows` | valueInteger | wiersz układu formularza: pola o tej samej wartości aplikacja Medfile wyświetla obok siebie, w jednym wierszu, w kolejności elementów `item`. Wartość służy tylko do grupowania pól i nie jest numerem wiersza. Pole bez tego rozszerzenia zajmuje osobny wiersz. |
| `questionnaire-item-collapsible` | valueBoolean | `true` - pole rozwijane: w aplikacji Medfile użytkownik może je zwinąć i rozwinąć; pomijane dla pozostałych pól |
| `questionnaire-item-highlight` | valueBoolean | `true` - pole wyróżnione; pomijane dla pól niewyróżnionych |

Adresy rozszerzeń mają postać `http://www.medfile.pl/fhir/StructureDefinition/{nazwa}`.

## Pola złożone

Niektóre pola Medfile przechowują kilka wartości. W Questionnaire mają one elementy podrzędne (`item.item`) o `linkId` w postaci `{linkId pola}.{klucz}`.

**Pola z uzupełnieniem odpowiedzi** - rozpoznanie, procedura, lek, laktacja - mają typ `coding`, a ich elementy podrzędne (typ `text`) opisują każdą odpowiedź z osobna (w QuestionnaireResponse znajdują się pod odpowiedzią, w `answer.item`):

| Typ pola | Klucze elementów podrzędnych |
|---|---|
| `icd10`, `icf10`, `lactation` | `comment` - komentarz, `status` - status kliniczny (kod słownika P1 `PLConditionClinicalStatusCodes`, np. `active`, `inactive`), `body_site` - strona ciała (kod słownika P1 `PLMedicalEventDiagnosisBodySite`, np. `left`, `right`, `both`) |
| `procedure` | `result` - wynik, `comment` - komentarz |
| `drug` | `dose` - dawkowanie, `percent` - odpłatność, `amount` - ilość, `period` - okres, `comment` - komentarz |

**Pola typu `group`** mają elementy podrzędne z wartościami (w QuestionnaireResponse w `item.item`):

| Typ pola | Klucze elementów podrzędnych |
|---|---|
| `pregnancy` | `observationStatus` (coding), `pregnancyStatus` (coding, LOINC `82810-3`), `11778-8`, `11779-6`, `11780-4` (date, kody LOINC o tych numerach), `multiple` (boolean, LOINC `45371-2`), `terminationOfPregnancy` (coding) |
| `blood-type` | `bloodGroup` (coding, LOINC `882-1`) |
| `allergy-intolerance` | `clinicalStatus`, `allergyType`, `allergyCategory`, `allergyCode`, `allergyReaction` (coding), `recordedDate` (dateTime), `allergyNote` (text) |
| `vision-prescription` | grupy `far` (daleko) i `near` (blisko), w każdej grupy `right` (oko prawe) i `left` (oko lewe) z wartościami `sphere`, `cylinder`, `axis`, `addition`, `prism_amount`, `prism_base`, `add` (PD) (string) |
| `goa-items` | powtarzana grupa `position` z wartościami `qty`, `goa_name`, `goa_code`, `factor`, `vat_rate`, `gross_price`, `total_value_gross` |
| `dental-id`, `dental-2-id` | powtarzana grupa `tooth` z wartościami `tooth.id` (numer zęba) i `tooth.state` (stany zęba, powtarzane) |

`linkId` elementu zagnieżdżonego zawiera całą ścieżkę, np. `{linkId pola}.far.right.sphere`.

## Pobieranie formularza

```
GET /fhir/Questionnaire/{id}
Accept: application/fhir+json
```

Dla formularza spoza zautoryzowanego konta albo nieistniejącego serwer zwraca kod `400 Bad Request`. Formularze systemowe Medfile może odczytać każde konto (patrz [Formularze systemowe](#formularze-systemowe)).

Przykład odpowiedzi JSON (formularz z jednym arkuszem):
```json
{
    "resourceType": "Questionnaire",
    "id": "00000000-0000-4000-8000-000000000301",
    "extension": [
        {
            "url": "http://www.medfile.pl/fhir/StructureDefinition/questionnaire-owner",
            "valueCoding": { "system": "http://www.medfile.pl/fhir/CodeSystem/questionnaire-owner", "code": "account" }
        }
    ],
    "url": "http://www.medfile.pl/fhir/Questionnaire/00000000-0000-4000-8000-000000000301",
    "identifier": [
        { "system": "http://www.medfile.pl/fhir/NamingSystem/questionnaire-entity", "value": "00000000-0000-4000-8000-000000000300" }
    ],
    "version": "3",
    "title": "Wywiad ogólny",
    "status": "active",
    "publisher": "Jan Przykładowy",
    "_publisher": {
        "extension": [
            {
                "url": "http://www.medfile.pl/fhir/StructureDefinition/questionnaire-publisher",
                "valueReference": { "reference": "Practitioner/00000000-0000-4000-8000-000000000011" }
            }
        ]
    },
    "useContext": [
        {
            "code": { "system": "http://www.medfile.pl/fhir/CodeSystem/usage-context-type", "code": "questionnaire-context" },
            "valueCodeableConcept": { "coding": [ { "system": "http://www.medfile.pl/fhir/CodeSystem/questionnaire-context", "code": "visit" } ] }
        }
    ],
    "item": [
        {
            "extension": [
                {
                    "url": "http://hl7.org/fhir/StructureDefinition/questionnaire-itemControl",
                    "valueCodeableConcept": { "coding": [ { "system": "http://hl7.org/fhir/questionnaire-item-control", "code": "page" } ] }
                }
            ],
            "linkId": "00000000-0000-4000-8000-000000000401",
            "text": "Wywiad",
            "type": "group",
            "item": [
                {
                    "extension": [
                        { "url": "http://www.medfile.pl/fhir/StructureDefinition/questionnaire-item-field-type", "valueCode": "input" },
                        { "url": "http://www.medfile.pl/fhir/StructureDefinition/questionnaire-item-field-status", "valueCode": "active" }
                    ],
                    "linkId": "00000000-0000-4000-8000-000000000402",
                    "text": "Powód wizyty",
                    "type": "string",
                    "required": true
                },
                {
                    "extension": [
                        { "url": "http://www.medfile.pl/fhir/StructureDefinition/questionnaire-item-field-type", "valueCode": "checkbox" },
                        { "url": "http://www.medfile.pl/fhir/StructureDefinition/questionnaire-item-field-status", "valueCode": "active" },
                        {
                            "url": "http://hl7.org/fhir/StructureDefinition/questionnaire-itemControl",
                            "valueCodeableConcept": { "coding": [ { "system": "http://hl7.org/fhir/questionnaire-item-control", "code": "check-box" } ] }
                        }
                    ],
                    "linkId": "00000000-0000-4000-8000-000000000403",
                    "text": "Objawy",
                    "type": "string",
                    "repeats": true,
                    "answerOption": [
                        { "valueString": "Gorączka" },
                        { "valueString": "Kaszel" },
                        { "valueString": "Ból głowy" }
                    ]
                },
                {
                    "extension": [
                        { "url": "http://www.medfile.pl/fhir/StructureDefinition/questionnaire-item-field-type", "valueCode": "icd10" },
                        { "url": "http://www.medfile.pl/fhir/StructureDefinition/questionnaire-item-field-status", "valueCode": "active" },
                        {
                            "url": "http://hl7.org/fhir/StructureDefinition/questionnaire-itemControl",
                            "valueCodeableConcept": { "coding": [ { "system": "http://hl7.org/fhir/questionnaire-item-control", "code": "autocomplete" } ] }
                        }
                    ],
                    "linkId": "00000000-0000-4000-8000-000000000404",
                    "text": "Rozpoznanie",
                    "type": "coding",
                    "repeats": true,
                    "item": [
                        { "linkId": "00000000-0000-4000-8000-000000000404.comment", "text": "comment", "type": "text" },
                        { "linkId": "00000000-0000-4000-8000-000000000404.status", "text": "clinical status", "type": "text" },
                        { "linkId": "00000000-0000-4000-8000-000000000404.body_site", "text": "body site", "type": "text" }
                    ]
                }
            ]
        }
    ]
}
```

## Wyszukiwanie formularzy

Operacja pobiera listę wersji formularzy zautoryzowanego konta oraz [formularzy systemowych](#formularze-systemowe).

Domyślnie (bez parametrów `_id`, `identifier`, `url` i `status`) zwracane są wersje aktywne i historyczne (statusy `active` i `retired`) - bez wersji roboczych i formularzy nieaktywnych. Wersje robocze i nieaktywne można wyszukać parametrami `status`, `_id`, `url` lub `identifier`.

Wszystkie wersje formularza:

```
POST /fhir/Questionnaire/_search?identifier={identyfikator formularza}
Content-Type: application/fhir+json;fhirVersion=5.0
Accept: application/fhir+json
```

Jedna, wskazana wersja formularza:

```
POST /fhir/Questionnaire/_search?url=http://www.medfile.pl/fhir/Questionnaire/{identyfikator wersji}
Content-Type: application/fhir+json;fhirVersion=5.0
Accept: application/fhir+json
```

Aktywne formularze wizyty:

```
POST /fhir/Questionnaire/_search?status=active&context=visit&_page=1&_count=20
Content-Type: application/fhir+json;fhirVersion=5.0
Accept: application/fhir+json
```

#### Obsługiwane parametry wyszukiwania Questionnaire

Poniższa tabela obejmuje aktualnie obsługiwane parametry wyszukiwania. Parametry można łączyć; każdy parametr przyjmuje jedną wartość. Parametr spoza listy zwraca kod `400 Bad Request`.

| Nazwa | Opis | Komparatory |
|---|---|---|
| _page | numer strony wyników wyszukiwania (domyślnie 1, maksymalnie 100) | - |
| _count | ilość wyników wyszukiwania na stronę (domyślnie 5, maksymalnie 100); `_count=0` zwraca tylko liczbę wyników (`total`) | - |
| _id | identyfikator wersji formularza (UUID); wartość, która nie jest UUID, zwraca kod `400 Bad Request` | - |
| url | adres kanoniczny wersji formularza (pole `url`) - ta wersja; `{url}\|{version}` - ta wersja, jeśli ma ten numer. Nieznany adres, adres innego serwera lub wersja niebędąca liczbą dają pusty wynik. Wszystkie wersje formularza zwraca `identifier`. | - |
| identifier | identyfikator formularza: wartość pola `identifier.value` albo `{system}\|{value}` z systemem `http://www.medfile.pl/fhir/NamingSystem/questionnaire-entity` - wszystkie wersje; inny system daje pusty wynik | - |
| status | status wersji formularza: `active`, `retired`, `draft`, `unknown` | - |
| title | nazwa formularza (pełna, dokładna) | - |
| description | opis formularza (pełny, dokładny) | - |
| context | rodzaj formularza: `visit`, `form`, `medsign`, `other` (kod z pola `useContext`) | - |

Kolejność wyników nie jest określona - aby uporządkować wersje formularza, sortuj je po polu `version`.

# QuestionnaireResponse - wypełniony formularz

## Pola zasobu QuestionnaireResponse

| Pole | Opis |
|---|---|
| `id` | identyfikator wypełnienia (UUID) |
| `questionnaire` | wersja formularza, na której wypełniono formularz: jej adres kanoniczny (pole `url` wersji), np. `http://www.medfile.pl/fhir/Questionnaire/00000000-0000-4000-8000-000000000301` |
| `status` | zawsze `completed` |
| `subject` | pacjent, `Patient/{uuid}` |
| `encounter` | wizyta, na której wypełniono formularz, `Encounter/{uuid}`; tylko dla formularza wypełnionego na wizycie |
| `author` | użytkownik, który wypełnił formularz, `Practitioner/{uuid}`; pomijany, gdy użytkownik został usunięty |
| `authored` | data i godzina wypełnienia formularza |
| `item` | odpowiedzi, patrz [Odpowiedzi](#odpowiedzi) |
| `source` | formularz Medsign: osoba, do której wysłano formularz do wypełnienia - pacjent (`Patient/{uuid}`) albo jego rodzic lub przedstawiciel ustawowy (osadzony zasób RelatedPerson), patrz [Odbiorca formularza Medsign](#odbiorca-formularza-medsign) |

Pola `subject` i `encounter` występują tylko wtedy, gdy wypełnienie jest powiązane z pacjentem lub wizytą. Pola bez wartości są pomijane - zasób nie zawiera pustych napisów ani pustych elementów.

## Odbiorca formularza Medsign

Formularz Medsign wysyłany jest z aplikacji Medfile do wypełnienia pacjentowi albo jego rodzicowi lub przedstawicielowi ustawowemu. Odbiorca podawany jest w polu `source`:

| Odbiorca | `source` |
|---|---|
| pacjent | `Patient/{uuid}` - ten sam pacjent co w polu `subject` |
| przedstawiciel ustawowy | `#source` - zasób RelatedPerson osadzony w polu `contained`, relacja `GUARD` |
| rodzic (przedstawiciel prawny) | `#source` - zasób RelatedPerson osadzony w polu `contained`, relacja `PRN` |

Osadzony zasób RelatedPerson zawiera tylko odwołanie do pacjenta (`patient`) i relację z pacjentem (`relationship`, `system` = `http://terminology.hl7.org/CodeSystem/v3-RoleCode`), bez danych osobowych odbiorcy. Formularz, który nie był wysyłany przez Medsign (np. wypełniony przez lekarza na wizycie), nie ma pola `source`.

```json
{
    "resourceType": "QuestionnaireResponse",
    "id": "00000000-0000-4000-8000-000000000502",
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
    "authored": "2026-12-18T14:12:40+01:00",
    "source": { "reference": "#source", "type": "RelatedPerson" }
}
```

## Odpowiedzi

Struktura `item` odpowiada strukturze Questionnaire: odpowiedzi na pola arkusza znajdują się w elemencie arkusza (`linkId` arkusza, bez `text`), a odpowiedzi na pola spoza arkuszy - na końcu. Arkusze bez żadnej odpowiedzi oraz pola bez odpowiedzi są pomijane. Każdy `linkId` w QuestionnaireResponse występuje w formularzu wskazanym w polu `questionnaire`, w tym samym arkuszu.

Typ wartości odpowiedzi wynika z typu pola (`type` w Questionnaire):

| `type` pola | Odpowiedź |
|---|---|
| `string`, `text` | `valueString`; dla pól wyboru - etykieta wybranej opcji, jedna odpowiedź na każdą zaznaczoną opcję |
| `date` | `valueDate` (`RRRR-MM-DD`) |
| `time` | `valueTime` |
| `decimal` | `valueDecimal` |
| `attachment` | `valueAttachment` - rysunek lub podpis jako obraz (`contentType` i `data` w Base64) |
| `reference` | `valueReference` - załącznik pacjenta, `DocumentReference/{uuid}` (patrz [Załączniki](./Przypadki-uzycia-załączniki.md#załączniki)); załączniki usunięte są pomijane |
| `coding` | `valueCoding`, patrz [Odpowiedzi kodowane](#odpowiedzi-kodowane) |
| `group` | elementy podrzędne w `item.item`, patrz [Pola złożone](#pola-złożone) |
| `display` | brak odpowiedzi |

## Odpowiedzi kodowane

Rozpoznania, procedury, leki i laktacja zapisane w formularzu podawane są jako `valueCoding` - każda pozycja jako osobna odpowiedź (`answer`):

| Typ pola | `system` | `code` / `display` |
|---|---|---|
| `icd10` | `http://hl7.org/fhir/sid/icd-10` | kod i nazwa rozpoznania ICD-10 |
| `icf10` | `http://hl7.org/fhir/sid/icf` | kod i nazwa ICF |
| `procedure` | `urn:oid:2.16.840.1.113883.3.4424.11.2.6` (ICD-9 PL) | kod i nazwa procedury |
| `lactation` | `http://hl7.org/fhir/sid/icd-10` | kod i nazwa rozpoznania ICD-10 |
| `drug` | `urn:oid:1.3.160` (GTIN) | kod EAN i nazwa leku z postacią, opakowaniem i dawką; lek bez kodu EAN podawany jest jako `valueString` z tą nazwą |

Każda odpowiedź ma `id` - identyfikator pozycji w Medfile; poprawianie wypełnienia (PUT) zachowuje pozycję wskazaną tym identyfikatorem.

Komentarz, status kliniczny i strona ciała rozpoznania, wynik procedury i dane leku (dawkowanie, odpłatność, ilość, okres) znajdują się w elementach podrzędnych odpowiedzi (`answer.item`, `valueString`), o `linkId` w postaci `{linkId pola}.{klucz}` - patrz [Pola złożone](#pola-złożone).

Elementy podrzędne pól typu `group` (ciąża, grupa krwi, alergia) używają kodów LOINC (`http://loinc.org`), SNOMED CT (`http://snomed.info/sct`) oraz słowników HL7 (np. `http://hl7.org/fhir/observation-status`, `http://hl7.org/fhir/allergy-intolerance-type`, `http://hl7.org/fhir/allergy-intolerance-category`).

## Pobieranie wypełnionego formularza

```
GET /fhir/QuestionnaireResponse/{id}
Accept: application/fhir+json
```

Dla wypełnienia spoza zautoryzowanego konta, usuniętego albo nieistniejącego serwer zwraca kod `400 Bad Request`. Wypełnienia formularza usuniętego w aplikacji Medfile oraz wypełnienia starszych wersji formularza pozostają dostępne.

Przykład odpowiedzi JSON:
```json
{
    "resourceType": "QuestionnaireResponse",
    "id": "00000000-0000-4000-8000-000000000501",
    "questionnaire": "http://www.medfile.pl/fhir/Questionnaire/00000000-0000-4000-8000-000000000301",
    "status": "completed",
    "subject": { "reference": "Patient/00000000-0000-4000-8000-000000000001" },
    "encounter": { "reference": "Encounter/00000000-0000-4000-8000-000000000021" },
    "authored": "2026-12-18T10:42:17+01:00",
    "author": { "reference": "Practitioner/00000000-0000-4000-8000-000000000011" },
    "item": [
        {
            "linkId": "00000000-0000-4000-8000-000000000401",
            "item": [
                {
                    "linkId": "00000000-0000-4000-8000-000000000402",
                    "answer": [ { "valueString": "Kontrola" } ]
                },
                {
                    "linkId": "00000000-0000-4000-8000-000000000403",
                    "answer": [ { "valueString": "Gorączka" }, { "valueString": "Kaszel" } ]
                },
                {
                    "linkId": "00000000-0000-4000-8000-000000000404",
                    "answer": [
                        {
                            "id": "00000000-0000-4000-8000-000000000601",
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

## Wyszukiwanie wypełnionych formularzy

Operacja pobiera listę wypełnień formularzy zautoryzowanego konta. Wyszukiwanie wymaga parametru `patient`, `encounter` albo `_id` - bez żadnego z nich serwer zwraca kod `400 Bad Request` (`Search requires the patient, encounter or _id parameter.`).

Formularze wypełnione dla pacjenta:

```
POST /fhir/QuestionnaireResponse/_search?patient=Patient/{uuid pacjenta}&_page=1&_count=20
Content-Type: application/fhir+json;fhirVersion=5.0
Accept: application/fhir+json
```

Formularze wypełnione na wizycie:

```
POST /fhir/QuestionnaireResponse/_search?encounter=Encounter/{uuid wizyty}
Content-Type: application/fhir+json;fhirVersion=5.0
Accept: application/fhir+json
```

Wypełnienia jednej wersji formularza przez pacjenta od 18 do 31 grudnia 2026:

```
POST /fhir/QuestionnaireResponse/_search?patient=Patient/{uuid pacjenta}&questionnaire=http://www.medfile.pl/fhir/Questionnaire/{identyfikator wersji}&authored=ge2026-12-18&authored=le2026-12-31
Content-Type: application/fhir+json;fhirVersion=5.0
Accept: application/fhir+json
```

#### Obsługiwane parametry wyszukiwania QuestionnaireResponse

Poniższa tabela obejmuje aktualnie obsługiwane parametry wyszukiwania. Parametry można łączyć; każdy parametr przyjmuje jedną wartość. Parametr spoza listy zwraca kod `400 Bad Request`.

| Nazwa | Opis | Komparatory |
|---|---|---|
| _page | numer strony wyników wyszukiwania (domyślnie 1, maksymalnie 100) | - |
| _count | ilość wyników wyszukiwania na stronę (domyślnie 5, maksymalnie 100); `_count=0` zwraca tylko liczbę wyników (`total`) | - |
| _id | identyfikator wypełnienia (UUID) | - |
| patient | pacjent w postaci `Patient/{uuid}` albo `{uuid}`; także `patient._id={uuid}` | - |
| encounter | wizyta w postaci `Encounter/{uuid}` albo `{uuid}`; także `encounter._id={uuid}` | - |
| questionnaire | wersja formularza: adres kanoniczny wersji (pole `url` formularza) albo identyfikator wersji w postaci `Questionnaire/{uuid}`, `{uuid}` lub `questionnaire._id={uuid}`. Nieznana wersja daje pusty wynik. Wypełnienia wszystkich wersji formularza: wyszukaj wersje po `identifier` (Questionnaire) i wypełnienia osobno dla każdej wersji. | - |
| authored | data wypełnienia w formacie `RRRR-MM-DD` | eq, ne, ge, le, gt, lt |

Aby wyszukać wypełnienia z okresu, powtórz parametr: `authored=ge2026-12-18&authored=le2026-12-31`. Podawaj datę bez godziny.

Wartość w niepoprawnym formacie (np. identyfikator, który nie jest UUID, odwołanie do zasobu innego typu) zwraca kod `400 Bad Request`. Nieznany pacjent, wizyta lub wypełnienie dają pusty wynik. Kolejność wyników nie jest określona.

## Wydruk wypełnionego formularza

Operacja `$print` zwraca wydruk wypełnionego formularza w formacie PDF - taki sam jak wydruk formularza w aplikacji Medfile.

```
GET /fhir/QuestionnaireResponse/{id}/$print
Accept: application/fhir+json
```

Dla wypełnienia spoza zautoryzowanego konta albo nieistniejącego serwer zwraca kod `400 Bad Request`.

Odpowiedzią jest zasób DocumentReference z wydrukiem w polu `content.attachment`:

| Pole | Opis |
|---|---|
| `subject` | wypełniony formularz, `QuestionnaireResponse/{id}` |
| `content.attachment.contentType` | `application/pdf+base64` |
| `content.attachment.data` | plik PDF zakodowany w Base64 |
| `content.attachment.title` | nazwa pliku |
| `content.attachment.size` | rozmiar pliku PDF w bajtach |
| `content.attachment.hash` | skrót SHA-1 pliku PDF zakodowany w Base64 |

Przykład odpowiedzi JSON (zawartość pola `data` skrócona):
```json
{
    "resourceType": "DocumentReference",
    "status": "current",
    "subject": { "reference": "QuestionnaireResponse/00000000-0000-4000-8000-000000000501" },
    "content": [
        {
            "attachment": {
                "contentType": "application/pdf+base64",
                "data": "JVBERi0xLjQKJ...",
                "title": "QuestionnaireResponse_00000000-0000-4000-8000-000000000501_20261218104512.pdf",
                "size": 51874,
                "hash": "2jmj7l5rSw0yVb/vlWAYkK/YBwk="
            }
        }
    ]
}
```

# Formularze systemowe

Medfile udostępnia formularze systemowe, wspólne dla wszystkich kont (rozszerzenie `questionnaire-owner` = `system`). Formularze systemowe:

- są zwracane w wyszukiwaniu formularzy i można je odczytać z każdego konta,
- mogą być wypełniane na koncie - takie wypełnienia należą do konta pacjenta lub wizyty i są dostępne tylko dla tego konta; ich pole `questionnaire` wskazuje formularz systemowy.

# Operacje nieobsługiwane

Formularze są tylko do odczytu, a wypełnienia można dodawać (POST) i poprawiać (PUT) - patrz [Zapis wypełnień formularzy](./Przypadki-użycia-formularze-zapis.md#zapis-wypełnień-formularzy). Tworzenie i aktualizacja formularza (`POST`, `PUT /fhir/Questionnaire`), zmiana pojedynczych pól (PATCH), usuwanie, historia zmian (`_history`) oraz odczyt wersji zasobu (vread) zwracają kod `501 Not Implemented`. Kolejne wersje formularza są osobnymi zasobami - patrz [Wersje formularza](#wersje-formularza).
