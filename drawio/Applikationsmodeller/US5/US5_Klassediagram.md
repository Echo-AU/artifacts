# US5: Peer ansøger til en Task — Klassediagram (delta)

Dette dokument bygger ovenpå [`US4b_Klassediagram.md`](../US4b/US4b_Klassediagram.md)
(der selv bygger på [`US4a_Klassediagram.md`](../US4a/US4a_Klassediagram.md)) og
gentegner ikke deres klasser — se dem for alt, der ikke nævnes her. Samme
delta-princip som i US4b: **Nye klasser** vises i fuld detalje; **nye
metoder/attributter** på allerede-kendte klasser vises som en tilføjelse,
ikke en gentegning; en klasse der kun optræder som mål for en ny relation
(uden sin egen `class`-blok her) er uændret og allerede fuldt beskrevet
tidligere i kæden.

Klasserne er identificeret ud fra denne User Storys egen "2 - klasser"-side
(`US5/BE/US5_ApplyToTask.drawio` og `US5/FE/US5_ApplyToTask.drawio`).

**Scope-afgrænsning, samme øvelse som for `PeerTask`/`Contribution` i
US4a/US4b**: at ansøge til en Task rører kun `Task` (læses) og
`TaskApplication` (oprettes). `Contribution` optræder på facit-siden, og den
*er* reelt relevant her — men kun som en `LEFT JOIN` i `GetMineAsync`, for at
vise om en allerede godkendt ansøgning har fået en Contribution (ikke noget
denne User Story selv opretter). Den vises derfor som en let
reference-entitet, ligesom `Account`/`Transaction`/`LedgerEntry` i US4b.

## Backend

### Nye klasser

| Klasse | Stereotype | Rolle |
|---|---|---|
| `GetOpenTasksEndpoint` | «Boundary» | HTTP GET /tasks — alle OPEN Tasks, undtagen Peerens egne. |
| `GetMyApplicationsEndpoint` | «Boundary» | HTTP GET — Peerens egne Applications, alle statusser. |
| `ApplyToTaskEndpoint` | «Boundary» | HTTP POST — Peer ansøger til en Task (opretter en PENDING `TaskApplication`). |
| `ApplicationOutcomeResults` | «Boundary» | Oversætter et `ApplicationOutcome` til det rigtige HTTP-svar — parallel til `TaskOutcomeResults`, ikke en genbrug af den. |
| `GetOpenTasks.Handler` | «Controller» | Orkestrerer GET /tasks — ren gennemstilling til `ITaskService.GetOpenAsync`. |
| `GetMyApplications.Handler` | «Controller» | Orkestrerer GET egne Applications — ren gennemstilling til `ITaskApplicationService.GetMineAsync`. |
| `ApplyToTask.Handler` | «Controller» | Orkestrerer selve ansøgningen — ren gennemstilling til `ITaskApplicationService.ApplyAsync`. |
| `GetOpenTasks.Query` | «Query» | Input til `GetOpenTasks.Handler`. |
| `GetMyApplications.Query` | «Query» | Input til `GetMyApplications.Handler`. |
| `ApplyToTask.Command` | «Command» | Input til `ApplyToTask.Handler`. |
| `ITaskApplicationService` | «Interface» | Kontrakt for `TaskApplicationService` (kun 2 af 7 metoder US5 bruger: `ApplyAsync`, `GetMineAsync` — `WithdrawAsync` hører til US6, `AcceptAsync`/`RejectAsync`/`GetForTaskAsync` til US7; `GetAsync` er ikke krævet af nogen User Story endnu). |
| `TaskApplicationService` | «Service» | Al forretningslogik for Applications. Samme `TasksDbContext` som `TaskService` — ingen ny DbContext. |
| `TaskApplication` | «Entity» | En Peers ansøgning til en Task. Kun de felter US5 bruger er vist; `Accept()`/`Reject()`/`Withdraw()` hører til US6/US7. |
| `Contribution` | «Entity» | Kun refereret (ikke oprettet) — `GetMineAsync` left-joiner den for at vise, om en accepteret ansøgning har et tilhørende bidrag. Oprettes først i US7. |
| `ApplicationOutcome` | «Enumeration» | Kun de 5 værdier `ApplyAsync` rent faktisk kan returnere (`Succeeded`, `TaskNotFound`, `OwnTask`, `TaskNotOpen`, `AlreadyApplied`) — 5 af de 10 reelle værdier hører til Withdraw/Accept/Reject i senere User Stories. |
| `ApplicationStatus` | «Enumeration» | En Applications livscyklus-status (alle 4 værdier vist, ligesom `TaskStatus` — det er feltets fulde værdidomæne, ikke en filtreret liste af returnerbare udfald). |

### Nye/udvidede metoder og attributter på eksisterende klasser

- **`ITaskService`** (eksisterende «Interface»): ny metode
  `GetOpenAsync(callerId: Guid, ct): Task<List<TaskDto>>` (6. af de 10
  metoder i den fulde grænseflade er nu i brug i kæden). Genbruger den
  samme `Rows`/`ToDtosAsync`-pipeline som `GetMineAsync` allerede gjorde —
  ingen ny afhængighed af `PeerTask`/`TaskApplication`/`Contribution` ud
  over det, der allerede var der.
- **`TaskService`**: samme nye metode `GetOpenAsync(...)`.
- **`TasksDbContext`** (eksisterende «UnitOfWork»): to nye DbSets —
  `+TaskApplications: DbSet<TaskApplication>` (var udeladt siden US4a, da
  intet dengang skrev til den) og `+Contributions: DbSet<Contribution>`
  (udeladt siden US4a af samme grund — nu nødvendig for `GetMineAsync`s
  join).

### Nye relationer

- `GetOpenTasksEndpoint` **bruger** `GetOpenTasks.Handler`
- `GetMyApplicationsEndpoint` **bruger** `GetMyApplications.Handler`
- `ApplyToTaskEndpoint` **bruger** `ApplyToTask.Handler`
- `ApplyToTaskEndpoint` **bruger** `ApplicationOutcomeResults`
- `GetOpenTasks.Handler` **-tasks** → `ITaskService`
- `GetMyApplications.Handler` **-applications** → `ITaskApplicationService`
- `ApplyToTask.Handler` **-service** → `ITaskApplicationService`
- `ApplyToTask.Handler` **bruger** `ApplyToTask.Command`
- `TaskApplicationService` **implementerer** `ITaskApplicationService`
- `TaskApplicationService` **-db** → `TasksDbContext`
- `TaskApplicationService` **bruger** `Contribution` (left-join i `GetMineAsync`)
- `TasksDbContext` **+TaskApplications** → `TaskApplication`
- `TasksDbContext` **+Contributions** → `Contribution`
- `ApplicationOutcomeResults` **bruger** `ApplicationOutcome`
- `TaskApplication` **+Status** → `ApplicationStatus`

### Mermaid

```mermaid
classDiagram
class GetOpenTasksEndpoint {
  <<Boundary>>
  +Map(tasks : IEndpointRouteBuilder) void [static]
  -HandleRequestAsync(user : ClaimsPrincipal, handler : Handler, ct) Task~IResult~ [static]
}
class GetMyApplicationsEndpoint {
  <<Boundary>>
  +Map(applications : IEndpointRouteBuilder) void [static]
  -HandleRequestAsync(user : ClaimsPrincipal, handler : Handler, ct) Task~IResult~ [static]
}
class ApplyToTaskEndpoint {
  <<Boundary>>
  +Map(applications : IEndpointRouteBuilder) void [static]
  -HandleRequestAsync(taskId : Guid, request, user : ClaimsPrincipal, handler : Handler, ct) Task~IResult~ [static]
}
class ApplicationOutcomeResults {
  <<Boundary>>
  +ToResult(this outcome : ApplicationOutcome) IResult [static]
}
class GetOpenTasks_Handler["GetOpenTasks.Handler"] {
  <<Controller>>
  -tasks : ITaskService
  +HandleAsync(query : Query, ct) Task~List~TaskDto~~
}
class GetMyApplications_Handler["GetMyApplications.Handler"] {
  <<Controller>>
  -applications : ITaskApplicationService
  +HandleAsync(query : Query, ct) Task~List~TaskApplicationDto~~
}
class ApplyToTask_Handler["ApplyToTask.Handler"] {
  <<Controller>>
  -service : ITaskApplicationService
  +HandleAsync(command : Command, ct) Task~ApplyResult~
}
class GetOpenTasks_Query["GetOpenTasks.Query"] {
  <<Query>>
  +CallerId : Guid
}
class GetMyApplications_Query["GetMyApplications.Query"] {
  <<Query>>
  +PeerId : Guid
}
class ApplyToTask_Command["ApplyToTask.Command"] {
  <<Command>>
  +TaskId : Guid
  +PeerId : Guid
  +PeerName : string
  +Message : string
}
class ITaskApplicationService {
  <<Interface>>
  +ApplyAsync(taskId : Guid, peerId : Guid, peerName : string, message : string, ct) Task~ApplyResult~
  +GetMineAsync(peerId : Guid, ct) Task~List~TaskApplicationDto~~
}
class TaskApplicationService {
  <<Service>>
  -db : TasksDbContext
  +ApplyAsync(taskId : Guid, peerId : Guid, peerName : string, message : string, ct) Task~ApplyResult~
  +GetMineAsync(peerId : Guid, ct) Task~List~TaskApplicationDto~~
}
class TaskApplication {
  <<Entity>>
  +Id : Guid
  +TaskId : Guid
  +PeerId : Guid
  +ApplicantName : string
  +Message : string
  +Status : ApplicationStatus
  +CreatedAt : DateTimeOffset
}
class Contribution {
  <<Entity>>
}
class ApplicationOutcome {
  <<enumeration>>
  Succeeded
  TaskNotFound
  OwnTask
  TaskNotOpen
  AlreadyApplied
}
class ApplicationStatus {
  <<enumeration>>
  PENDING
  ACCEPTED
  REJECTED
  WITHDRAWN
}
class ITaskService {
  <<Interface>>
  +GetOpenAsync(callerId : Guid, ct) Task~List~TaskDto~~
}
class TaskService {
  <<Service>>
  +GetOpenAsync(callerId : Guid, ct) Task~List~TaskDto~~
}
class TasksDbContext {
  <<UnitOfWork>>
  +TaskApplications : DbSet~TaskApplication~
  +Contributions : DbSet~Contribution~
}
GetOpenTasksEndpoint ..> GetOpenTasks_Handler : uses
GetMyApplicationsEndpoint ..> GetMyApplications_Handler : uses
ApplyToTaskEndpoint ..> ApplyToTask_Handler : uses
ApplyToTaskEndpoint ..> ApplicationOutcomeResults : uses
GetOpenTasks_Handler --> ITaskService : -tasks
GetMyApplications_Handler --> ITaskApplicationService : -applications
ApplyToTask_Handler --> ITaskApplicationService : -service
ApplyToTask_Handler ..> ApplyToTask_Command : uses
TaskApplicationService ..|> ITaskApplicationService
TaskApplicationService --> TasksDbContext : -db
TaskApplicationService ..> Contribution : uses
TasksDbContext --> TaskApplication : +TaskApplications
TasksDbContext --> Contribution : +Contributions
ApplicationOutcomeResults ..> ApplicationOutcome : uses
TaskApplication --> ApplicationStatus : +Status
```

## Frontend

### Nye klasser

| Klasse | Stereotype | Rolle |
|---|---|---|
| `FindTasksComponent` | «Controller» | Side: "Find opgaver" — henter alle OPEN Tasks + egne kategorier + egne Applications, filtrerer/sorterer dem, og åbner en Task. |
| `TaskFilterPanelComponent` | «Controller» | Filterpanel for "Find opgaver" (type, valuta, beløb, kategori, kun ledige pladser). |
| `TaskListItemComponent` | «Controller» | Alternativ visning af en Task (listerække i stedet for kort) — samme data som `TaskCardComponent`, samme forretningslogik (status, deltagelse, pladser). Facit-siden kalder den «View», men den har reel logik på linje med `TaskCardComponent`, så den klassificeres som «Controller» her, jf. projektets egen konvention (§3 i guiden). |
| `ApplicationsApiService` | «Boundary» | HTTP-klient mod Applications (kun 2 af 6 metoder US5 bruger — `getMyApplications`/`applyToTask`; `withdrawApplication` hører til US6, `getApplicationsForTask`/`acceptApplication`/`rejectApplication` til US7). |
| `TaskSearchCriteria` | «Model» | Søge-/filterkriterier: tekst, type, valuta, beløbsinterval, kategorier, kun ledige pladser. |
| `TaskSearchState` | «Model» | Samlet søgetilstand: `criteria` + sortering + visning (kort/liste). |
| `ActivatedRoute` | «Framework» | Framework (ikke egen kode) — bruges til at synkronisere søgekriterier med URL'ens query params. |

> `ParticipationStatus` og `TASK_PARTICIPATION` er bevidst *ikke* givet egne
> klasseboks, af samme grund som `TaskKind`/`TASK_STATUS` tidligere i
> kæden: rene union-type/opslag, refereret direkte som typenavne i
> signaturerne nedenfor.

### Nye/udvidede metoder og attributter på eksisterende klasser

- **`TasksApiService`** (eksisterende «Boundary»): ny metode
  `getOpenTasks(): Observable<TaskResponse[]>` (6. af de 10 metoder i den
  fulde service er nu i brug i kæden).
- **`TaskCardComponent`** (eksisterende «Controller»): to nye medlemmer,
  begge eksisterede i koden siden US4a men blev først reelt brugt nu, da
  `FindTasksComponent` er den første side, der sætter
  `[showParticipation]="true"`: `+showParticipation: InputSignal<boolean>`
  og `#participation: Signal<...>` (opslået i `TASK_PARTICIPATION`, viser
  en badge som "Ansøgt"/"Valgt" osv.).
- **`TaskDetailsComponent`** (eksisterende «Controller»): hele
  "Tilbyd hjælp"-flowet bliver relevant nu — `-applicationsApi:
  ApplicationsApiService`, `#isPeer: boolean`, `#canOfferHelp: Signal<boolean>`,
  `#showParticipation: Signal<boolean>`, `#applying: WritableSignal<boolean>`,
  `-myApplication: WritableSignal<TaskApplicationResponse>`,
  `#participation: WritableSignal<ParticipationStatus>`,
  `-loadParticipation(taskId: string): void`, `#offerHelp(): void`.
- **`Task`** (eksisterende «Model»): to nye felter —
  `participationStatus?: ParticipationStatus` og
  `pendingApplicationCount?: number` — begge var i modellen siden US4a, men
  bliver først genuint udfyldt nu (`toTask(response, toParticipationStatus(...))`
  i `FindTasksComponent`).

### Nye relationer

- `FindTasksComponent` **-tasksApi** → `TasksApiService`
- `FindTasksComponent` **-categoriesApi** → `TaskCategoriesApiService`
- `FindTasksComponent` **-applicationsApi** → `ApplicationsApiService`
- `FindTasksComponent` **-route** → `ActivatedRoute`
- `FindTasksComponent` **-router** → `Router`
- `FindTasksComponent` **bruger** `TaskFilterPanelComponent`
- `FindTasksComponent` **bruger** `TaskCardComponent`
- `FindTasksComponent` **bruger** `TaskListItemComponent`
- `TaskFilterPanelComponent` **-criteria** → `TaskSearchCriteria`
- `TaskSearchState` **+criteria** → `TaskSearchCriteria`
- `TaskListItemComponent` **-task** → `Task`
- `TaskDetailsComponent` **-applicationsApi** → `ApplicationsApiService`

### Mermaid

```mermaid
classDiagram
class FindTasksComponent {
  <<Controller>>
  -tasksApi : TasksApiService
  -categoriesApi : TaskCategoriesApiService
  -applicationsApi : ApplicationsApiService
  -route : ActivatedRoute
  -router : Router
  -allTasks : WritableSignal~Task[]~
  -categories : WritableSignal~TaskCategoryResponse[]~
  -loading : WritableSignal~boolean~
  #state : Signal~TaskSearchState~
  #tasks : Signal~Task[]~
  +constructor()
  #setCriteria(criteria : TaskSearchCriteria) void
  #openTask(id : string) void
}
class TaskFilterPanelComponent {
  <<Controller>>
  +criteria : InputSignal~TaskSearchCriteria~
  +categories : InputSignal~TaskCategoryResponse[]~
  +view : InputSignal~TaskView~
  +criteriaChange : OutputEmitterRef~TaskSearchCriteria~
  +viewChange : OutputEmitterRef~TaskView~
  #reset() void
}
class TaskListItemComponent {
  <<Controller>>
  +task : InputSignal~Task~
  +opened : OutputEmitterRef~string~
  +showParticipation : InputSignal~boolean~
  #participation : Signal~StatusBadge~
  #isOrganization : Signal~boolean~
  #spotsLabel : Signal~string~
}
class ApplicationsApiService {
  <<Boundary>>
  +getMyApplications() Observable~TaskApplicationResponse[]~
  +applyToTask(taskId : string, request) Observable~void~
}
class TaskSearchCriteria {
  <<Model>>
  +query : string
  +type : TaskTypeFilter
  +currency : CurrencyFilter
  +min : number
  +max : number
  +categoryIds : string[]
  +onlyFreeSpots : boolean
}
class TaskSearchState {
  <<Model>>
  +criteria : TaskSearchCriteria
  +sort : TaskSort
  +view : TaskView
}
class ActivatedRoute {
  <<Framework>>
}
class TasksApiService {
  <<Boundary>>
  +getOpenTasks() Observable~TaskResponse[]~
}
class TaskCardComponent {
  <<Controller>>
  +showParticipation : InputSignal~boolean~
  #participation : Signal~StatusBadge~
}
class TaskDetailsComponent {
  <<Controller>>
  -applicationsApi : ApplicationsApiService
  #isPeer : boolean
  #canOfferHelp : Signal~boolean~
  #showParticipation : Signal~boolean~
  #applying : WritableSignal~boolean~
  -myApplication : WritableSignal~TaskApplicationResponse~
  #participation : WritableSignal~ParticipationStatus~
  -loadParticipation(taskId : string) void
  #offerHelp() void
}
class Task {
  <<Model>>
  +participationStatus : ParticipationStatus
  +pendingApplicationCount : number
}
FindTasksComponent --> TasksApiService : -tasksApi
FindTasksComponent --> TaskCategoriesApiService : -categoriesApi
FindTasksComponent --> ApplicationsApiService : -applicationsApi
FindTasksComponent --> ActivatedRoute : -route
FindTasksComponent --> Router : -router
FindTasksComponent ..> TaskFilterPanelComponent : uses
FindTasksComponent ..> TaskCardComponent : uses
FindTasksComponent ..> TaskListItemComponent : uses
TaskFilterPanelComponent --> TaskSearchCriteria : -criteria
TaskSearchState --> TaskSearchCriteria : +criteria
TaskListItemComponent --> Task : -task
TaskDetailsComponent --> ApplicationsApiService : -applicationsApi
```
