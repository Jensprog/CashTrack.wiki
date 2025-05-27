**Datum:** 22 maj 2025\
**Gitlab-commit:** b79e39e1\
**Referens till testplan:** [Se Testspecifikation dokument](https://gitlab.lnu.se/1dv613/student/jk224vx/project/-/wikis/Testning/Testspecifikation)

## Testmiljö

* **Operativsystem:** MacOS
* **Webbläsare:** Firefox 136.0.2
* **Backend:** Next.js 15.3.0 utvecklingsserver
* **Databas:** MySQL 3.14.0 via Docker-container
* **API-testning:** Postman
* **Automatiserade tester** Jest 29.7.0
* **Databas stresstest** Artillery 2.0.23

## Regressionstestning - Sammanställning av alla testfall

### Manuella testfall

| Test-ID | Testområde | Beskrivning | Status | Kommentar |
|---------|------------|-------------|--------|-----------|
| **Användarhantering** |  |  |  |  |
| TC1.1 | Registrering | Registrering med giltiga uppgifter | :white_check_mark: GODKÄNT | Användare skapas och sparas korrekt |
| TC1.2 | Registrering | Registrering med ogiltig e-post | :white_check_mark: GODKÄNT | Korrekt felmeddelande visas |
| TC1.3 | Registrering | Registrering med redan använd e-post | :white_check_mark: GODKÄNT | Duplikatkontroll fungerar |
| TC2.1 | Inloggning | Inloggning med giltiga uppgifter | :white_check_mark: GODKÄNT | Omdirigering till dashboard fungerar |
| TC2.2 | Inloggning | Inloggning med felaktig e-post | :white_check_mark: GODKÄNT | Säkerhetsmeddelande visas |
| TC2.3 | Inloggning | Inloggning med felaktigt lösenord | :white_check_mark: GODKÄNT | Säkerhetsmeddelande visas |
| **Transaktionshantering** |  |  |  |  |
| TC4.1 | Transaktioner | Lägga till inkomst | :white_check_mark: GODKÄNT | Sparas som positivt belopp |
| TC4.2 | Transaktioner | Lägga till utgift | :white_check_mark: GODKÄNT | Sparas som negativt belopp |
| TC4.3 | Transaktioner | Lägga till transaktion med ogiltigt belopp | :white_check_mark: GODKÄNT | Validering fungerar för "abc" input |
| TC5.1 | Transaktioner | Redigera inkomst | :white_check_mark: GODKÄNT | Uppdatering sparas korrekt |
| TC5.2 | Transaktioner | Redigera utgift | :white_check_mark: GODKÄNT | Uppdatering sparas korrekt |
| TC5.3 | Transaktioner | Radera inkomst | :white_check_mark: GODKÄNT | Borttagning med bekräftelse |
| TC5.4 | Transaktioner | Radera utgift | :white_check_mark: GODKÄNT | Borttagning med bekräftelse |
| **Kategorisering** |  |  |  |  |
| TC6.1 | Kategorier | Lägga till inkomst med kategori | :white_check_mark: GODKÄNT | Kategori sparas korrekt |
| TC6.2 | Kategorier | Lägga till utgift med kategori | :white_check_mark: GODKÄNT | Kategori sparas korrekt |
| TC7.1 | Kategorier | Skapa ny inkomstkategori | :white_check_mark: GODKÄNT | Kategorin blir tillgänglig |
| TC7.2 | Kategorier | Skapa ny utgiftskategori | :white_check_mark: GODKÄNT | Kategorin blir tillgänglig |
| TC7.3 | Kategorier | Redigera kategori | :white_check_mark: GODKÄNT | Namn och typ uppdateras |
| TC7.4 | Kategorier | Radera kategori | :white_check_mark: GODKÄNT | Borttagning med bekräftelse |
| **Ekonomisk översikt** |  |  |  |  |
| TC8.1 | Översikt | Visa veckoöversikt | :white_check_mark: GODKÄNT | Korrekt beräkning för 7 dagar |
| TC8.2 | Översikt | Visa månadsöversikt | :white_check_mark: GODKÄNT | Korrekt beräkning för 30 dagar |
| TC8.3 | Översikt | Visa översikt för datumintervall | :white_check_mark: GODKÄNT | Anpassad filtrering fungerar |
| **GDPR och säkerhet** |  |  |  |  |
| TC9.1 | GDPR | GDPR-meddelande vid registrering | :white_check_mark: GODKÄNT | Meddelande visas tydligt |
| **Budgetanalys** |  |  |  |  |
| TC10.1 | Budgetanalys | Visa utgiftsdiagram med kategoriserade utgifter | :white_check_mark: GODKÄNT | Cirkeldiagram renderas korrekt |
| TC10.2 | Budgetanalys | Visa utgiftsdiagram utan utgifter | :white_check_mark: GODKÄNT | Informativt meddelande visas |
| TC10.3 | Budgetanalys | Växla från beloppsvisning till procentvisning | :white_check_mark: GODKÄNT | Växling fungerar smidigt |
| TC10.4 | Budgetanalys | Växla från procentvisning till beloppsvisning | :white_check_mark: GODKÄNT | Växling fungerar smidigt |
| TC10.5 | Budgetanalys | Filtrera utgifter efter datumintervall | :white_check_mark: GODKÄNT | Filtrering uppdaterar diagram |
| TC10.6 | Budgetanalys | Återställa datumfilter | :white_check_mark: GODKÄNT | Filter rensas korrekt |
| TC10.7 | Budgetanalys | Visa detaljerad utgiftstabell | :white_check_mark: GODKÄNT | Tabell med korrekt formatering |
| TC10.8 | Budgetanalys | Verifiera samstämmighet mellan diagram och tabell | :white_check_mark: GODKÄNT | Data matchar mellan vyer |
| **Säkerhet och autentisering** |  |  |  |  |
| TC11.1 | Säkerhet | Verifiera HttpOnly cookies vid inloggning | :white_check_mark: GODKÄNT | JWT-token säkert lagrad |
| TC11.2 | Säkerhet | Verifiera CSRF-token generering | :white_check_mark: GODKÄNT | Token fungerar mellan flikar |
| TC11.3 | Säkerhet | Försök komma åt skyddad route utan autentisering | :white_check_mark: GODKÄNT | Omdirigering till login |
| TC11.4 | Säkerhet | Verifiera att HttpOnly cookies inte kan nås via JavaScript | :white_check_mark: GODKÄNT | csrf_secret dold från JavaScript |
| TC11.5 | Säkerhet | Testa API-anrop utan CSRF-token | :white_check_mark: GODKÄNT | 403 Forbidden returneras |
| TC11.6 | Säkerhet | Testa API-anrop med giltig CSRF-token | :white_check_mark: GODKÄNT | Anrop går igenom |

### Automatiserade testfall

| Test-ID | Testområde | Beskrivning | Status | Kommentar |
|---------|------------|-------------|--------|-----------|
| **Enhetstester** |  |  |  |  |
| AT1 | Auth | generateToken - JWT token genereras korrekt | :white_check_mark: GODKÄNT | Korrekt format med tre delar |
| AT2 | Auth | verifyToken (valid) - Giltig token valideras | :white_check_mark: GODKÄNT | Returnerar objekt med userId |
| AT3 | Auth | verifyToken (invalid) - Ogiltig token hanteras | :white_check_mark: GODKÄNT | Returnerar null |
| AT4 | UserService | getUserByEmail (valid) - Hämta användare med giltig e-post | :white_check_mark: GODKÄNT | Returnerar användarobjekt |
| AT5 | UserService | getUserByEmail (invalid) - Hantera ogiltig e-post | :white_check_mark: GODKÄNT | Returnerar null |
| AT6 | UserService | createUser - Skapa användare med hashning | :white_check_mark: GODKÄNT | Lösenord hashas korrekt |
| **UI-komponenter** |  |  |  |  |
| UI1 | CategoryForm | Komponent renderas utan att krascha | :white_check_mark: GODKÄNT | Alla element finns på sidan |
| UI2 | CategoryForm | Kategorityper visas korrekt | :white_check_mark: GODKÄNT | Tre knappar (Inkomst, Sparande, Utgift) |
| **CI/CD Pipeline** |  |  |  |  |
| CI1 | Pipeline | JWT_SECRET korrekt konfigurerad | :white_check_mark: GODKÄNT | Alla JWT-tester körs utan fel |
| CI2 | Pipeline | Docker-ignorering av testfiler | :white_check_mark: GODKÄNT | Testfiler exkluderas från produktion |
| CI3 | Pipeline | Automatisk testning vid commits | :white_check_mark: GODKÄNT | Pipeline rapporterar teststatus |

### Stresstester

| Test-ID | Testområde | Beskrivning | Status | Kommentar |
|---------|------------|-------------|--------|-----------|
| ST1 | Prestanda | Inloggning och transaktionsskapande | :white_check_mark: GODKÄNT | 180 användare, 0% felfrekvens, medelsvarstid 168.7ms |

## Testresultat av stresstest

Total användare: 180

Totala förfrågningar: 360

(login + transaktion per användare)

Svarsfrekvens: 17 förfrågningar/sekund (genomsnitt)

HTTP-statuskoder: 200 OK: 180 (inloggningar) 201 Created: 180 (transaktioner)

Felkoder: 0

Svarstider:

Minimum: 6ms

Maximum: 997ms

Medelvärde: 179.4ms

Median: 162.4ms

95% percentil: 383.8ms

99% percentil: 608ms

Sessionslängder:

Minimum: 126.1ms

Maximum: 1403.3ms

Medelvärde: 364.3ms

Median: 333.7ms

95% percentil: 699.4ms

99% percentil: 788.5ms

Fullbordade sessioner: 180

Misslyckade sessioner: 0 (0% felfrekvens)

Nedladdad data: 112.5 KB totalt

### Förbättringspunkter

Hittade lite buggar i appen. Bland annat att jag stavat fel på "response" så det stod "reponse" istället, vilket hindrade korrekt felmeddelande att presenteras för användaren. Input-fält hanterades inkonsekvent mellan olika webbläsare (Chrome och Firefox). Detta åtgärdades genom att ändra type="number" till "text" istället. Kontroll gjord i båda webbläsarna så samma beteende gäller för båda.