> Testrapporten är helt enkelt ett enkelt dokument som anger resultatet av ett systemtest eller samlar återkoppling från ett mer allmänt test av en slutanvändare eller kund. Testrapporterna blir en viktig input till iterationsplaneringen och måluppfyllning.
>
> Testrapporten bör innehålla:
>
> * Datum
> * Tydlig referens till vilken version av systemet som testats. Viktigt!
> * Tydlig referens till vilket systemtest som körs
> * Tydlig beskrivning av testmiljö
> * Lista av testfall och “pass/fail” status samt ev. kommentar
> * Lista med förbättringspunkter, vad som behöver förbättras och varför.
> * Analys med en beskrivning av känslan av systemet, känns det stabilt, skakigt, vilka delar är bra, vad behöver förbättras.
>
> ## Testrapport iteration 1

**Datum:** 18 april 2025\
**Gitlab-commit:** [8ca09a0e](https://gitlab.lnu.se/1dv613/student/jk224vx/projects/cashtrack/-/commit/8ca09a0eabd5c9b80adfe0c6e65a687e1f21fc25)\
**Referens till testplan:** [Se Testspecifikation dokument](https://gitlab.lnu.se/1dv613/student/jk224vx/project/-/wikis/Testning/Testspecifikation)

## Testmiljö

* **Operativsystem:** MacOS
* **Webbläsare:** Firefox 136.0.2
* **Backend:** Next.js 15.3.0 utvecklingsserver
* **Databas:** MySQL 3.14.0 via Docker-container
* **API-testning:** Postman

## Testade användarfall och resultat

### Användarhantering (TC1.x)

| Test-ID | Namn | Status | Kommentar |
|---------|------|--------|-----------|
| TC1.1 | Registrering med giltiga uppgifter | GODKÄNT | Användaren skapades korrekt i databasen. Lösenordet hashades säkert. |
| TC1.2 | Registrering med ogiltig e-post | GODKÄNT | Klientvalidering fungerade som förväntat med felmeddelande. |
| TC1.3 | Registrering med redan använd e-post | GODKÄNT | Server returnerade korrekt felkod 409 (Conflict) med passande felmeddelande. |
| TC2.1 | Inloggning med giltiga uppgifter | GODKÄNT | Användare loggas in och omdirigeras till startsidan (ej implementerad dashboard för inloggade användare ännu) |
| TC2.2 | Inloggning med ogiltiga uppgifter | GODKÄNT | Returnerar förväntat felmeddelande |
| TC2.3 | Inloggning med felaktigt lösenord | GODKÄNT | Returnerar förväntat felmeddelande |

### Säkerhet och GDPR (TC9.x)

| Test-ID | Namn | Status | Kommentar |
|---------|------|--------|-----------|
| TC9.1 | GDPR-meddelande vid registrering | GODKÄNT | Meddelande om datalagring visas vid registrering av konto. |

### Backend API-tester

| Test-ID | Namn | Status | Kommentar |
|---------|------|--------|-----------|
| UT1 | getUserByEmail med existerande användare | GODKÄNT | Användare hämtades korrekt från databasen. |
| UT2 | getUserByEmail med icke-existerande användare | GODKÄNT | null returnerades som förväntat. |
| UT3 | createUser | GODKÄNT | Användare skapades korrekt med unik ID. |

## Förbättringspunkter

Säkerhet:

1. Behöver implementera rateLimit vid registrering för att undvika brute-force attacker.
2. Behöver implementera faktisk integritetspolicy för användare att ta del av.