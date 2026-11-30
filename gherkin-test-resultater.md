# Resultater – Gherkin-scenarier for Task-domænet

Testet af Lasse den 2026-11-30 mod lokalt opsat miljø (jf. [`gherkin-test-guide.md`](gherkin-test-guide.md)). Hver eksempelrække under et Scenario Outline (`\abstraktscenarie`) har sin egen række.

**Forventet** afspejler, hvad `gherkin-test.tex` foreskriver: `Bestået`, eller `Kendt fejl` for scenarier markeret med `\fejler{...}` i filen.

**Resultat-værdier:**

| Værdi | Betydning |
|---|---|
| Bestået | Opførslen matcher scenariet fuldt ud |
| **Delvist bestået** | Kerneadfærden er korrekt, men et delelement (fx en specifik fejltekst) mangler eller afviger |
| **Fejlet** | Uventet afvigelse fra et scenarie, der ikke er markeret som kendt fejl – reel defekt |
| *Kendt fejl (bekræftet)* | Scenariet fejler som forventet, jf. `\fejler`-forklaringen i `.tex`-filen |
| Kendt fejl (afviger) | Scenariet fejler, men på en anden måde end `\fejler`-forklaringen beskriver |
| Blokeret | Kunne ikke afprøves (fx manglende testdata eller miljøproblem) |
| Ikke testet | Endnu ikke afviklet |

## US4a.1 – Opret organisationsopgave

| # | Scenario | Variant / eksempel | Forventet | Resultat | Dato | Tester | Note |
|---|---|---|---|---|---|---|---|
| 1 | Opret aktivitet -- succesfuld oprettelse som kladde | – | Bestået | Bestået | 2026-11-30 | Lasse | Oprettes som forventet |
| 2 | Opret aktivitet -- påkrævet felt mangler | felt = Titel | Bestået | Bestået | 2026-11-30 | Lasse | Fejlbesked fremvises ("Skriv en title" – bemærk: tjek om teksten skal være "titel") |
| 3 | Opret aktivitet -- påkrævet felt mangler | felt = Beskrivelse | Bestået | Bestået | 2026-11-30 | Lasse | Påkrævede felter fremhæves, hvis ikke udfyldt |
| 4 | Opret aktivitet -- påkrævet felt mangler | felt = Kategori | Bestået | **Delvist bestået** | 2026-11-30 | Lasse | Opgaven kan ikke oprettes (korrekt), men der vises slet ingen fejlbesked – manglende feedback til brugeren |
| 5 | Opret aktivitet -- påkrævet felt mangler | felt = Lokation | Bestået | Bestået | 2026-11-30 | Lasse | Fejlbesked vises, når Lokation ikke er udfyldt |
| 6 | Opret aktivitet -- påkrævet felt mangler | felt = Dato | Bestået | Bestået | 2026-11-30 | Lasse | Fejlbesked vises, når Dato ikke er udfyldt |
| 7 | Opret aktivitet -- påkrævet felt mangler | felt = Tidsrum | Bestået | Bestået | 2026-11-30 | Lasse | Fejlbesked vises, når Tidsrum ikke er udfyldt |
| 8 | Opret aktivitet -- ugyldig Karma Koin-belønning | belønning = 0 | Bestået | Bestået | 2026-11-30 | Lasse | Opgaven kan ikke oprettes med KK = 0; fejlbesked vises |
| 9 | Opret aktivitet -- ugyldig Karma Koin-belønning | belønning = 2,5 | Bestået | **Delvist bestået** | 2026-11-30 | Lasse | Opgaven kan ikke oprettes med 2,5 (korrekt), men ingen specifik fejlbesked vises for dette tilfælde |
| 10 | Opret aktivitet -- maks. antal deltagere kan ikke komme under 1 | – | Bestået | Bestået | 2026-11-30 | Lasse | "--"-knappen deaktiveres korrekt ved 1 deltager *(note var ufuldstændig i udkastet – uddyb ved lejlighed)* |
| 11 | Opret aktivitet -- dato ligger i fortiden | – | Kendt fejl | *Kendt fejl (bekræftet)* | 2026-11-30 | Lasse | Formularen validerer kun, at en dato er valgt, ikke at den ligger i fremtiden |

## US4a.2 – Publicer organisationsopgave

| # | Scenario | Variant / eksempel | Forventet | Resultat | Dato | Tester | Note |
|---|---|---|---|---|---|---|---|
| 12 | Publicer aktivitet -- succesfuld offentliggørelse | – | Bestået | Bestået | 2026-11-30 | Lasse | Opfyldes |
| 13 | Publicer aktivitet -- en publiceret opgave kan ikke publiceres igen | – | Bestået | Bestået | 2026-11-30 | Lasse | Kan ikke publiceres igen |
| 14 | Publicer aktivitet -- maks. antal deltagere er låst efter publicering | – | Bestået | Bestået | 2026-11-30 | Lasse | Maks. antal deltagere kan ikke øges efter publicering |
| 15 | Slet kladde -- en kladde kan slettes før publicering | – | Bestået | Bestået | 2026-11-30 | Lasse | Kladde slettes uden problemer |

## US4b.1 – Opret peer-opgave

| # | Scenario | Variant / eksempel | Forventet | Resultat | Dato | Tester | Note |
|---|---|---|---|---|---|---|---|
| 16 | Opret peer-opgave -- succesfuld oprettelse som kladde | – | Bestået | Bestået | 2026-11-30 | Lasse | Består |
| 17 | Opret peer-opgave -- belønning uden for det tilladte interval | belønning = 9 | Bestået | Bestået | 2026-11-30 | Lasse | Består |
| 18 | Opret peer-opgave -- belønning uden for det tilladte interval | belønning = 50001 | Bestået | Bestået | 2026-11-30 | Lasse | Fuldføres som forventet |
| 19 | Opret peer-opgave -- belønning uden for det tilladte interval | belønning = abc | Bestået | Bestået | 2026-11-30 | Lasse | Fuldføres som forventet |
| 20 | Opret peer-opgave -- påkrævet felt mangler | felt = Titel | Bestået | Bestået | 2026-11-30 | Lasse | Fuldføres korrekt |
| 21 | Opret peer-opgave -- påkrævet felt mangler | felt = Kategori | Bestået | Bestået | 2026-11-30 | Lasse | Fuldføres korrekt |
| 22 | Opret peer-opgave -- påkrævet felt mangler | felt = Dato | Bestået | Bestået | 2026-11-30 | Lasse | Fuldføres korrekt |
| 23 | Opret peer-opgave -- påkrævet felt mangler | felt = Lokation | Bestået | Bestået | 2026-11-30 | Lasse | Fuldføres korrekt |

## US4b.2 – Publicer peer-opgave

| # | Scenario | Variant / eksempel | Forventet | Resultat | Dato | Tester | Note |
|---|---|---|---|---|---|---|---|
| 24 | Publicer peer-opgave -- belønningen reserveres i escrow | – | Bestået | Bestået | 2026-11-30 | Lasse | Efter publicering reserveres beløbet til opgaven |
| 25 | Publicer peer-opgave -- betalingen bliver afvist | – | Bestået | **Fejlet** | 2026-11-30 | Lasse | Betalingsmodulet er mocket, så et reelt afvist kort kan ikke fremprovokeres endnu – scenariet kan ikke bekræftes i den nuværende implementering |
| 26 | Annuller peer-opgave -- reserveret beløb bliver refunderet | – | Bestået | Bestået | 2026-11-30 | Lasse | Beløb refunderes til brugerens saldo på platformen (udbetales ikke til "kortet") |

## US5 – Gennemse og ansøg til opgaver

| # | Scenario | Variant / eksempel | Forventet | Resultat | Dato | Tester | Note |
|---|---|---|---|---|---|---|---|
| 27 | Gennemse opgaver -- kun andres åbne opgaver vises | – | Bestået | Bestået | 2026-11-30 | Lasse | Kun andres OPEN-opgaver vises i "Find opgaver" |
| 28 | Gennemse opgaver -- søgning | søgning = Strand → Strandrensning i Aarhus | Bestået | Bestået | 2026-11-30 | Lasse | Søgning virker |
| 29 | Gennemse opgaver -- søgning | søgning = Nørrebro → Hjælp til flytning | Bestået | Bestået | 2026-11-30 | Lasse | Søgning virker |
| 30 | Gennemse opgaver -- søgning | søgning = Torben → Strandrensning i Aarhus | Bestået | Bestået | 2026-11-30 | Lasse | Søgning virker |
| 31 | Gennemse opgaver -- søgning | søgning = Flytning → Hjælp til flytning | Bestået | Bestået | 2026-11-30 | Lasse | Søgning virker |
| 32 | Gennemse opgaver -- søgning uden resultater | – | Bestået | Bestået | 2026-11-30 | Lasse | Søgning virker |
| 33 | Ansøg til opgave -- succesfuld ansøgning | – | Bestået | Bestået | 2026-11-30 | Lasse | Ansøgning virker – kan ses under "Mine bidrag" |
| 34 | Ansøg til opgave -- har allerede ansøgt | – | Bestået | Bestået | 2026-11-30 | Lasse | Der kan ikke sendes en ny ansøgning til en opgave, brugeren allerede har ansøgt til |
| 35 | Ansøg til opgave -- opgaven er allerede startet | – | Bestået | Bestået | 2026-11-30 | Lasse | Der kan ikke ansøges til en opgave, som er startet |
| 36 | Ansøg til opgave -- egen opgave | – | Bestået | Bestået | 2026-11-30 | Lasse | Der kan ikke ansøges til egen opgave |
| 37 | Ansøg til opgave -- med en motiveret besked | – | Kendt fejl | *Kendt fejl (bekræftet)* | 2026-11-30 | Lasse | Frontend sender altid message = null; intet beskedfelt i UI'et |

## US6 – Træk ansøgning tilbage

| # | Scenario | Variant / eksempel | Forventet | Resultat | Dato | Tester | Note |
|---|---|---|---|---|---|---|---|
| 38 | Træk ansøgning tilbage -- afventende ansøgning | – | Bestået | Bestået | 2026-11-30 | Lasse | En Peer kan trække en ansøgning tilbage, mens den afventer svar |
| 39 | Træk ansøgning tilbage -- fortryd i dialogen | – | Bestået | Bestået | 2026-11-30 | Lasse | En bruger kan fortryde "Træk anmodning tilbage" i dialogen |
| 40 | Forlad opgave -- accepteret deltager trækker sig | – | Bestået | Bestået | 2026-11-30 | Lasse | En bruger kan forlade en opgave, vedkommende er blevet accepteret til |
| 41 | Træk ansøgning tilbage -- opgaven er afsluttet | – | Bestået | Bestået | 2026-11-30 | Lasse | En bruger kan ikke trække sin ansøgning tilbage, efter opgaven er afsluttet |
| 42 | Træk ansøgning tilbage -- ansøg igen efter tilbagetrækning | – | Kendt fejl | *Kendt fejl (bekræftet)* | 2026-11-30 | Lasse | Unikt indeks (TaskId, PeerId) forhindrer en ny ansøgning – modsat scenariets "Så" (ny ventende ansøgning), jf. noten i `.tex`. **Rettet fra "Bestået": noten beskriver netop den kendte begrænsning, der forhindrer det forventede udfald** |
| 43 | Forlad opgave -- sidste deltager forlader en startet opgave | – | Kendt fejl | *Kendt fejl (bekræftet)* | 2026-11-30 | Lasse | Backend tillader sidste deltager at forlade en IN_PROGRESS-opgave uden fejlbesked (åben beslutning i koden). **Rettet fra "Bestået" af samme grund som #42** |

## US7 – Accepter ansøgning til opgave (Organization- og Peer-opgave)

| # | Scenario | Variant / eksempel | Forventet | Resultat | Dato | Tester | Note |
|---|---|---|---|---|---|---|---|
| 44 | Gennemgå ansøgninger -- oversigt | Organization-opgave (Torben) | Bestået | Bestået | 2026-11-30 | Lasse | Ansøgninger kan gennemgås på opgaven |
| 45 | Gennemgå ansøgninger -- oversigt | Peer-opgave (Simon) | Bestået | Bestået | 2026-11-30 | Lasse | Ansøgninger kan gennemgås på opgaven |
| 46 | Accepter ansøgning -- succesfuld | poster = Torben (Organization) | Bestået | Bestået | 2026-11-30 | Lasse | En ansøgning kan accepteres |
| 47 | Accepter ansøgning -- succesfuld | poster = Simon (Peer) | Bestået | Bestået | 2026-11-30 | Lasse | En ansøgning kan accepteres |
| 48 | Accepter ansøgning -- opgaven er fuld | Organization-opgave (Torben) | Bestået | Bestået | 2026-11-30 | Lasse | En ansøgning kan ikke accepteres, når opgaven er fuld |
| 49 | Afvis ansøgning | poster = Torben (Organization) | Bestået | Bestået | 2026-11-30 | Lasse | En ansøgning kan afvises |
| 50 | Afvis ansøgning | poster = Simon (Peer) | Bestået | Bestået | 2026-11-30 | Lasse | En ansøgning kan afvises |
| 51 | Accepter ansøgning -- en afgjort ansøgning kan ikke accepteres igen | poster = Torben (Organization) | Bestået | Bestået | 2026-11-30 | Lasse | En allerede afgjort ansøgning kan ikke efterfølgende accepteres |
| 52 | Accepter ansøgning -- en afgjort ansøgning kan ikke accepteres igen | poster = Simon (Peer) | Bestået | Bestået | 2026-11-30 | Lasse | En allerede afgjort ansøgning kan ikke efterfølgende accepteres |
| 53 | Accepter ansøgning -- kun Poster kan acceptere | poster = Torben (Organization) | Bestået | Bestået | 2026-11-30 | Lasse | Kun Posteren af en opgave kan acceptere ansøgninger |
| 54 | Accepter ansøgning -- kun Poster kan acceptere | poster = Simon (Peer) | Bestået | Bestået | 2026-11-30 | Lasse | Kun Posteren af en opgave kan acceptere ansøgninger |
| 55 | Accepter ansøgning -- plads bliver ledig, når en deltager forlader opgaven | poster = Torben (Organization) | Bestået | Bestået | 2026-11-30 | Lasse | Pladsen frigøres, og en ny ansøgning kan efterfølgende accepteres |
| 56 | Accepter ansøgning -- plads bliver ledig, når en deltager forlader opgaven | poster = Simon (Peer) | Bestået | Bestået | 2026-11-30 | Lasse | Samme som ovenfor |
| 57 | Start opgave -- uden valgte deltagere | poster = Torben (Organization) | Bestået | Bestået | 2026-11-30 | Lasse | En opgave kan ikke startes med 0 deltagere |
| 58 | Start opgave -- uden valgte deltagere | poster = Simon (Peer) | Bestået | Bestået | 2026-11-30 | Lasse | En opgave kan ikke startes uden deltagere |
| 59 | Start opgave -- med valgte deltagere | poster = Torben (Organization) | Bestået | Bestået | 2026-11-30 | Lasse | Opgaven kan startes, når mindst 1 deltager er valgt |
| 60 | Start opgave -- med valgte deltagere | poster = Simon (Peer) | Bestået | Bestået | 2026-11-30 | Lasse | Opgaven kan startes, når mindst 1 deltager er valgt |
| 61 | Opgaven bliver fuld -- resterende ansøgninger afvises automatisk | Organization-opgave (Torben) | Kendt fejl | *Kendt fejl (bekræftet)* | 2026-11-30 | Lasse | Ikke implementeret endnu (TODO i `TaskApplicationService.AcceptAsync`) |

## US8 – Bedøm deltagere ved afslutning af opgave

| # | Scenario | Variant / eksempel | Forventet | Resultat | Dato | Tester | Note |
|---|---|---|---|---|---|---|---|
| 62 | Afslut opgave -- alle deltagere bedømmes og opgaven afsluttes | – | Bestået | Bestået | 2026-11-30 | Lasse | Korrekt |
| 63 | Afslut opgave -- afbryd bedømmelsen undervejs | – | Bestået | Bestået | 2026-11-30 | Lasse | Korrekt |
| 64 | Afslut peer-opgave -- belønning udbetales og ubrugte pladser refunderes | – | Bestået | Bestået | 2026-11-30 | Lasse | Korrekt |
| 65 | Bedøm deltager -- opgaven er ikke startet | – | Bestået | Bestået | 2026-11-30 | Lasse | En deltager kan ikke bedømmes, før opgaven er startet |
| 66 | Bedøm deltager -- en deltager kan kun bedømmes én gang | – | Bestået | Bestået | 2026-11-30 | Lasse | En deltager kan kun bedømmes én gang |
| 67 | Bedøm deltager -- ugyldig score | score = 0 | Bestået | Bestået | 2026-11-30 | Lasse | Korrekt |
| 68 | Bedøm deltager -- ugyldig score | score = 6 | Bestået | Bestået | 2026-11-30 | Lasse | Korrekt |
| 69 | Bedøm deltager -- bedømmelsen vises på deltagerens profil | – | Kendt fejl | Bestået | 2026-11-30 | Lasse | Vises på profil-fanen – **afviger fra specifikationen**: `.tex` forventede dette som en kendt fejl (ingen Peer-entitet til at opdatere gennemsnit/antal), men bedømmelsen vises korrekt. Tjek om `RatingService`-TODO'en er løst, og opdatér `\fejler`-noten i `.tex`, hvis det er bekræftet |

## Opsummering

| Total | Bestået | Delvist bestået | Fejlet | Kendt fejl (bekræftet) | Kendt fejl (afviger) | Blokeret | Ikke testet |
|---|---|---|---|---|---|---|---|
| 69 | 60 | 2 | 1 | 5 | 1 | 0 | 0 |

## Opfølgningspunkter

Fund, der er værd at handle på, ud over de allerede dokumenterede kendte fejl i `.tex`-filen:

1. **#4 og #9 – manglende/upræcis fejlfeedback.** Oprettelse blokeres korrekt, men brugeren får ingen (#4) eller ingen specifik (#9) fejlbesked. Værd at melde som en separat UI-bug, uafhængigt af denne testrunde.
2. **#25 – betalingsafvisning kan ikke testes.** Betalingsmodulet er mocket, så scenariet ikke kan bekræftes i den nuværende implementering. Bør enten markeres med `\fejler{...}` i `.tex`, eller genafprøves, når en rigtig betalings-integration findes.
3. **#42 og #43 – rettet fra "Bestået" til "Kendt fejl (bekræftet)".** Begge noter beskriver netop den kendte begrænsning fra `.tex`-filens `\fejler`-forklaring (unikt ansøgningsindeks; sidste deltager kan forlade en IN_PROGRESS-opgave), hvilket modsiger en "Bestået"-vurdering. Dobbelttjek gerne, at omklassificeringen er korrekt.
4. **#69 – afviger fra specifikationen.** `.tex`-filen markerer scenariet som en kendt fejl (`RatingService`-TODO), men testen viste korrekt visning. Undersøg om TODO'en er løst, og opdatér `gherkin-test.tex`, hvis det er tilfældet.
