> Testspecifikationen visar hur testningen ska gå till och hur testning genomförs.
>
> Några angreppssätt för testning är:
>
> * Testfall skrivs med hjälp av kraven. Testar så att systemet har den förväntade funktionaliteten ofta hittar man även svagheter i kraven när denna typ av testfall skrivs.
> * Negativ testning – Använder “olämplig indata” och testar förväntade felmeddelanden. Testar det man inte ska kunna göra i systemet även detta ger ofta upphov till förbättrade och nya krav (till exempel krav för felhantering)
> * Automatiserad testning, kod skrivs som testar den kod som finns i systemet automatiskt. Testar att funktionerna i koden fungerar som tänkt. Finns även “robotar” som testar automatiskt via användargränssnittet till exempel selenium.s
> * Explorativ testning, testaren använder systemet och loggar vad hen gör, om något oväntat dyker upp kan sedan ett testfall skapas med hjälp av loggen. Kan också ge en lista med förbättringspunkter och inte bara buggar.
> * Stresstestning, systemet testas under extrema förhållanden (till exempel väldigt mycket data, väldigt många användare, väldigt lite minne etc.) för att se hur systemet reagerar under dessa omständigheter. Avslöjar ofta problem som kan vara svåra att hitta annars.
> * Användartester – slutanvändare får använda systemet för att utföra sina tänkta uppgifter. Problem och kommentarer som uppkommer tas till vara. Kan används för att utvärdera användarvänlighet eller att jämföra olika tillvägagångssätt (A/B – testning). I detta projekt kan användartester göras så enkelt som att låta en eller flera kamrater använda systemet.
>
> ## Testning i projektet
>
> I detta projekt kommer du i första hand att skapa manuella tester, men även sträva efter att sätta upp en testmiljö där du kan utföra automatiserad testning i form av enhetstestning och integreringstester. Du får själv undersöka vad det finns för verktyg kring testning för just den plattform du jobbar för. Oftast finns det färdiga testramverk som hjälper dig med detta så som Jest för JavaScript, https://youtu.be/ajiAl5UNzBU.
>
> Tänk också på att utforma din kod så att den blir testbar. Se till att varje funktion/funktion/modul/metod gör en sak som är enkel att skriva tester till. Naturligtvis är det svårt att testa hela applikationen med dessa automatiska tester eller att du inte kan/klarar sätta upp en automatiserad testningsmiljö för din plattform. Då kan användartester utformas som du på ett noggrannare sätt måste beskriva i dokumentationen (se nedan).
>
> Testspecifikationen bör innehålla **en testplan** där testverktyg och din strategi för hur applikationen testas gås igenom. **Kort sagt hur en oberoende testare kan genomföra testerna som hör till applikationen.** Vilka tester finns, vilka delar testar de, vilka tester är eventuellt automatiserade, hur kör man igång dessa tester, vilka tester är manuella, hur går dessa tester till (steg-för-steg), när är de gjorda, o.s.v. Vilka delar av applikationen är eventuellt inte testad.
>
> Förutom en testplan **ska testspecifikationen innehålla en beskrivning de testsviter som finns** och hur dessa är kopplade till de krav som finns på applikationen samt var i projektet man kan hitta dessa. Varje testsvit består av flera testfall (test cases) för att täcka upp olika möjligheter i koden.
>
> * Testsvit - Inloggning till systemet
> * Testfall 1 - inloggning med korrekta uppgifter
> * Testfall 2 - Inloggning med felaktigt användarnamn
> * Testfall 3 - Inloggning med felaktigt lösenord
> * ...
>
> Använder du automatiserad testning med hjälp av testramverk (så som Jest för JavaScript) dokumenteras testfallen med själva testkoden (ge dem bra beskrivningar som tydligt visar vad testningen går ut på). Gör du användartester ska varje testfall dokumenteras i testspecifikationen med följande information:
>
> * Referens till vilket eller vilka krav som testas
> * Indata specifikation, d.v.s. vilken indata skall användas
> * Utdata specifikation, d.v.s. vilken utdata förväntas
> * Steg för steg beskrivning hur testfallet genomförs (har man ett användningsfall så har man redan detta.)
>
> **Målet är att en oberoende testare skall kunna genomföra och avgöra om avgöra om testet är lyckat eller inte.** Glöm inte heller att testning inte enbart är ett mekaniskt arbete, försök att vara kreativa med dina testfall och hitta kluriga situationer som du inte tänkt på.
>
> Testning över lag är ett svårt område och det kan alltid finnas buggar i ett system. Ett tecken på att du inte testar bra är att du inte hittar några buggar. **Arbeta kontinuerligt med testningen, prioritera testning av riskfyllda delar och vänta inte med testning till slutet! Glöm inte heller att använda din projektgrupp där ni hela tiden kan testa varandras applikationer och på så sätt hitta buggar.**

# Testplan för CashTrack

## Målbeskrivning

Målet med denna testplan är att säkerställa att CashTrack-applikationen fungerar korrekt och uppfyller de krav som specificerats i kravspecifikationen. Dokumentet ger en överblick över testningsstrategin och dokumenterar enskilda testfall.

## Testmetodik

I detta projekt kommer jag att fokusera på manuella tester för att validera de implementerade funktionerna. Detta ger mig flexibilitet att utforska applikationens beteende och snabbt identifiera problem.

### Testtyper

1. **Manuella enhetstester**: Tester som fokuserar på att verifiera att enskilda komponenter och funktioner fungerar som förväntat.
2. **Manuella integrationstester**: Tester som verifierar att olika delar av systemet fungerar korrekt tillsammans.
3. **Manuella användartester**: Tester som simulerar verkliga användarscenarier.
4. **API-tester via Postman**: Direkta tester av backend API-endpoints för att verifiera korrekt funktionalitet och integration med databasen.

## Testmiljö

* **Utvecklingsmiljö**: Lokal Next.js-server (npm run dev)
* **Testdatabas**: Lokal MySQL-databas via Docker
* **Webbläsare**: Firefox för att säkerställa kompatibilitet
* **API-testning**: Postman för att testa backend API-endpoints direkt

## Testfokus

Jag kommer att testa de mest kritiska delarna av applikationen:

1. Användarautentisering (registrering, inloggning)
2. Transaktionshantering (lägga till, redigera, radera)
3. Datavalidering och felhantering

## Manuella testfall för användarhantering:

| Test-ID | User Story | Beskrivning | Förväntad indata | Förväntat resultat | Status |
|---------|------------|-------------|------------------|--------------------|--------|
| TC1.1 | US1 | Registrering med giltiga uppgifter | E-post: "test@example.com" Lösenord: "Test123!" Bekräfta lösenord: "Test123!" | Systemet visar "Registreringen lyckades! Du kan nu logga in" och användaren sparas i databasen | :white_check_mark: Godkänt |
| TC1.2 | US1 | Registrering med ogiltig e-post | E-post: "testexample.com" (utan @) Lösenord: "Test123!" Bekräfta lösenord: "Test123!" | Felmeddelande visas: "Ange en giltig e-postadress" | :white_check_mark: Godkänt |
| TC1.3 | US1 | Registrering med redan använd e-post | E-post: "test@example.com" (redan registrerad) Lösenord: "Test123!" Bekräfta lösenord: "Test123!" | Felmeddelande visas: "E-postadressen används redan" | :white_check_mark: Godkänt |
| TC2.1 | US1 | Inloggning med giltiga uppgifter | E-post: "test@example.com" Lösenord: "Test123!" | Användaren blir inloggad och omdirigerad till dashboard | :white_check_mark: Godkänt |
| TC2.2 | US1 | Inloggning med felaktig e-post | E-post: "wrong@example.com" Lösenord: "Test123!" | Felmeddelande visas: "Ogiltig e-postadress eller lösenord" | :white_check_mark: Godkänt |
| TC2.3 | US1 | Inloggning med felaktigt lösenord | E-post: "test@example.com" Lösenord: "password123" | Felmeddelande visas: "Ogiltig e-postadress eller lösenord" | :white_check_mark: Godkänt |
| TC3.1 | US2 | Ändra lösenord med giltigt nuvarande lösenord | Nuvarande lösenord: "Test123!" Nytt lösenord: "password123" Bekräfta nytt lösenord: "password123" | Meddelande visas: "Lösenordet har uppdaterats" | :x: Ej testat |
| TC3.2 | US2 | Ändra lösenord med felaktigt nuvarande lösenord | Nuvarande lösenord: "password1234" Nytt lösenord: "newpassword123" Bekräfta nytt lösenord: "newpassword123" | Felmeddelande visas: "Felaktigt nuvarande lösenord" | :x: Ej testat |

## Manuella testfall för transaktionshantering:

| Test-ID | User Story | Beskrivning | Förväntad indata | Förväntat resultat | Status |
|---------|------------|-------------|------------------|--------------------|--------|
| TC4.1 | US5 | Lägga till inkomst | Belopp: "25000" Titel: "Lön" Datum: "2025-04-24" | Inkomsten sparas i databasen och visas i transaktionslistan | :white_check_mark: Godkänt |
| TC4.2 | US5 | Lägga till utgift | Belopp: "100" Titel: "Lunch" Datum: "2025-04-15" | Utgiften sparas i databasen och visas i transaktionslistan | :white_check_mark: Godkänt |
| TC4.3 | US5 | Lägga till transaktion med ogiltigt belopp | Belopp: "abc" Titel: "Test" Datum: "2025-04-15" | Felmeddelande visas: "Belopp måste vara ett nummer" | :white_check_mark: Godkänt |
| TC5.1 | US6 | Redigera inkomst | Redigera belopp från "25000" till "26000" | Inkomsten uppdateras i databasen och ändringar visas i transaktionslistan | :white_check_mark: Godkänt |
| TC5.2 | US6 | Redigera utgift | Redigera belopp från "100" till "150" | Utgiften uppdateras i databasen och ändringar visas i transaktionslistan | :white_check_mark: Godkänt |
| TC5.3 | US6 | Radera inkomst | Klicka på "Ta bort" för en inkomst | Inkomsten tas bort från databasen och försvinner från transaktionslistan | :white_check_mark: Godkänt |
| TC5.4 | US6 | Radera utgift | Klicka på "Ta bort" för en utgift | Utgiften tas bort från databasen och försvinner från transaktionslistan | :white_check_mark: Godkänt |

## Manuella testfall för kategorisering:

| Test-ID | User Story | Beskrivning | Förväntad indata | Förväntat resultat | Status |
|---------|------------|-------------|------------------|--------------------|--------|
| TC6.1 | US7, US8 | Lägga till inkomst med kategori | Belopp: "5000" Titel: "Test" Kategori: "Lön" | Inkomst sparas med korrekt kategori | :white_check_mark: Godkänt |
| TC6.2 | US7, US8 | Lägga till utgift med kategori | Belopp: "300" Titel: "Matvaror" Kategori: "Mat och hushåll" | Utgift sparas med korrekt kategori | :white_check_mark: Godkänt |
| TC7.1 | US7, US8 | Skapa ny inkomstkategori | Kategorinamn: "Bonus" | Kategorin skapas och finns tillgänglig vid inmatning av inkomster | :white_check_mark: Godkänt |
| TC7.2 | US7, US8 | Skapa ny utgiftskategori | Kategorinamn: "Film" | Kategorin skapas och finns tillgänglig vid inmatning av utgifter | :white_check_mark: Godkänt |
| TC7.3 | US7, US8 | Redigera kategori | Ändra "Film" till "Underhållning" | Kategorin uppdateras och ändringen visas i kategorinamnet | :white_check_mark: Godkänt |
| TC7.4 | US7, US8 | Radera kategori | Radera kategori "Bonus" | Kategorin tas bort och är inte längre tillgänglig | :white_check_mark: Godkänt |

## Manuella testfall för ekonomisk översikt:

| Test-ID | User Story | Beskrivning | Förväntad indata | Förväntat resultat | Status |
|---------|------------|-------------|------------------|--------------------|--------|
| TC8.1 | US9 | Visa veckoöversikt | Välj veckoöversikt i gränssnittet | Systemet visar utgifter för innevarande vecka korrekt | :white_check_mark: Godkänt |
| TC8.2 | US9 | Visa månadsöversikt | Välj månadsöversikt i gränssnittet | Systemet visar utgifter för innevarande månad korrekt | :white_check_mark: Godkänt |
| TC8.3 | US9 | Visa översikt för datumintervall | Start: "2025-04-01" Slut: "2025-04-15" | Systemet visar utgifter för valt datumintervall korrekt | :white_check_mark: Godkänt |

## Manuella testfall för säkerhet och GDPR:

| Test-ID | User Story | Beskrivning | Förväntad indata | Förväntat resultat | Status |
|---------|------------|-------------|------------------|--------------------|--------|
| TC9.1 | US3 | GDPR-meddelande vid registrering | Navigera till registreringsformulär | Meddelande om datalagring visas vid registrering | :white_check_mark: Godkänt |
| TC9.2 | US3, US4 | Exportera användardata | Begäran om dataexport i användarprofil | All användardata exporteras i läsbart format | :x: Ej testat |
| TC9.3 | US3, US4 | Radera användarkonto | Begäran om radering i användarprofil | Konto och all relaterad data raderas från systemet | :x: Ej testat |

## Säkerhet- och autentiseringstester:

| Test-ID | User Story | Beskrivning | Förväntad indata | Förväntat resultat | Status |
|---------|------------|-------------|------------------|--------------------|--------|
| TC10.1 | US1 | Verifiera HttpOnly cookies vid inloggning | E-post: "test@example.com" Lösenord: "Test123!" | Token lagras i HttpOnly cookie och kan ses i webbläsarens utvecklingsverktyg | :white_check_mark: Godkänt |
| TC10.2 | US1 | Verifiera CSRF-token generering | E-post: "test@example.com" Lösenord: "Test123!" | CSRF-token lagras i sessionStorage och är åtkomlig via JavaScript | :white_check_mark: Godkänt |
| TC10.3 | US3, US4 | Försök komma åt skyddad route utan autentisering | Besöka /dashboard utan att vara inloggad | Omdirigeras till inloggningssidan | :white_check_mark: Godkänt |
| TC10.4 | US3, US4 | Verifiera att HttpOnly cookies inte kan nås via JavaScript | Kör document.cookie i konsolen efter inloggning | Token visas inte i resultatet | :white_check_mark: Godkänt |
| TC10.5 | US3, US4 | Testa API-anrop utan CSRF-token | Gör POST-anrop utan CSRF-token i header | Får 403 Forbidden response | :white_check_mark: Godkänt |
| TC10.6 | US3, US4 | Testa API-anrop med giltig CSRF-token | Gör POST-anrop med giltig CSRF-token i header | Anropet går igenom och returnerar förväntad data | :white_check_mark: Godkänt |

## Manuella testfall för Sparkonto:

| Test-ID | User Story | Beskrivning | Förväntad indata | Förväntat resultat | Status |
|---------|------------|-------------|------------------|--------------------|--------|
| TC11.1 | US10 | Skapa sparkonto | Kontonamn: "Semestersparkonto", Startsaldo: "5000" | Sparkontot skapas och visas i kontolistan | :x: Ej testat |
| TC11.2 | US10 | Redigera sparkonto | Ändra kontonamn från "Semestersparkonto" till "Resekassa" | Kontonamnet uppdateras | :x: Ej testat |
| TC11.3 | US10 | Radera sparkonto | Radera "Resekassa" | Kontot tas bort från listan | :x: Ej testat |
| TC11.4 | US11 | Överföra pengar till sparkonto | Belopp: "1000", Från konto: "Vardagskonto", Till konto: "Semestersparkonto" | 1000 kr dras från vardagskontot och läggs till på sparkontot | :x: Ej testat |
| TC11.5 | US11 | Överföra pengar från sparkonto | Belopp: "500", Från konto: "Semestersparkonto", Till konto: "Vardagskonto" | 500 kr dras från sparkontot och läggs till på vardagskontot | :x: Ej testat |
| TC11.6 | US12 | Visa sparkontots historik | Välj "Semestersparkonto" och sedan "Visa historik" | Systemet visar alla transaktioner för sparkontot i kronologisk ordning | :x: Ej testat |
| TC11.7 | US13 | Skapa sparmål | Mål: "Resa till Italien", Belopp: "15000", Slutdatum: "2025-12-31" | Sparmålet skapas och visas med framstegsindikator | :x: Ej testat |
| TC11.8 | US13 | Följa sparmålsframsteg | Nuvarande sparande: "7500", Mål: "15000" | Framstegsindikatorn visar 50% | :x: Ej testat |

### Manuella testfall för Budgetanalys:

| Test-ID | User Story | Beskrivning | Förväntad indata | Förväntat resultat | Status |
|---------|------------|-------------|------------------|--------------------|--------|
| TC12.1 | US14 | Visa utgiftsdiagram med kategoriserade utgifter | Logga in med konto som har utgiftstransaktioner. Navigera till Budgetanalys-sidan. | Ett cirkeldiagram visas som visar utgifter uppdelade per kategori med olika färger. Varje del har etikett med kategorinamn och belopp. | :white_check_mark: Godkänt |
| TC12.2 | US14 | Visa utgiftsdiagram utan utgifter | Logga in med konto utan utgiftstransaktioner. Navigera till Budgetanalys-sidan. | Meddelandet "Ingen utgiftsdata tillgänglig" visas istället för diagram. | :white_check_mark: Godkänt |
| TC12.3 | US15 | Växla från beloppsvisning till procentvisning | Klicka på "Procent"-knappen i visningsväxlaren. | Diagrammet uppdateras för att visa procentandelar istället för belopp. Etiketterna visar procent (t.ex. "35,5%"). | :white_check_mark: Godkänt |
| TC12.4 | US15 | Växla från procentvisning till beloppsvisning | Klicka på "Belopp"-knappen efter att ha aktiverat procentvisning. | Diagrammet uppdateras för att visa belopp i kronor. Etiketterna visar belopp (t.ex. "3 500 kr"). | :white_check_mark: Godkänt |
| TC12.5 | US16 | Filtrera utgifter efter datumintervall | Ange startdatum: "2025-04-01". Ange slutdatum: "2025-04-15". Klicka på "Använd filter". | Diagrammet visar endast utgifter inom det valda datumintervallet. Totalsumman uppdateras för att reflektera filtrerade transaktioner. | :white_check_mark: Godkänt |
| TC12.6 | US16 | Återställa datumfilter | Efter att ha applicerat filter, klicka på "Återställ filter". | Datumfälten rensas och diagrammet visar alla utgifter utan datumfiltrering. | :white_check_mark: Godkänt |
| TC12.7 | US17 | Visa detaljerad utgiftstabell | Logga in och navigera till Budgetanalys-sidan. Scrolla ner till tabellsektionen. | En tabell visas med kolumner för Kategori, Belopp och Procent. Varje utgiftskategori visas på egen rad med korrekt formaterade värden. | :white_check_mark: Godkänt |
| TC12.8 | US17 | Verifiera samstämmighet mellan diagram och tabell | Jämför data i cirkeldiagrammet med data i tabellen. | Samma kategorier, belopp och procentandelar visas i både diagrammet och tabellen. Totalbelopp och 100% stämmer överens. | :white_check_mark: Godkänt |

### Automatiserade enhetstester:

| Test-ID | Modul/Funktion | Beskrivning | Testdata | Förväntat resultat | Status |
|---------|----------------|-------------|----------|--------------------|--------|
| AT1 | auth.test.js - generateToken | Verifierar att JWT token genereras korrekt | userId: "user123" | Token i korrekt format med tre delar separerade med punkt | :white_check_mark: Godkänt |
| AT2 | auth.test.js - verifyToken (valid) | Verifierar att giltig token kan valideras | Token genererad av generateToken | Returnerar objekt med userId | :white_check_mark: Godkänt |
| AT3 | auth.test.js - verifyToken (invalid) | Verifierar att ogiltig token hanteras korrekt | "invalid.token.here" | Returnerar null | :white_check_mark: Godkänt |
| AT4 | userService.test.js - getUserByEmail (valid) | Verifierar att användare kan hämtas med giltig e-post | E-post: "test@example.com" | Returnerar användarobjekt | :white_check_mark: Godkänt |
| AT5 | userService.test.js - getUserByEmail (invalid) | Verifierar att null returneras vid ogiltig e-post | E-post: "nonexistent@example.com" | Returnerar null | :white_check_mark: Godkänt |
| AT6 | userService.test.js - createUser | Verifierar att användaruppgifter hashas och sparas korrekt | E-post: "new@example.com", Lösenord: "password123" | Användare skapas med hashat lösenord | :white_check_mark: Godkänt |

### Automatiserade UI-tester:

| Test-ID | Komponent | Beskrivning | Testmetod | Förväntat resultat | Status |
|---------|-----------|-------------|-----------|--------------------|--------|
| UI1 | CategoryForm | Verifierar att komponenten renderas korrekt | Rendering med React Testing Library | Alla förväntade element finns på sidan | :white_check_mark: Godkänt |
| UI2 | CategoryForm | Verifierar att kategorityper visas korrekt | Kontrollerar specifika element | Alla tre knappar (Inkomst, Sparande, Utgift) finns | :white_check_mark: Godkänt |

### CI/CD Pipeline-tester:

| Test-ID | Funktion | Beskrivning | Testmetod | Förväntat resultat | Status |
|---------|----------|-------------|-----------|--------------------|--------|
| CI1 | JWT_SECRET i CI/CD | Verifierar att JWT_SECRET är korrekt konfigurerad i CI/CD | Kör pipeline med maskerad variabel | Alla tester relaterade till JWT körs utan fel | :white_check_mark: Godkänt |
| CI2 | Docker-ignorering | Verifierar att testfiler inte inkluderas i produktion | Kontrollera .dockerignore | Testfiler exkluderas från produktionsbygget | :white_check_mark: Godkänt |
| CI3 | Automatisk testning | Verifierar att tester körs automatiskt vid commits | Pusha ändringar till repository | Pipeline körs och rapporterar teststatus | :white_check_mark: Godkänt |

## Stresstestning

Utöver manuella och automatiserade enhetstester har stresstester implementerats för att utvärdera applikationens prestanda under hög belastning. Stresstesterna är utformade för att simulera många samtidiga användare som utför samma operationer i systemet.

### Stresstestverktyg

För stresstestning används Artillery, ett kraftfullt verktyg för att simulera belastning mot API:er och webbapplikationer. Artillery är installerat som en utvecklingsberoende i projektet.

### Beskrivning av stresstester

| Test-ID | Namn | Beskrivning | Parametrar | Acceptanskriterier |
|---------|------|-------------|------------|--------------------|
| ST1 | Inloggning och transaktionsskapande | Simulerar användare som loggar in och skapar transaktioner | Ökande från 2 till 10 användare/sekund, 30 sekunders varaktighet | Svarstid under 500ms, 0% felfrekvens |

### Stresstestfiler

Stresstestfiler finns i projektet under följande sökvägar:

- `tests/dbstresstest.yml` - Konfiguration för Artillery-testet
- `tests/setup-stresstest.js` - Förbereder testmiljön med en testanvändare

### Köra stresstester

För att köra stresstesterna, se till att applikationen körs med `npm run dev` och kör sedan: npm run stress

```bash

## Testsviter och testfall

### Testsvit 1: Användarregistrering (PB001)

#### TC1.1 Registrering med giltiga uppgifter

**Användarfall**: PB001 Användarregistrering.\
**Scenario**: Användaren registrerar sig med giltiga uppgifter.

**Förkrav**: Användaren får inte redan existera i databasen.

**Teststeg**:

1. Öppna webbapplikationen.
2. Navigera till registreringssidan.
3. Ange e-post: "test@example.com".
4. Ange lösenord: "Test123!".
5. Ange bekräfta lösenord: "Test123!".
6. Klicka på "Registrera".

**Förväntat resultat**:

* Systemet visar meddelandet "Registrering lyckades!".
* Användaren sparas i databasen med hashat lösenord.
* Kontrollera att användaren finns i databasen.

#### TC1.2 Registrering med ogiltig e-post

**Användarfall**: PB001 Användarregistrering.\
**Scenario**: Användaren försöker registrera sig med ogiltig e-postadress.

**Förkrav**: Inga.

**Teststeg**:

1. Öppna webbapplikationen.
2. Navigera till registreringssidan.
3. Ange e-post: "testexample.com" (utan @).
4. Ange lösenord: "Test123!"
5. Ange bekräfta lösenord: "Test123!".
6. Klicka på "Registrera".

**Förväntat resultat**:

* Systemet visar felmeddelandet "Ange en giltig e-postadress".
* Ingen användare skapas i databasen.

#### TC1.3 Registrering med redan använd e-post

**Användarfall**: PB001 Användarregistrering.\
**Scenario**: Användaren försöker registrera sig med en e-postadress som redan används.

**Förkrav**: Användare med e-postadressen "test@example.com" måste existera i databasen.

**Teststeg**:

1. Öppna webbapplikationen.
2. Navigera till registreringssidan.
3. Ange e-post: "test@example.com" (samma som i TC1.1).
4. Ange lösenord: "Test123!".
5. Ange bekräfta lösenord: "Test123!".
6. Klicka på "Registrera".

**Förväntat resultat**:

* Systemet visar felmeddelandet "E-postadressen används redan".
* Ingen ny användare skapas i databasen.

### Testsvit 2: Användarinloggning (PB002)

#### TC2.1 Inloggning med giltiga uppgifter

**Användarfall**: PB002 Användarinloggning.\
**Scenario**: Användaren loggar in med giltiga uppgifter.

**Förkrav**: Användare med e-post "test@example.com" måste finnas i databasen.

**Teststeg**:

1. Öppna webbapplikationen.
2. Navigera till "Logga in"-knappen.
3. Ange e-post: "test@example.com".
4. Ange lösenord: "Test123!".
5. Klicka på "Logga in".

**Förväntat resultat**:

1. Användaren blir inloggad.
2. Användare omdirigeras till startsidan (senare till dashboard).
3. Systemet visar att användaren är inloggad genom ett förändrat gränssnitt.

#### TC2.2 Inloggning med felaktig e-post

**Användarfall**: PB002 Användarinloggning.\
**Scenario**: Användaren loggar in med felaktig e-post.

**Förkrav**: Inga

**Teststeg**:

1. Öppna webbapplikationen.
2. Navigera till "Logga in"-knappen.
3. Ange e-post: "wrong@example.com".
4. Ange lösenord: "Test123!".
5. Klicka på "Logga in".

**Förväntat resultat**:

1. Användaren får ett felmeddelande "Ogiltig e-postadress eller lösenord"
2. Användaren stannar kvar på inloggningsförmuläret.

#### TC2.3 Inloggning med felaktigt lösenord

**Användarfall**: PB002 Användarinloggning.\
**Scenario**: Användaren loggar in med felaktigt lösenord.

**Förkrav**: Användare med e-post "test@example.com" måste finnas i databasen.

**Teststeg**:

1. Öppna webbapplikationen
2. Navigera till "Logga in"-knappen.
3. Ange e-post: "test@example.com".
4. Ange lösenord: "password123".
5. Klicka på "Logga in".

**Förväntat resultat**:

1. Användaren får ett felmeddelande "Ogiltig e-postadress eller lösenord"
2. Användaren stannar kvar på inloggningsformuläret.

### Testsvit 4: Transaktionshantering(PB004-PB009)

#### TC4.1 Lägga till inkomst

**Användarfall**: PB004

**Scenario:** Användaren lägger till en ny inkomst.\
**Förkrav:** Användaren måste vara inloggad i systemet.

**Teststeg:**

1. Logga in på webbapplikationen.
2. Navigera till dashboardsidan.
3. Markera "Är detta en inkomst?"-kryssrutan i transaktionsformuläret.
4. Ange belopp: "25000".
5. Ange beskrivning: "Lön".
6. Ange datum: "2025-04-24".
7. Klicka på "Spara".

**Förväntat resultat:**

* En bekräftelse visas att transaktionen har skapats.
* Den nya inkomsten visas i transaktionslistan.
* Inkomsten lagras i databasen med korrekt belopp, beskrivning och datum.

#### TC4.2 Lägga till utgift

**Användarfall:** PB005 Lägg till utgift.\
**Scenario:** Användaren lägger till en ny utgift.\
**Förkrav:** Användaren måste vara inloggad i systemet.

**Teststeg:**

1. Logga in på webbapplikationen.
2. Navigera till dashboardsidan.
3. Se till att "Är detta en inkomst?"-kryssrutan inte är markerad.
4. Ange belopp: "100".
5. Ange beskrivning: "Lunch".
6. Ange datum: "2025-04-15".
7. Klicka på "Spara".

**Förväntat resultat:**

* En bekräftelse visas att transaktionen har skapats.
* Den nya utgiften visas i transaktionslistan.
* Utgiften lagras i databasen med korrekt belopp (negativt), beskrivning och datum.

#### TC4.3 Lägga till transaktion med ogiltigt belopp

**Användarfall:** PB004/PB005 Lägg till inkomst/utgift.\
**Scenario:** Användaren försöker lägga till en transaktion med ogiltigt belopp.\
**Förkrav:** Användaren måste vara inloggad i systemet.

**Teststeg:**

1. Logga in på webbapplikationen.
2. Navigera till dashboardsidan.
3. Ange belopp: "abc" (ogiltig indata).
4. Ange beskrivning: "Test".
5. Ange datum: "2025-04-15".
6. Klicka på "Spara".

**Förväntat resultat:**

* Ett felmeddelande visas: "Belopp måste vara ett nummer".
* Ingen transaktion skapas i databasen.

#### TC5.1 Redigera inkomst

**Användarfall:** PB006 Redigera inkomst.\
**Scenario:** Användaren ändrar beloppet på en befintlig inkomst.\
**Förkrav:** Användaren måste vara inloggad och ha minst en inkomst registrerad.

**Teststeg:**

1. Logga in på webbapplikationen.
2. Navigera till dashboardsidan.
3. Hitta en inkomst i transaktionslistan (t.ex. "Lön" på 25000 kr).
4. Klicka på "Redigera"-knappen för denna transaktion.
5. Ändra beloppet från "25000" till "26000".
6. Klicka på "Uppdatera".

**Förväntat resultat:**

* En bekräftelse visas att transaktionen har uppdaterats.
* Transaktionen i listan visar nu det uppdaterade beloppet.
* Ändringen sparas i databasen.

#### TC5.2 Redigera utgift

**Användarfall:** PB007 Redigera utgift.\
**Scenario:** Användaren ändrar beloppet på en befintlig utgift.\
**Förkrav:** Användaren måste vara inloggad och ha minst en utgift registrerad.

**Teststeg:**

1. Logga in på webbapplikationen.
2. Navigera till dashboardsidan.
3. Hitta en utgift i transaktionslistan (t.ex. "Lunch" på 100 kr).
4. Klicka på "Redigera"-knappen för denna transaktion.
5. Ändra beloppet från "100" till "150".
6. Klicka på "Uppdatera".

**Förväntat resultat:**

* En bekräftelse visas att transaktionen har uppdaterats.
* Transaktionen i listan visar nu det uppdaterade beloppet.
* Ändringen sparas i databasen.

#### TC5.3 Radera inkomst

**Användarfall:** PB008 Radera inkomst.\
**Scenario:** Användaren tar bort en befintlig inkomst.\
**Förkrav:** Användaren måste vara inloggad och ha minst en inkomst registrerad.

**Teststeg:**

1. Logga in på webbapplikationen.
2. Navigera till dashboardsidan.
3. Hitta en inkomst i transaktionslistan.
4. Klicka på "Ta bort"-knappen för denna transaktion.
5. Bekräfta borttagningen i bekräftelsedialogrutan.

**Förväntat resultat:**

* Transaktionen försvinner från transaktionslistan.
* Transaktionen raderas från databasen.

#### TC5.4 Radera utgift

**Användarfall:** PB009 Radera utgift.\
**Scenario:** Användaren tar bort en befintlig utgift.\
**Förkrav:** Användaren måste vara inloggad och ha minst en utgift registrerad.

**Teststeg:**

1. Logga in på webbapplikationen.
2. Navigera till dashboardsidan.
3. Hitta en utgift i transaktionslistan.
4. Klicka på "Ta bort"-knappen för denna transaktion.
5. Bekräfta borttagningen i bekräftelsedialogrutan.

**Förväntat resultat:**

* Transaktionen försvinner från transaktionslistan.
* Transaktionen raderas från databasen.

### Testsvit 6 & 7 : Kategorisering

#### TC6.1 Lägga till transaktion med kategori

**Användarfall**: PB011\
**Scenario 1**: Användaren klickar på "Inkomst" och lägger till 5000 kr med titel "Test" och väljer "Lön" som kategori. 

**Scenario 2**: Användaren klickar på "Utgift" och lägger till 300 kr med titel "Matvaror" och väljer "Mat och hushåll" som kategori

**Förkrav**: Användaren med e-post "test@example.com" måste finnas i databasen.

**Teststeg**:

1. Öppna webbapplikationen.
2. Navigera till "Logga in"-knappen.
3. Ange e-post: "test@example.com".
4. Ange lösenord: "Test123!".
5. Klicka på "Logga in".
6. Gå till "Transaktioner" och lägg till en ny transaktion.
7. Välj därefter kategori i rullistan.

**Förväntat resultat**:

1. En ny transaktion har skapats som inkomst med 5000 kr, titel Test och kategori Lön som presenteras i transaktionslistan till höger.
2. En ny transaktion har skapats som utgift med 300 kr, titel Matvaror och kategori Mat och hushåll som presenteras i transaktionslistan till höger.

#### TC7.1 & TC7.2 Skapa ny inkomstkategori och utgiftskategori

**Användarfall**: PB012\
**Scenario 1**: Användaren klickar på "Kategorier" och väljer "Inkomst" för att skapa en inkomstkategori. 

**Scenario 2**: Användaren klickar på "Kategorier" och väljer "Utgift" för att skapa en utgiftskategori.

**Förkrav**: Användaren med e-post "test@example.com" måste finnas i databasen.

**Teststeg**:

1. Öppna webbapplikationen.
2. Navigera till "Logga in"-knappen.
3. Ange e-post: "test@example.com".
4. Ange lösenord: "Test123!".
5. Klicka på "Logga in".
6. Navigera till "Kategorier" och väljer "Inkomst" eller "Utgift" som kategorityp, skriv namnet på kategorin och tryck på "Skapa kategori". 

**Förväntat resultat**:

1. En ny kategori för inkomster har skapats, visas till höger under "Inkomstkategorier" eller "Utgiftskategorier".

#### TC7.3 Redigera kategori

**Användarfall**: PB013\
**Scenario**: Användaren klickar på "Redigera" i listan till höger med kategorier och ändrar namn eller vad för typ av kategori det är.

**Förkrav**: Användaren med e-post "test@example.com" måste finnas i databasen.

**Teststeg**:

1. Öppna webbapplikationen.
2. Navigera till "Logga in"-knappen.
3. Ange e-post: "test@example.com".
4. Ange lösenord: "Test123!".
5. Klicka på "Logga in".
6. Navigera till "Kategorier" och i listan till höger klicka på "Redigera" för att ändra namn på kategorin och/eller ändra vilken typ av kategori det är.

**Förväntat resultat**:

1. Kategorin uppdateras och visar nu nytt namn och/eller vilken typ av kategori det är.

#### TC7.4 Radera kategori

**Användarfall**: PB014\
**Scenario**: Användaren klickar på "Ta bort" i listan till höger med kategorier och får upp en bekräftelseruta där man kan välja att trycka på "Ta bort" ytterligare en gång eller "Avbryt" om man ångrar sig.

**Förkrav**: Användaren med e-post "test@example.com" måste finnas i databasen.

**Teststeg**:

1. Öppna webbapplikationen.
2. Navigera till "Logga in"-knappen.
3. Ange e-post: "test@example.com".
4. Ange lösenord: "Test123!".
5. Klicka på "Logga in".
6. Navigera till "Kategorier" och i listan till höger klicka på "Ta bort" för att ta bort en kategori.

**Förväntat resultat**

1. Kategorin raderas och tas bort från listan av kategorier.

### Testsvit 8: Ekonomisk översikt

#### TC8.1 Visa veckoöversikt

**Användarfall:** PB016: Lägg till veckoöversikt över utgifter  
**Scenario:** Användaren vill se ekonomisk översikt för senaste veckan.  
**Förkrav:** Användaren måste vara inloggad och ha transaktioner registrerade under senaste veckan.

**Teststeg:**
1. Logga in på webbapplikationen.
2. Navigera till Dashboard-sidan.
3. I ekonomisk översikt-widgeten, klicka på "Vecka"-knappen.
4. Observera att data uppdateras.

**Förväntat resultat:**
* Översikten visar inkomster och utgifter för de senaste 7 dagarna.
* Balansen beräknas korrekt baserat på veckans transaktioner.
* Endast transaktioner från senaste veckan inkluderas i beräkningen.

#### TC8.2 Visa månadsöversikt

**Användarfall:** PB017: Lägg till månadsöversikt över utgifter  
**Scenario:** Användaren vill se ekonomisk översikt för senaste månaden.  
**Förkrav:** Användaren måste vara inloggad och ha transaktioner registrerade under senaste månaden.

**Teststeg:**
1. Logga in på webbapplikationen.
2. Navigera till Dashboard-sidan.
3. I ekonomisk översikt-widgeten, klicka på "Månad"-knappen.
4. Observera att data uppdateras.

**Förväntat resultat:**
* Översikten visar inkomster och utgifter för de senaste 30 dagarna.
* Balansen beräknas korrekt baserat på månadens transaktioner.
* Endast transaktioner från senaste månaden inkluderas i beräkningen.

#### TC8.3 Visa översikt för anpassat datumintervall

**Användarfall:** PB018: Hämta översiktsdata från databasen  
**Scenario:** Användaren vill se ekonomisk översikt för ett specifikt datumintervall.  
**Förkrav:** Användaren måste vara inloggad och ha transaktioner inom det valda datumintervallet.

**Teststeg:**
1. Logga in på webbapplikationen.
2. Navigera till Dashboard-sidan.
3. Klicka på "Visa filter" för att visa datumfiltret.
4. Ange startdatum: "2025-04-01".
5. Ange slutdatum: "2025-04-15".
6. Klicka på "Använd filter".

**Förväntat resultat:**
* Översikten uppdateras och visar endast transaktioner inom det valda datumintervallet.
* Balansen, inkomster och utgifter beräknas korrekt för den specifika perioden.
* Filtret appliceras på alla ekonomiska översikter på sidan.

### Testsvit 9: GDPR och säkerhet

#### TC9.1 GDPR-meddelande vid registrering

**Användarfall:** PB021: GDPR-meddelande vid registrering  
**Scenario:** Användaren ska informeras om datalagring vid registrering enligt GDPR-krav.  
**Förkrav:** Inga.

**Teststeg:**
1. Öppna webbapplikationen.
2. Navigera till registreringssidan (/register).
3. Scrolla ner till botten av registreringsformuläret.
4. Läs meddelandet om datalagring.

**Förväntat resultat:**
* Ett tydligt meddelande visas om att användardata lagras.
* Meddelandet förklarar att endast nödvändig data samlas in för applikationens funktion.
* Meddelandet följer GDPR-krav för transparent information.
* Texten är på svenska och lättförståelig.

### Testsvit 10: Säkerhet och Autentisering

#### TC10.1 Verifiera HttpOnly cookies vid inloggning

**Användarfall**: PB001, PB002\
**Scenario**: Användaren loggar in och tokens lagras i säkra HttpOnly cookies.

**Förkrav**: Användaren med e-post "test@example.com" måste finnas i databasen.

**Teststeg**:

1. Öppna webbapplikationen
2. Navigera till "Logga in"-knappen.
3. Ange e-post: "test@example.com".
4. Ange lösenord: "Test123!".
5. Klicka på "Logga in".
6. Öppna utvecklarverktyget i webbläsaren (Windows/Linux: F12, Mac: CMD+OPT+I).
7. Navigera till "Application" -\> "Cookies" i Chrome eller "Storage" -\> "Cookies" i Firefox.

**Förväntat resultat**:

1. Det ska finnas en cookie med namn "token" med attributet "HttpOnly" markerat.
2. Det ska finnas en cookie vid namn "csrf_secret" med attributet "HttpOnly" markerat.
3. Användaren loggas in framgångsrikt.

### Testsvit 12: Utgiftsdiagram och kategorianalys

#### TC12.1 Visa utgiftsdiagram med kategoriserade utgifter

**Användarfall:** PB050: Skapa utgiftsdiagram  
**Scenario:** Användaren vill se sin utgiftsfördelning i ett cirkeldiagram.  
**Förkrav:** Användaren måste vara inloggad och ha minst tre utgiftstransaktioner med olika kategorier.

**Teststeg:**
1. Logga in på webbapplikationen med ett konto som har utgiftstransaktioner.
2. Navigera till "Budgetanalys"-sidan.
3. Observera att cirkeldiagrammet laddas.

**Förväntat resultat:**
* Ett cirkeldiagram visas på sidan.
* Diagrammet visar utgifter uppdelade per kategori med olika färger.
* Varje kategoriandel i diagrammet har en etikett med kategorinamn och belopp.
* Diagrammet är interaktivt - när man hovrar över en sektion visas detaljerad information.

#### TC12.2 Visa utgiftsdiagram utan utgifter

**Användarfall:** PB050: Skapa utgiftsdiagram  
**Scenario:** Användaren har inga utgifter registrerade.  
**Förkrav:** Användaren måste vara inloggad och inte ha några utgiftstransaktioner.

**Teststeg:**
1. Logga in på webbapplikationen med ett konto utan utgiftstransaktioner.
2. Navigera till "Budgetanalys"-sidan.

**Förväntat resultat:**
* Istället för ett diagram visas meddelandet "Ingen utgiftsdata tillgänglig" på skärmen.

#### TC12.3 Växla från beloppsvisning till procentvisning

**Användarfall:** PB051: Växling mellan belopp och procent  
**Scenario:** Användaren vill se sin utgiftsfördelning i procent istället för belopp.  
**Förkrav:** Användaren måste vara inloggad och ha minst två utgiftstransaktioner.

**Teststeg:**
1. Logga in på webbapplikationen.
2. Navigera till "Budgetanalys"-sidan.
3. Notera att diagrammet initialt visar belopp i kronor.
4. Klicka på "Procent"-knappen i visningsväxlaren.

**Förväntat resultat:**
* Diagrammet uppdateras för att visa procentandelar istället för belopp.
* Etiketterna i diagrammet ändras från belopp (t.ex. "3 500 kr") till procent (t.ex. "35,5%").
* Summan av alla procent ska vara 100%.

#### TC12.4 Växla från procentvisning till beloppsvisning

**Användarfall:** PB051: Växling mellan belopp och procent  
**Scenario:** Användaren vill växla tillbaka till att se belopp efter att ha sett procentfördelning.  
**Förkrav:** Användaren måste vara inloggad, ha utgiftstransaktioner och ha valt procentvisning.

**Teststeg:**
1. Logga in på webbapplikationen.
2. Navigera till "Budgetanalys"-sidan.
3. Klicka på "Procent"-knappen om inte redan aktiverad.
4. Klicka sedan på "Belopp"-knappen.

**Förväntat resultat:**
* Diagrammet uppdateras för att visa belopp i kronor istället för procent.
* Etiketterna i diagrammet ändras från procent (t.ex. "35,5%") till belopp (t.ex. "3 500 kr").
* De exakta beloppen för varje kategori visas korrekt.

#### TC12.5 Filtrera utgifter efter datumintervall

**Användarfall:** PB052: Datumfiltrering i utgiftsdiagram  
**Scenario:** Användaren vill se utgifter för en specifik tidsperiod.  
**Förkrav:** Användaren måste vara inloggad och ha utgiftstransaktioner med olika datum.

**Teststeg:**
1. Logga in på webbapplikationen.
2. Navigera till "Budgetanalys"-sidan.
3. Lokalisera datumfiltret ovanför diagrammet.
4. Ange ett startdatum (t.ex. den första dagen i föregående månad).
5. Ange ett slutdatum (t.ex. den sista dagen i föregående månad).
6. Klicka på "Använd filter".

**Förväntat resultat:**
* Diagrammet uppdateras och visar endast utgifter inom det valda datumintervallet.
* Utgifter utanför detta datumintervall ingår inte i diagrammet.
* Den totala summan av utgifter i detaljrutan uppdateras för att reflektera filtrerade transaktioner.
* Tabellen under diagrammet uppdateras också för att visa endast data från valt datumintervall.

#### TC12.6 Återställa datumfilter

**Användarfall:** PB052: Datumfiltrering i utgiftsdiagram  
**Scenario:** Användaren vill återgå till att se alla utgifter efter filtrering.  
**Förkrav:** Användaren måste vara inloggad, ha utgiftstransaktioner och ha applicerat ett datumfilter.

**Teststeg:**
1. Logga in på webbapplikationen.
2. Navigera till "Budgetanalys"-sidan.
3. Applicera ett datumfilter enligt TC52.1.
4. Klicka på "Återställ filter"-knappen.

**Förväntat resultat:**
* Datumfälten i filtret rensas.
* Diagrammet uppdateras och visar alla utgifter utan datumfiltrering.
* Den totala summan av utgifter återställs till att inkludera alla transaktioner.

#### TC12.7 Visa detaljerad utgiftstabell

**Användarfall:** PB053: Utgiftstabellvisning  
**Scenario:** Användaren vill se detaljerad information om utgifter per kategori i tabellform.  
**Förkrav:** Användaren måste vara inloggad och ha minst två utgiftstransaktioner med olika kategorier.

**Teststeg:**
1. Logga in på webbapplikationen.
2. Navigera till "Budgetanalys"-sidan.
3. Scrolla ner till tabellsektionen under diagrammet.

**Förväntat resultat:**
* En tabell visas med följande kolumner: Kategori, Belopp, Procent.
* Varje utgiftskategori visas på en egen rad.
* Beloppen formateras korrekt med valutasymbol (kr).
* Procenttalen formateras med en decimal (t.ex. "35,5%").
* Tabellen har en summeringsrad längst ner som visar totalsumman och 100%.
* Färgindikationer intill kategorinamnen matchar färgerna i cirkeldiagrammet.

#### TC12.8 Verifiera samstämmighet mellan diagram och tabell

**Användarfall:** PB053: Utgiftstabellvisning  
**Scenario:** Användaren vill försäkra sig om att diagrammet och tabellen visar samma data.  
**Förkrav:** Användaren måste vara inloggad och ha utgiftstransaktioner med olika kategorier.

**Teststeg:**
1. Logga in på webbapplikationen.
2. Navigera till "Budgetanalys"-sidan.
3. Jämför data som visas i cirkeldiagrammet med data i tabellen.
4. Kontrollera specifikt värden för den största och minsta utgiftskategorin.

**Förväntat resultat:**
* Samma kategorier finns representerade i både diagrammet och tabellen.
* Beloppen för varje kategori är identiska i både diagrammet och tabellen.
* Procentandelarna i tabellen motsvarar den visuella representationen i diagrammet.
* Totalbeloppet och 100% i tabellen stämmer överens med den sammanlagda summan av alla sektioner i diagrammet.

## Testhantering

### Testgenomförande

1. Tester genomförs manuellt efter varje implementation av en ny funktion.
2. Vid fel dokumenteras dessa för att sedan åtgärdas innan funktionen godkänns.
3. Regressionstest genomförs för att säkerställa att nya funktioner inte påverkar befintlig funktionalitet.

### Testrapportering

För varje test dokumenteras:

* Datum för testet
* Testutförare
* Resultat (Godkänt/Underkänt)
* Vid underkänt: beskrivning av felet och eventuella steg för att reproducera
```