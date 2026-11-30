# Testguide – Gherkin-scenarier for Task-domænet

Denne guide beskriver, hvordan du manuelt afprøver scenarierne i [`gherkin-test.tex`](gherkin-test.tex) (US4a–US8) mod den kørende applikation, og hvordan du registrerer resultaterne i [`gherkin-test-resultater.md`](gherkin-test-resultater.md).

Der findes ikke en automatiseret Gherkin/Cucumber-opsætning i `echo-backend` eller `echo-frontend` endnu (ingen SpecFlow/Reqnroll, ingen `.feature`-filer) – `.tex`-filen er den skrevne specifikation, og testene køres manuelt i browseren.

## 1. Start miljøet

| Trin | Kommando / handling | Kør hvor |
|---|---|---|
| 1 | `docker compose up -d` | `echo-backend` (PostgreSQL på `localhost:5432`) |
| 2 | `dotnet run --project EchoBackend` | `echo-backend` (migrerer og seeder automatisk i Development; API + Scalar-docs på `/scalar`) |
| 3 | `npm run start-prod` | `echo-frontend` |
| 4 | Åbn `http://localhost:4200` | browser |

**Brug `npm run start-prod`, ikke `npm start`.** `npm start` kører med `devMode: true` og tilbyder dummy-login pr. rolle, der **aldrig kalder backend** (se `echo-frontend/README.md`). Ingen af nedenstående scenarier kan afvikles korrekt i den tilstand, fordi der ikke oprettes rigtige opgaver, ansøgninger, escrow-reservationer eller bedømmelser i databasen. `npm run start-prod` bruger produktionskonfigurationen (`devMode: false`) og proxyer `/api` til `http://localhost:5293` (se `echo-frontend/proxy.conf.json`), så login og alle handlinger rammer den rigtige backend.

## 2. Testbrugere

Gherkin-scenarierne bruger faste navne (Torben som Organization; Simon, Rene og Lasse som Peers). To muligheder:

**A. Opret de navngivne brugere (anbefalet – 1:1 med teksten i `.tex`-filen)**

1. Gå til `/register` → "Opret bruger".
2. Opret Torben som **Organization** (navn + CVR, fx `10203040`), og Simon, Rene og Lasse som **Peer** (kun navn).
3. Brug en adgangskode på mindst 8 tegn med mindst ét stort bogstav og ét tal (fx `EchoTest123`).
4. Efter oprettelse skal kontoen emailbekræftes, før login virker. Lokalt er `Resend:ApiKey` ikke sat, så verifikationslinket bliver **logget til backend-konsollen** i stedet for sendt (`LoggingEmailSender`): kig efter en linje som `Email to ... (Email verification): http://localhost:4200/verify-email?...` i terminalen, hvor `dotnet run` kører, og åbn linket i browseren.
5. Log herefter ind som den pågældende bruger.

**B. Genbrug de seedede testbrugere (hurtigere, men navnene passer ikke 1:1)**

Når `Database:SeedDevelopmentData` er `true` (standard i `appsettings.Development.json`), opretter backend automatisk disse verificerede konti ved opstart:

| Rolle | Navn | Email | Adgangskode |
|---|---|---|---|
| Organization | Grønne Fingre Aarhus | `organization@echo.local` | `EchoDev123` |
| Peer | Anna Madsen | `anna.peer@echo.local` | `EchoDev123` |
| Peer | Mikkel Jensen | `mikkel.peer@echo.local` | `EchoDev123` |
| Peer | Sofie Nielsen | `sofie.peer@echo.local` | `EchoDev123` |

Hvis du bruger disse, så læs mentalt "Torben" som Organization-kontoen og "Simon"/"Rene"/"Lasse" som de tre Peers, når du følger scenarierne. Bemærk at disse konti i forvejen har seedede opgaver og ansøgninger (til generel udforskning af appen) – de matcher **ikke** de konkrete opgaver (`Strandrensning i Aarhus`, `Hjælp til flytning` osv.), som scenarierne forudsætter. Du skal stadig selv oprette de opgaver, der er beskrevet i hver features baggrund/datablok (se §3).

## 3. Sådan afvikles et scenarie

- Hver `\egenskab` (feature) har sin egen `\baggrund` (Given-forudsætninger) og er **uafhængig** af de andre. Opgaver med samme titel i flere features (fx `Strandrensning i Aarhus` optræder i US4a, US5, US6, US7 og US8) er **ikke** den samme rækkeopgave i databasen – det er den samme fiktive opgave genbrugt i flere specifikationer. Opret en **ny** opgave, der matcher den konkrete features baggrund, før du tester dens scenarier.
- For et almindeligt `\scenarie`: følg Given → When → Then trin for trin i UI'en, og sammenlign den faktiske opførsel med `\Saa`/`\Og`-linjerne.
- For et `\abstraktscenarie` (Scenario Outline): afvikl scenariet én gang **per række** i den tilhørende `\eksempler`-tabel. Hver række er sit eget testcase i resultattabellen (se §5).
- `\fejler{...}` markerer et scenarie, vi allerede ved fejler i den nuværende kode, med en forklaring af hvorfor. Disse **forventes at fejle** – bekræft, at opførslen matcher forklaringen, og registrér det som en bekræftet kendt fejl, ikke som en ny bug. Hvis et `\fejler`-scenarie i stedet består, eller fejler på en anden måde end beskrevet, er det værd at undersøge og notere (koden kan være rettet, eller noten er forældet).

## 4. US7 er fælles for Organization- og Peer-opgaver

US7 er skrevet ud fra ét samlet systemsekvensdiagram og tester begge Poster-typer:

- Backend har ingen rollespecifik gren for accept/afvisning (`TaskApplicationService` kigger kun på `Task.CreatedByUserId`, uanset om Posteren er en Organization eller en Peer).
- Frontend bruger samme `task-details`-komponent for begge.

De fleste af US7's scenarier er derfor skrevet som ét `\abstraktscenarie` med to eksempelrækker: én hvor Torben (Organization) er Poster på `Strandrensning i Aarhus`, og én hvor Simon (Peer) er Poster på `Hjælp til flytning`. Kør **begge rækker** for hvert af disse scenarier – det er sådan, vi stadig dækker begge opgavetyper uden at duplikere hele feature-filen. To scenarier (kapacitetstjekket "opgaven er fuld" og den kendte fejl om automatisk afvisning) er kun skrevet ud for Organization-opgaven, med en note i `.tex`-filen om hvorfor (samme kode, ingen rollegren, og Peer-fixturen har ikke en tredje ansøger at teste med).

## 5. Registrering af resultater

Brug [`gherkin-test-resultater.md`](gherkin-test-resultater.md). Tabellen har én række per testcase (hver eksempelrække under et `\abstraktscenarie` tæller som sin egen række). Udfyld:

- **Resultat**: `Bestået`, `Fejlet`, `Kendt fejl (bekræftet)`, `Kendt fejl (afviger)`, `Blokeret` eller `Ikke testet`.
- **Dato** og **Tester**.
- **Note**: kort beskrivelse ved afvigelser – hvad skete der i stedet, skærmbillede/fejlbesked, evt. link til en bug.

"Vi er godt med nogle, der fejler" gælder de scenarier, der allerede er markeret med `\fejler{...}` i `.tex`-filen – de er forventede og dokumenterede. Et scenarie **uden** `\fejler`, som alligevel fejler, er en reel afvigelse og bør noteres som `Fejlet`, ikke accepteres stiltiende.

## 6. Oprydning

Databasen er persistent mellem kørsler (data fra tidligere testrunder bliver liggende). Det er som udgangspunkt fint, da hver feature opretter sine egne, navngivne opgaver. Vil du starte helt forfra: `docker compose down -v` i `echo-backend` (sletter volumen) og kør trin 1–2 i §1 igen – migrationer og udviklingsseed oprettes på ny.
