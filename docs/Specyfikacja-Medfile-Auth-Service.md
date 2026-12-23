# Autoryzacja w Medfile API (FHIR)

Każde żądanie do Medfile API (FHIR) wymaga tokenu dostępu (child token), który wydaje Medfile Auth Service. Ta strona opisuje tylko to, co dotyczy Medfile API (FHIR). Wspólne kroki są w dokumentacji [Medfile Auth Service API](https://github.com/biostatteam/medfile-auth):

- [wygenerowanie i wgranie klucza publicznego](https://github.com/biostatteam/medfile-auth/blob/main/Wprowadzenie.md#klucz-publiczny),
- [budowa master tokenu i pobranie child tokenu](https://github.com/biostatteam/medfile-auth/blob/main/Tokeny.md),
- [kody odpowiedzi i najczęstsze błędy](https://github.com/biostatteam/medfile-auth/blob/main/Tokeny.md#kody-odpowiedzi).

Otwieranie aplikacji Medfile bez logowania opisuje strona [Logowanie do Medfile](https://github.com/biostatteam/medfile-auth/blob/main/Logowanie-do-Medfile.md).

## Krok 1: Master token dla Medfile API (FHIR)

W polu `sub` master tokenu podaj domenę Medfile API (FHIR), bez `https://` i bez `/fhir`:

```json
{
  "iss": "<UUID konta>",
  "aud": "<authDomain>/api/auth/v1/token",
  "sub": "login::<UUID użytkownika lub konta>::<apiDomain>",
  "iat": 1798016400,
  "exp": 1798016520
}
```

Medfile API (FHIR) przyjmuje wyłącznie identyfikatory w formacie UUID. Identyfikatory liczbowe są odrzucane.

## Krok 2: Child token w żądaniach

Child token pobrany z Auth Service umieść w nagłówku każdego żądania:

`Authorization: Bearer <child token>`

Child token jest ważny krótko. Gdy wygaśnie, pobierz nowy z Auth Service.

## Testowanie w SwaggerUI

Child token można wykorzystać do żądań testowych na stronie dokumentacji SwaggerUI, dostępnej w domenie Medfile API (FHIR): `https://<apiDomain>/fhirdoc`

Strona jest zabezpieczona metodą HTTP Basic. Aby otrzymać dane dostępowe, proszę wysłać wniosek na adres integracja@medfile.pl.

## Najczęstsze błędy

- W `sub` podano domenę aplikacji Medfile zamiast domeny Medfile API (FHIR).
- W nagłówku żądania do Medfile API (FHIR) wysłano master token zamiast child tokenu.
- Child token wygasł.
