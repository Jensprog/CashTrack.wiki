> ## Testrapport iteration 2

**Datum:** 25 april 2025\
**Gitlab-commit:** [7771bb15](https://gitlab.lnu.se/1dv613/student/jk224vx/projects/cashtrack/-/commit/7771bb15c171edd8b5f1b1fb4374712c6d2ddbc1)\
**Referens till testplan:** [Se Testspecifikation dokument](https://gitlab.lnu.se/1dv613/student/jk224vx/project/-/wikis/Testning/Testspecifikation)

## Testmiljö

* **Operativsystem:** MacOS
* **Webbläsare:** Firefox 136.0.2
* **Backend:** Next.js 15.3.0 utvecklingsserver
* **Databas:** MySQL 3.14.0 via Docker-container
* **API-testning:** Postman

## Testade användarfall och resultat

### Transaktionshantering(TC4.x, TC5.x)

| Test-ID | Namn | Status | Kommentar |
|---------|------|--------|-----------|
| TC4.1 | Skapa "Lägga till inkomst" | GODKÄNT | Inkomst lades till med korrekt belopp, valuta och beskrivning av inkomst samt datum. Databasen lagrar inkomsten korrekt och kopplas till korrekt användar-ID |
| TC4.2 | Skapa "Lägga till utgift" | GODKÄNT | Utgift lades till med korrekt belopp, valuta och beskrivning av utgift samt datum. Databasen lagrar utgiften korrekt och kopplas till korrekt användar-ID |
| TC4.3 | "Lägga till transaktion med ogiltigt belopp" | GODKÄNT | Både inkomst och utgift lades till med "abc" som belopp och förväntat felmeddelande "Belopp måste vara ett nummer" presenterades. |
| TC5.1 | "Redigera inkomst" | GODKÄNT | Inkomst redigerades från 25000 kr till 26000 kr och uppdaterades korrekt i databasen. |
| TC5.2 | "Redigera utgift" | GODKÄNT | Utgift redigerades från 100 kr till 150 kr och uppdaterades korrekt i databasen. |
| TC5.3 | "Radera inkomst" | GODKÄNT | Inkomst raderades från gränssnittet och databasen. |
| TC5.4 | "Radera utgift" | GODKÄNT | Utgift raderades från gränssnittet och databasen. |

### Ekonomisk översikt(TC8.x)

| Test-ID | Namn | Status | Kommentar |
|---------|------|--------|-----------|
| TC8.1 | Visa veckoöversikt | GODKÄNT | Skapade utgifter för datumen 2025-04-01 - 2025-04-08 och kontrollerade så rätt utgifter presenterades i listan och översikten. |
| TC8.2 | Visa månadsöversikt | GODKÄNT | Skapade utgifter för datumen 2025-03-26- 2025-04-25 för att kontrollera så utgifterna för de senaste 30 dagarna presenterades i listan och översikten. |
| TC8.3 | Visa översikt för datumintervall | GODKÄNT | Detta test godkändes genom ovanstående tester. |

### Säkerhets- och autentiseringstester(TC10.x)

| Test-ID | Namn | Status | Kommentar |
|---------|------|--------|-----------|
| TC10.1 | Verifiera HttpOnly cookies vid inloggning | GODKÄNT | Loggar in med användaruppgifter och kollar utvecklarverktyget för att kontrollera under "Storage" att tokens lagras i cookies |
| TC10.2 | Verifiera CSRF-token generering | GODKÄNT | CSRF-token lagras i sessionStorage och tas bort vid utloggning |
| TC10.3 | Försök komma åt skyddad route utan autentisering | GODKÄNT | Öppnar webbappen som oautentiserad(utloggad) användare och skriver /dashboard i URL och blir omdirigerad till /login |
| TC10.4 | Verifiera att HttpOnly cookies inte kan nås via JavaScript | GODKÄNT | Token visas ej i resultatet |

## Förbättringspunkter

Refaktorering:

1. Behöver refaktorera koden då jag tyckte det blev "kluddigt" och behöver säkerställa så jag följer SoC och SRP.
2. Jag hade behövt fixa autentiseringen innan jag gav mig på transaktionerna, det skapade förvirring och problem.

## Analys

1. Systemet känns ok just nu men jag får några errors till och från (påverkar inte funktionalitet dock) som behöver åtgärdas.