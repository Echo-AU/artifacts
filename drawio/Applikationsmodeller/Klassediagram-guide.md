# Klassediagram-skill: sådan laves et klassediagram efter vores template

> **To stilarter i dette projekt.** `Klassediagram-template.drawio` (US-01) er en
> **fuld** klassediagram-stil: swimlanes med felter/metoder og relationer
> (§2–§9 nedenfor). De per-US `BE/FE/US*_N_*.drawio`-filers side **"2 -
> klasser"** bruger i stedet en **let inventar-stil**: flade bokse med kun
> `<<Stereotype>>` + navn, ingen felter/metoder, ingen pile, grupperet i
> kolonner efter stereotype. Den kumulative kæde af klassediagrammer (ét
> `US*_Klassediagram.drawio` pr. User Story, der bygger ovenpå det forrige og
> markerer nye klasser/linjer grønne) bruger **inventar-stilen**, fordi den
> skalerer langt bedre, når antallet af klasser vokser på tværs af flere User
> Stories — en fuld swimlane-stil med alle felter/metoder/relationer bliver
> hurtigt ulæselig i stor skala. §10 beskriver denne proces i detaljer.

Denne guide beskriver konventionerne i `Klassediagram-template.drawio` (siderne
**Legend**, **Backend**, **Frontend**) og fungerer som en opskrift til at lave
nye klassediagrammer for andre User Stories i samme stil. `Legend`-siden i
filen er bevidst tom (kun to stub-celler) — selve "nøglen" til diagrammet er
denne fil, udledt af de visuelle konventioner, som allerede er brugt
konsekvent på Backend- og Frontend-siden.

## 1. Overordnet struktur

- Én `.drawio`-fil pr. model-type (her: klassediagrammer), med **én side pr.
  lag**: `Backend` og `Frontend`. Et evt. tredje perspektiv (f.eks. et fælles
  overblik) kan få sin egen side.
- Hver User Story får sin egen **`umlFrame`** (et "cd"-ramme-symbol) på hver
  side, der viser præcis de klasser, der indgår i den user story — ikke hele
  modulets klassehierarki.
- Titel-formatet på rammen er altid:
  ```
  cd US-<nr>: <kort beskrivelse af scenariet>
  ```
  f.eks. `cd US-01: Registrer som <rolle> og verificér email`. Backend- og
  Frontend-rammen for samme US bruger **samme titeltekst**, så de to sider
  tydeligt hænger sammen.
- Style-streng for rammen:
  ```
  shape=umlFrame;whiteSpace=wrap;html=1;pointerEvents=0;width=<W>;height=<H>;align=left;
  ```
  `value` er `<b>cd US-XX:</b>&nbsp;<beskrivelse>`. Rammen tegnes **først**
  (bagvedliggende), og klasserne placeres indeni med en pæn margin (~40-100px
  fra rammens kant).

## 2. Klasseboks-opbygning

Alle "rigtige" klasser (ikke bare reference-noder, se §5) er en **swimlane**
med `childLayout=stackLayout`, så underliggende celler stables lodret
automatisk. Basestyle:

```
swimlane;fontStyle=0;align=center;verticalAlign=top;childLayout=stackLayout;
horizontal=1;startSize=<header-højde>;horizontalStack=0;resizeParent=1;
resizeParentMax=0;resizeLast=0;collapsible=0;marginBottom=0;html=1;
whiteSpace=wrap;spacingTop=6;
```

(Backend bruger `startSize=50`, Frontend bruger `startSize=46` — vælg én og
vær konsekvent inden for samme side.)

Swimlane-titlen (`value` på selve swimlane-cellen) har **altid** to linjer:

```html
<i>&lt;&lt;Stereotype&gt;&gt;</i><br><b>KlasseNavn</b>
```

— kursiv stereotype i guillemets øverst, fed klassenavn under.

### Compartments (børn af swimlane-cellen, i rækkefølge)

1. **Felter** — en `text`-celle med `align=left;verticalAlign=top;` og én
   `<div>`/`<br>` pr. felt, format: `+ navn: Type` (se §4 for
   synlighed/modifiers).
2. **Skillelinje** (kun hvis der både er felter og metoder) — en tynd linje:
   ```
   line;strokeWidth=1;fillColor=none;align=left;verticalAlign=middle;
   spacingTop=-1;spacingLeft=3;spacingRight=3;rotatable=0;labelPosition=right;
   points=[];portConstraint=eastwest;
   ```
   højde `8`, bredde = samme som swimlane.
3. **Metoder** — samme `text`-style som felter, én `<div>` pr. metode.

Klasser der **kun** har metoder (fx interfaces) eller **kun** felter (fx rene
data-DTO'er) udelader blot den manglende compartment og skillelinjen — brug
ikke en tom compartment.

## 3. Stereotyper

| Stereotype | Bruges til | Set i filen |
|---|---|---|
| `<<Boundary>>` | Det yderste lag der rammer omverdenen: HTTP-endpoints (backend), eller en infrastruktur-klasse der taler med DB/ekstern service (fx `IdentityService`); på frontend: HTTP-klient-services (`UsersApiService`) | `Register.<rolle>.Endpoint`, `IdentityService`, `UsersApiService` |
| `<<Controller>>` | Orkestrerings-/applikationslogik: request-handlers på backend; Angular-komponenter på frontend | `Register.<rolle>.Handler`, `RegisterComponent`, `LoginComponent` |
| `<<Entity>>` | Data-bærende klasser/DTO'er: requests, commands, results, domænemodeller | `Register.<rolle>.Request`, `Register.<rolle>.Command`, `RegisterResult` |
| `<<Interface>>` | C#-interfaces (**kun på Backend**, se §6) | `IEmailSender`, `IIdentityService` |
| `<<Service>>` | Konkret implementation af en `<<Interface>>` i egen kode | `ResendEmailSender` |
| `<<Enumeration>>` | Enums | `RegisterOutcome` |
| `<<UnitOfWork>>` | EF Core `DbContext` o.lign. | `UsersDbContext` |
| `<<Utility>>` | Statiske hjælpefunktioner/moduler uden instans-tilstand | `auth-validation`, `task.mapper` |
| `<<Framework>>` | Tredjeparts-/framework-kode (se §4 — altid rød) | `IResend`, `UserManager`, `IdentityUser<Guid>`, `Router`, `HttpClient` |
| `<<Command>>` | Et CQRS-kommando-objekt (skriver/ændrer) i Application-laget — bruges i stedet for `<<Entity>>`, selvom et Command rent teknisk også bare er en record/DTO | `CreateOrganizationTask.Command`, `UpdateTaskStatus.Command` |
| `<<Query>>` | Et CQRS-forespørgsels-objekt (læser) i Application-laget | `GetMyTasks.Query`, `GetTask.Query` |
| `<<Component>>` (kun Frontend) | Et generisk, genbrugeligt UI-widget uden forretningslogik (knapper, dialoger, inputs) — adskilt fra `<<Controller>>`, som er en side-/feature-komponent med egen logik | `ButtonComponent`, `DialogComponent`, `TextInputComponent`, `SegmentedControlComponent` |
| `<<Interceptor>>` (kun Frontend) | Et Angular HTTP-interceptor (fx tilføjer Authorization-header) | `authInterceptor` |
| `<<Model>>` (kun Frontend) | En ren data-form (TS `interface`/`type`/konstant) der er vigtig nok til at vise, selvom den teknisk er en interface — se §6, dette er en undtagelse til "interfaces udelades på Frontend" | `Task`, `TASK_STATUS`, `LabelValue`, `FieldErrors` |
| `<<Config>>` (kun Frontend) | En statisk konfigurations-konstant (ikke en klasse, men vigtig nok til at vise som reference) | `NAVIGATION` |

**Enum-stereotypens stavning afhænger af siden**: Backend skriver `<<Enumeration>>`
(stor forbogstav, formel UML-betegnelse, fx `RegisterOutcome`, `TaskStatus`),
Frontend skriver `<<enum>>` (lille e, spejler TypeScript's eget `enum`
nøgleord). Brug den rigtige afhængigt af hvilken side boksen står på.

Disse stereotyper er inspireret af ICONIX robustness-analyse
(Boundary/Controller/Entity), udvidet med egne kategorier for de
teknisk-nødvendige lag (`Service`, `Interface`, `Enumeration`, `UnitOfWork`,
`Utility`, `Framework`) som ikke findes i den klassiske trio.

**Vælg altid den stereotype der passer bedst** — brug ikke flere på samme
klasse. Hvis en klasse er svær at placere, spørg: "Rammer den omverdenen?"
(Boundary) → "Orkestrerer den en use case?" (Controller) → "Er den bare data?"
(Entity) → ellers vælg den mest specifikke tekniske kategori.

## 4. Farvekodning: eget vs. fremmed kode

**Rød (`fillColor=#f8cecc; strokeColor=#b85450`, evt. også
`swimlaneFillColor=#f8cecc`) betyder: koden er ikke produceret af gruppen selv**
— det er et framework, et NuGet/npm-bibliotek, eller en indbygget
platform-klasse (`IResend`, `UserManager`, `IdentityUser<Guid>`, `Router`,
`HttpClient`). Stereotypen på disse er altid `<<Framework>>`, men selve
rødfarven — ikke stereotypen — er den egentlige markør for "ikke vores kode".

**Alt andet (hvid/standard, `#FFFFFF` eller ingen eksplicit farve) betyder:
klassen er skrevet af gruppen selv**, uanset stereotype.

Tommelfingerregel når du laver en ny klasse:

1. Er klassen fra et framework/bibliotek/platform-API, I ikke selv har
   skrevet? → `<<Framework>>` + rød (`fillColor=#f8cecc;strokeColor=#b85450`).
2. Ellers → vælg den rette stereotype fra §3, behold standardfarven (hvid).

## 5. "Let" reference-noder (klasser der kun nævnes, ikke detaljeres)

Når en klasse optræder i diagrammet udelukkende for at vise en afhængighed
(fx `UsersDbContext` som `IdentityService` bruger, uden at dens medlemmer er
relevante her), kan den i stedet tegnes som en simpel boks **uden**
swimlane-compartments:

```
rounded=0;whiteSpace=wrap;html=1;fontStyle=1;
```
med `value`:
```html
<span style="font-weight: normal;"><i>&lt;&lt;Stereotype&gt;&gt;</i></span><div>KlasseNavn</div>
```

Et alternativ (set på Frontend-siden for `Router`/`HttpClient`) er stadig at
bruge en fuld swimlane, men lade metode-compartmentet være tomt (`<br>`).
Begge er gyldige — foretræk den simple boks (mindre plads, hurtigere at lave),
medmindre du forventer at skulle udfylde compartments senere.

## 6. Forskelle mellem Backend- og Frontend-siden

- **Interfaces vises kun på Backend.** Frontend-siden udelader
  `<<Interface>>`-klasser helt, selv hvor TypeScript teknisk har interfaces
  (fx request/response-kontrakttyper som `CreateOrganizationTaskRequest`) — de
  tegnes ikke som egne bokse på Frontend-siden for at holde den letlæselig.
  **Undtagelse:** en TS `interface`/`type`/konstant der repræsenterer en
  vigtig, delt data-form (fx domænemodellen `Task`, eller et opslag som
  `TASK_STATUS`) vises alligevel, men med stereotypen `<<Model>>` i stedet for
  `<<Interface>>` — se §3.
- Frontend bruger ikke `<<Entity>>` i dette eksempel (ingen rene data-klasser
  er med) — kun `<<Controller>>` (komponenter), `<<Boundary>>`
  (API-service), `<<Utility>>` (hjælpefunktioner) og `<<Framework>>`
  (Angular/browser-klasser).
- Feltnavne på Frontend bruger Angular-konventioner direkte i signaturen,
  f.eks. `# name: WritableSignal<string> {readonly}` — skriv signaturer som de
  rent faktisk står i koden, inkl. generics og modifiers (se §7).

## 7. Medlems-signaturer (felter og metoder)

Skriv signaturer, så de matcher kildekoden så tæt som muligt:

- **Synlighed** som UML-prefix: `+` public, `-` private, `#` protected.
- **Generics** skrives med `<...>` (HTML-escaped som `&lt;...&gt;` i XML'en),
  fx `Task&lt;RegisterResult&gt;`.
- **Modifier-tags** i `{}` efter typen matcher sprogets eget nøgleord:
  `{readonly}`, `{const}`.
- **Afledt/beregnet property**: prefix feltnavnet med `/`, fx
  `/Succeeded: bool {readonly}`.
- **Statiske metoder**: hele metodesignaturen pakkes i `<u>...</u>`
  (understreget) — standard UML-notation for `static`. Se fx
  `RegisterResult.Success()`/`Invalid()`/`EmailTaken()`.
- Bevar relevante sprog-attributter direkte i signaturen, hvis de har
  betydning for diagrammet, fx `[AsParameters] request: Request`.
- Metodeformat generelt: `navn(param: Type, param2: Type2): ReturnType`.

## 8. Relationstyper (pile)

Alle pile er `edge="1"` celler med `source`/`target` på de to swimlane-ID'er
(ikke på compartment-cellerne). Fire typer bruges konsekvent:

| Visuelt | Style-fragment | Betydning | Label |
|---|---|---|---|
| Solid linje, åben pilespids | `endArrow=open;endFill=0;...` (uden `dashed=1`) | **Association** — klassen har et felt typed som target-klassen | feltnavnet, fx `-resend`, `-identity`, `-api` |
| Stiplet linje, åben pilespids | `endArrow=open;endFill=0;dashed=1;...` | **Dependency** — klassen bruger target-klassen forbigående (parametertype, returtype, statisk kald), uden at gemme den som felt | `uses` (eller feltnavn hvis det reelt er en afhængighed af en statisk/utility-klasse) |
| Stiplet linje, åben (hul) trekant-pilespids | `endArrow=block;endFill=0;dashed=1;...` | **Implementerer/arver fra** — peger fra implementation/subklasse til interface/basisklasse | (intet — tomt `value`) |
| Solid linje, åben pilespids med label `creates` | `endArrow=open;endFill=0;...` | **Opretter en instans af** (factory-agtig relation) | `creates` |

Praktiske noter:

- Pilen peger **fra** klassen der afhænger/implementerer/opretter, **til**
  target-klassen (dvs. target = det der "ejes", "implementeres" eller
  "oprettes").
- `exitX/exitY/entryX/entryY` styrer hvor på boksens kant pilen forlader/
  rammer — brug dem til at undgå at streger krydser hinanden, men de har
  ingen semantisk betydning.
- Feltnavns-labels kan enten sættes direkte som pilens `value` (Backend-stil)
  eller som en separat `connectable="0"` `edgeLabel`-celle der er `parent` af
  pilen (Frontend-stil, bruges når flere pile fra samme kilde har brug for
  uafhængigt placerbare labels). Begge er gyldige — vælg én stil pr. side og
  hold dig til den.

## 9. Trin-for-trin: lav et nyt klassediagram for en User Story

1. **Identificér User Story'en** og giv den en kort dansk beskrivelse, fx
   `US-04a: <beskrivelse>`.
2. **Find de klasser der reelt indgår** i det kodeflow, US'en dækker — kig i
   relevante controllers/handlers/services/entities i backend og
   components/services i frontend. Tag kun det, der er relevant for denne
   User Story, ikke hele modulet.
3. **Tildel stereotype** til hver klasse ud fra tabellen i §3.
4. **Afgør farve**: er klassen skrevet af gruppen (standard/hvid) eller er
   det framework-/biblioteks-/platformkode (rød, `<<Framework>>`)?
5. **Byg hver klasseboks** som en swimlane (§2): titel-compartment med
   stereotype+navn, evt. felt-compartment, evt. skillelinje, evt.
   metode-compartment. Skriv signaturer efter konventionerne i §7.
6. **Tegn relationerne** mellem klasserne ud fra tabellen i §8 — vælg
   association/dependency/implements/creates efter hvad koden faktisk gør.
7. **Udelad interfaces på Frontend-siden** (§6), selv hvis de findes i koden.
8. **Pak det hele ind i en `umlFrame`** med titlen
   `cd US-XX: <beskrivelse>` — samme titel på Backend- og Frontend-siden for
   samme US.
9. **Placér frames for forskellige User Stories ved siden af hinanden** på
   samme side (eller på en ny side, hvis pladsen bliver for trang), så hver
   US forbliver visuelt afgrænset og let at følge.
10. **Tjek til sidst**: stemmer farve/stereotype-brug overens med resten af
    filen? Er alle pile korrekt rettet (fra afhængig til afhængt)? Er
    signaturerne tro mod den faktiske kode?

## 10. Den kumulative inventar-stil (ét klassediagram pr. User Story, der bygger videre)

Når målet er en **serie** af klassediagrammer — ét pr. User Story i
`Applikationsmodeller/US*/`, hvor hvert nyt diagram bygger ovenpå det
foregående — bruges **ikke** §2-§9's fulde swimlane-stil med
felter/metoder/relationer. Den bliver ulæselig i stor skala (mange bokse +
mange pile = "spaghetti"). Brug i stedet den lette **inventar-stil**, som
allerede findes i hver User Storys egne `BE/US*_N_*.drawio` og
`FE/US*_N_*.drawio`-filer, på siden **"2 - klasser"**.

### Boksestil (ingen swimlane, ingen felter/metoder)

```
rounded=0;whiteSpace=wrap;html=1;fontStyle=1;
```
(+ `fillColor=#f8cecc;strokeColor=#b85450;` hvis `<<Framework>>`, se §4)

`value`:
```html
<span style="font-weight: normal;"><i>&lt;&lt;Stereotype&gt;&gt;</i></span><div>KlasseNavn</div>
```

Fast størrelse `height=50`, `width≈235`. **Ingen compartments, ingen pile
mellem boksene** — diagrammet er en ren, grupperet oversigt over hvilke
klasser der indgår, ikke et detaljeret relations-/API-diagram (det findes i
stedet i samme mappes "3 - sekvens m. klasser"-side, som et sekvensdiagram).

### Proces pr. ny User Story

1. **Find kildematerialet**: hver User Story-mappe (`US4a/`, `US5/`, …) har
   allerede `BE/US*_N_*.drawio` og `FE/US*_N_*.drawio` for hvert del-flow i
   den User Story. Åbn hver fils side **"2 - klasser"** — det er den
   oversigt, der allerede er identificeret manuelt, og er facit for hvilke
   klasser der skal med.
2. **Lav unionen** af alle del-flows' "2 - klasser"-sider for denne User
   Story (fx US4a har to: Create og Publish) — fjern dubletter.
3. **Sammenlign med forrige User Storys kumulative klassediagram**
   (`US<forrige>_Klassediagram.drawio`): enhver klasse der optræder nu, men
   ikke fandtes i det forrige diagram, er **ny** → farvelæg den grøn
   (`fillColor=#d5e8d4;strokeColor=#82b366;`, samme farve som en "succes"
   sluttilstand i state machine-diagrammerne). Klasser der allerede fandtes,
   beholder deres oprindelige farve (hvid, eller rød hvis `<<Framework>>`).
   Den allerførste User Story i kæden har ingen "forrige" at sammenligne med,
   så intet er grønt der.
4. **Gruppér i kolonner efter stereotype** (fx Backend: Boundary → Controller
   → Command → Query → Service → Interface → UnitOfWork → Entity; Frontend:
   Controller → Component → Boundary → Interceptor → Service → Framework →
   Config → Model → enum), stablet lodret inden for hver kolonne. Det giver
   en forudsigelig, letlæselig struktur der er nem at blive ved med at
   udvide.
5. **Pak det hele ind i én `umlFrame`** pr. side, titel `cd US<N>:
   <beskrivelse>`.
6. **Gem som ét `.drawio`-fil med to sider** (`Backend`, `Frontend`) i User
   Storyens egen mappe, fx `US4a/US4a_Klassediagram.drawio`.
7. Vis resultatet og **vent på verifikation**, før næste User Story i kæden
   påbegyndes.
