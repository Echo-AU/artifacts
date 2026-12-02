# US4a: Organisation opretter og offentliggør en opgave — Klassediagram

Dette dokument er det første i en kæde af klassediagram-dokumenter (ét pr.
User Story i `Applikationsmodeller/`), hvor hvert nyt dokument bygger videre
på det forrige. Klasserne er dem, der allerede er identificeret i denne User
Storys egne "2 - klasser"-sider (`US4a/BE/US4a_{1,2}_*.drawio` og
`US4a/FE/US4a_{1,2}_*.drawio`), kombineret fra Create- og Publish-flowet.

Da dette er den første User Story i kæden, er der ikke noget "forrige"
diagram at sammenligne med — alt herunder er baseline. Fra og med US4b er
hvert nyt dokument et **delta**: det gentegner ikke dette dokuments klasser,
men viser kun (a) helt nye klasser i fuld detalje, og (b) nye
metoder/attributter/relationer på klasser, der allerede findes her — se det
forrige dokument i kæden for alt andet. En klasse, der kun nævnes i en ny
relation uden selv at få sin egen `class`-blok i det nye dokument, er
uændret og allerede fuldt beskrevet i et tidligere dokument.

Generiske, genbrugelige UI-komponenter (knapper, dialoger, inputs mv.) er
bevidst udeladt her — de opsummeres i stedet i en separat komponent-tabel
(kommer senere), så dette dokument holder fokus på klasser med reel
forretningslogik og relationer.

## Backend

### Klasser

| Klasse | Stereotype | Rolle |
|---|---|---|
| `GetTaskCategoriesEndpoint` | «Boundary» | HTTP GET /task-categories. |
| `CreateOrganizationTaskEndpoint` | «Boundary» | HTTP POST /tasks/organization — opretter en Task som DRAFT. |
| `GetMyTasksEndpoint` | «Boundary» | HTTP GET /tasks/mine — alle egne Tasks, uanset status. |
| `GetTaskEndpoint` | «Boundary» | HTTP GET /tasks/{id} — én Task. |
| `UpdateTaskStatusEndpoint` | «Boundary» | HTTP PUT /tasks/{id}/status — flytter Task til OPEN (publicér) eller CANCELLED. |
| `TaskOutcomeResults` | «Boundary» | Oversætter et TaskOutcome til det rigtige HTTP-svar (404/409/402/…). |
| `GetTaskCategories.Handler` | «Controller» | Orkestrerer GET /task-categories. |
| `CreateOrganizationTask.Handler` | «Controller» | Orkestrerer oprettelse af en Organization Task. |
| `GetMyTasks.Handler` | «Controller» | Orkestrerer GET /tasks/mine. |
| `GetTask.Handler` | «Controller» | Orkestrerer GET /tasks/{id}. |
| `UpdateTaskStatus.Handler` | «Controller» | Orkestrerer status-skiftet (kun OPEN/CANCELLED er gyldige targets). |
| `CreateOrganizationTask.Command` | «Command» | Input til CreateOrganizationTask.Handler. |
| `UpdateTaskStatus.Command` | «Command» | Input til UpdateTaskStatus.Handler. |
| `GetMyTasks.Query` | «Query» | Input til GetMyTasks.Handler. |
| `GetTask.Query` | «Query» | Input til GetTask.Handler. |
| `ITaskCategoryService` | «Interface» | Kontrakt for TaskCategoryService. |
| `ITaskService` | «Interface» | Kontrakt for TaskService (kun de 4 metoder US4a bruger — den fulde grænseflade har 10). |
| `TaskCategoryService` | «Service» | Læser Task-kategorier fra databasen. |
| `TaskService` | «Service» | Al forretningslogik for Tasks (oprettelse, statusskift, læsning). IPayments/escrow indgår ikke her — det rammes først af Peer Tasks i US4b. |
| `TasksDbContext` | «UnitOfWork» | EF Core DbContext for Tasks-modulet. |
| `Task` | «Entity» | Domænemodellen for en opgave; fælles for Organization- og Peer Tasks. |
| `OrganizationTask` | «Entity» | Organization-specifik tillægsrække (1:1 med Task via TaskId). |
| `TaskCategory` | «Entity» | Kategori en Task hører under. |
| `TaskStatus` | «Enumeration» | Task's livscyklus-status. |
| `TaskOutcome` | «Enumeration» | Kun de værdier `CreateOrganizationTaskAsync`/`UpdateStatusAsync`/`GetAsync`/`GetMineAsync` rent faktisk kan returnere (4 af de 9 reelle værdier hører til Start/Complete/CreatePeerTask og Peer Task-specifik annullering med escrow — `NoContributors`, `ContributionsInProgress`, `ContributionsNotRated`, `PaymentDeclined` — som ikke er en del af denne kæde endnu). |

> `PeerTask`, `TaskApplication` og `Contribution` er bevidst udeladt: `UpdateStatusAsync`s
> OPEN-gren (selve "Publicér") rører dem slet ikke — kun CANCELLED-grenen (afviser åbne
> ansøgninger/bidrag, tjekker om en Peer Task er i gang) og GetTask/GetMyTasks' tælling af
> deltagere gør, og det er ikke en del af "opretter og offentliggør". De hører til US4b
> (Peer Tasks) og senere User Stories (ansøgninger/bidrag).

### Relationer

- `GetTaskCategoriesEndpoint` **bruger** `GetTaskCategories.Handler`
- `CreateOrganizationTaskEndpoint` **bruger** `CreateOrganizationTask.Handler`
- `CreateOrganizationTaskEndpoint` **bruger** `TaskOutcomeResults` (fejl-grenen: `result.Outcome.ToResult()`)
- `GetMyTasksEndpoint` **bruger** `GetMyTasks.Handler`
- `GetTaskEndpoint` **bruger** `GetTask.Handler`
- `UpdateTaskStatusEndpoint` **bruger** `UpdateTaskStatus.Handler`
- `UpdateTaskStatusEndpoint` **bruger** `TaskOutcomeResults`
- `GetTaskCategories.Handler` **-categories** → `ITaskCategoryService`
- `CreateOrganizationTask.Handler` **-tasks** → `ITaskService`
- `CreateOrganizationTask.Handler` **bruger** `CreateOrganizationTask.Command`
- `GetMyTasks.Handler` **-tasks** → `ITaskService`
- `GetMyTasks.Handler` **bruger** `GetMyTasks.Query`
- `GetTask.Handler` **-tasks** → `ITaskService`
- `GetTask.Handler` **bruger** `GetTask.Query`
- `UpdateTaskStatus.Handler` **-tasks** → `ITaskService`
- `UpdateTaskStatus.Handler` **bruger** `UpdateTaskStatus.Command`
- `TaskCategoryService` **implementerer** `ITaskCategoryService`
- `TaskService` **implementerer** `ITaskService`
- `TaskCategoryService` **-db** → `TasksDbContext`
- `TaskService` **-db** → `TasksDbContext`
- `TaskOutcomeResults` **bruger** `TaskOutcome`
- `TasksDbContext` **+Tasks** → `Task`
- `TasksDbContext` **+OrganizationTasks** → `OrganizationTask`
- `TasksDbContext` **+TaskCategories** → `TaskCategory`
- `OrganizationTask` **+TaskId** → `Task` (1:1, delt primærnøgle — ingen navigation property)
- `Task` **+Status** → `TaskStatus`
- `UpdateTaskStatus.Command` **+Target** → `TaskStatus`

### Mermaid

```mermaid
classDiagram
class GetTaskCategoriesEndpoint {
  <<Boundary>>
  +Map(categories : IEndpointRouteBuilder) void [static]
  -HandleRequestAsync(handler : Handler, ct) Task~IResult~ [static]
}
class CreateOrganizationTaskEndpoint {
  <<Boundary>>
  +Map(organization : IEndpointRouteBuilder) void [static]
  -HandleRequestAsync(request, user : ClaimsPrincipal, handler : Handler, ct) Task~IResult~ [static]
}
class GetMyTasksEndpoint {
  <<Boundary>>
  +Map(tasks : IEndpointRouteBuilder) void [static]
  -HandleRequestAsync(user : ClaimsPrincipal, handler : Handler, ct) Task~IResult~ [static]
}
class GetTaskEndpoint {
  <<Boundary>>
  +Map(tasks : IEndpointRouteBuilder) void [static]
  -HandleRequestAsync(id : Guid, user : ClaimsPrincipal, handler : Handler, ct) Task~IResult~ [static]
}
class UpdateTaskStatusEndpoint {
  <<Boundary>>
  +Map(tasks : IEndpointRouteBuilder) void [static]
  -HandleRequestAsync(id : Guid, request, user : ClaimsPrincipal, handler : Handler, ct) Task~IResult~ [static]
}
class TaskOutcomeResults {
  <<Boundary>>
  +ToResult(this outcome : TaskOutcome) IResult [static]
}
class GetTaskCategories_Handler["GetTaskCategories.Handler"] {
  <<Controller>>
  -categories : ITaskCategoryService
  +HandleAsync(ct) Task~List~TaskCategoryDto~~
}
class CreateOrganizationTask_Handler["CreateOrganizationTask.Handler"] {
  <<Controller>>
  -tasks : ITaskService
  +HandleAsync(command : Command, ct) Task~CreateTaskResult~
}
class GetMyTasks_Handler["GetMyTasks.Handler"] {
  <<Controller>>
  -tasks : ITaskService
  +HandleAsync(query : Query, ct) Task~List~TaskDto~~
}
class GetTask_Handler["GetTask.Handler"] {
  <<Controller>>
  -tasks : ITaskService
  +HandleAsync(query : Query, ct) Task~TaskDto?~
}
class UpdateTaskStatus_Handler["UpdateTaskStatus.Handler"] {
  <<Controller>>
  -tasks : ITaskService
  +HandleAsync(command : Command, ct) Task~TaskOutcome~
}
class CreateOrganizationTask_Command["CreateOrganizationTask.Command"] {
  <<Command>>
  +PostedBy : Guid
  +PostedByName : string
  +Title : string
  +Description : string
  +CategoryId : Guid
  +MaxParticipants : int
  +Location : string
  +TimeSlot : string
  +RewardPointsPerContributor : int
}
class UpdateTaskStatus_Command["UpdateTaskStatus.Command"] {
  <<Command>>
  +Id : Guid
  +PostedBy : Guid
  +Target : TaskStatus
}
class GetMyTasks_Query["GetMyTasks.Query"] {
  <<Query>>
  +UserId : Guid
}
class GetTask_Query["GetTask.Query"] {
  <<Query>>
  +Id : Guid
  +UserId : Guid
}
class ITaskCategoryService {
  <<Interface>>
  +GetAllAsync(ct) Task~List~TaskCategoryDto~~
}
class ITaskService {
  <<Interface>>
  +CreateOrganizationTaskAsync(postedBy, postedByName, content : TaskContent, rewardPointsPerContributor, ct) Task~CreateTaskResult~
  +UpdateStatusAsync(id, postedBy, target : TaskStatus, ct) Task~TaskOutcome~
  +GetAsync(id, userId, ct) Task~TaskDto?~
  +GetMineAsync(userId, ct) Task~List~TaskDto~~
}
class TaskCategoryService {
  <<Service>>
  -db : TasksDbContext
  +GetAllAsync(ct) Task~List~TaskCategoryDto~~
}
class TaskService {
  <<Service>>
  -db : TasksDbContext
  +CreateOrganizationTaskAsync(postedBy, postedByName, content : TaskContent, rewardPointsPerContributor, ct) Task~CreateTaskResult~
  +UpdateStatusAsync(id, postedBy, target : TaskStatus, ct) Task~TaskOutcome~
  +GetAsync(id, userId, ct) Task~TaskDto?~
  +GetMineAsync(userId, ct) Task~List~TaskDto~~
}
class TasksDbContext {
  <<UnitOfWork>>
  +Tasks : DbSet~Task~
  +OrganizationTasks : DbSet~OrganizationTask~
  +TaskCategories : DbSet~TaskCategory~
}
class Task {
  <<Entity>>
  +Id : Guid
  +CreatedByUserId : Guid
  +Title : string
  +Status : TaskStatus
  +CategoryId : Guid
  +MaxParticipants : int
  +Open() bool
}
class OrganizationTask {
  <<Entity>>
  +TaskId : Guid
  +RewardPointsPerContributor : int
}
class TaskCategory {
  <<Entity>>
  +Id : Guid
  +Name : string
}
class TaskStatus {
  <<enumeration>>
  DRAFT
  OPEN
  IN_PROGRESS
  COMPLETED
  CANCELLED
}
class TaskOutcome {
  <<enumeration>>
  Succeeded
  NotFound
  Conflict
  InvalidCategory
  InvalidTarget
}
GetTaskCategoriesEndpoint ..> GetTaskCategories_Handler : uses
CreateOrganizationTaskEndpoint ..> CreateOrganizationTask_Handler : uses
CreateOrganizationTaskEndpoint ..> TaskOutcomeResults : uses
GetMyTasksEndpoint ..> GetMyTasks_Handler : uses
GetTaskEndpoint ..> GetTask_Handler : uses
UpdateTaskStatusEndpoint ..> UpdateTaskStatus_Handler : uses
UpdateTaskStatusEndpoint ..> TaskOutcomeResults : uses
GetTaskCategories_Handler --> ITaskCategoryService : -categories
CreateOrganizationTask_Handler --> ITaskService : -tasks
CreateOrganizationTask_Handler ..> CreateOrganizationTask_Command : uses
GetMyTasks_Handler --> ITaskService : -tasks
GetMyTasks_Handler ..> GetMyTasks_Query : uses
GetTask_Handler --> ITaskService : -tasks
GetTask_Handler ..> GetTask_Query : uses
UpdateTaskStatus_Handler --> ITaskService : -tasks
UpdateTaskStatus_Handler ..> UpdateTaskStatus_Command : uses
TaskCategoryService ..|> ITaskCategoryService
TaskService ..|> ITaskService
TaskCategoryService --> TasksDbContext : -db
TaskService --> TasksDbContext : -db
TaskOutcomeResults ..> TaskOutcome : uses
TasksDbContext --> Task : +Tasks
TasksDbContext --> OrganizationTask : +OrganizationTasks
TasksDbContext --> TaskCategory : +TaskCategories
OrganizationTask --> Task : +TaskId
Task --> TaskStatus : +Status
UpdateTaskStatus_Command --> TaskStatus : +Target
```

## Frontend

### Klasser

| Klasse | Stereotype | Rolle |
|---|---|---|
| `PostedTasksComponent` | «Controller» | Side: "Mine opgaver" — viser egne Tasks og åbner opret-dialogen. Status-filter-chips og ansøgningstal (via `ApplicationsApiService`) er tilføjet af senere User Stories og er udeladt her. |
| `TaskFormDialogComponent` | «Controller» | Dialog til at oprette en opgave (her: kun Organization-grenen, styret af `kind`-input; Peer-grenen tilføjes i US4b, redigering af en eksisterende Task i en senere User Story — begge udeladt her). |
| `TaskDetailsComponent` | «Controller» | Side: detaljevisning af én Task, inkl. "Publicér"-knappen (vist kun for Posteren, mens Tasken er DRAFT). Deles med senere User Stories, som udvider den med ansøgninger, bidrag og bedømmelser (ikke vist her). |
| `TaskCardComponent` | «Controller» | Et enkelt opgave-kort i listen på "Mine opgaver". |
| `TasksApiService` | «Boundary» | HTTP-klient mod /tasks (kun de 4 metoder US4a bruger — den fulde service har 10). |
| `TaskCategoriesApiService` | «Boundary» | HTTP-klient mod /task-categories. |
| `SessionService` | «Service» | Holder den signerede brugers access token (bruges af `authInterceptor`, som sætter den på alle requests fra `TasksApiService`/`TaskCategoriesApiService` — selve interceptoren er ikke vist her). |
| `ToastService` | «Service» | Viser korte besked-notifikationer. |
| `Task` | «Model» | Frontend-formen af en Task (mappet fra `TaskResponse` via `task.mapper`) — holdt af `PostedTasksComponent.myTasks`, og hvad `TaskCardComponent`/`TaskDetailsComponent` viser. Kun de felter US4a bruger er vist; modellen har flere felter til senere User Stories. |
| `TaskStatus` | «enum» | Task's livscyklus-status (samme værdier som Backends `TaskStatus`, egen TS-deklaration) — `Task.status`, og hvad `TaskDetailsComponent.openTask()` sender som `target: TaskStatus.OPEN` ved publicering. |
| `Router` | «Framework» | Angular's egen router (ikke vores kode) — `PostedTasksComponent` navigerer med den til Task Details. |
| `HttpClient` | «Framework» | Angular's egen HTTP-klient (ikke vores kode) — det, `TasksApiService`/`TaskCategoriesApiService` reelt kalder ud med. |

> Diagrammet er afgrænset til disse 12 klasser (efter ønske) — øvrige understøttende typer
> (`NAVIGATION`, `ShellComponent`, `authInterceptor`, samt modellerne `LabelValue`,
> `FieldErrors`) optræder stadig som typenavne i signaturerne nedenfor, men har ikke deres
> egen klasseboks.

### Relationer

- `PostedTasksComponent` **-tasksApi** → `TasksApiService`
- `PostedTasksComponent` **-toast** → `ToastService`
- `PostedTasksComponent` **-myTasks** → `Task`
- `PostedTasksComponent` **-router** → `Router`
- `PostedTasksComponent` **bruger** `TaskFormDialogComponent`
- `PostedTasksComponent` **bruger** `TaskCardComponent`
- `TaskFormDialogComponent` **-tasksApi** → `TasksApiService`
- `TaskFormDialogComponent` **-categoriesApi** → `TaskCategoriesApiService`
- `TaskDetailsComponent` **-tasksApi** → `TasksApiService`
- `TaskDetailsComponent` **-toast** → `ToastService`
- `TaskDetailsComponent` **-task** → `Task`
- `TaskDetailsComponent` **bruger** `TaskStatus`
- `TaskCardComponent` **-task** → `Task`
- `Task` **-status** → `TaskStatus`
- `TasksApiService` **-http** → `HttpClient`
- `TaskCategoriesApiService` **-http** → `HttpClient`

### Mermaid

```mermaid
classDiagram
class PostedTasksComponent {
  <<Controller>>
  -tasksApi : TasksApiService
  -toast : ToastService
  -router : Router
  -rolePath : string
  #kind : string
  -myTasks : WritableSignal~Task[]~
  #createDialogOpen : WritableSignal~boolean~
  +constructor()
  #openTask(id : string) void
  #onTaskSaved() void
  -loadTasks() void
}
class TaskFormDialogComponent {
  <<Controller>>
  -tasksApi : TasksApiService
  -categoriesApi : TaskCategoriesApiService
  +open : ModelSignal~boolean~
  +kind : InputSignal~TaskKind~
  +saved : OutputEmitterRef~void~
  +constructor()
  #onCategorySelected(option : LabelValue) void
  #submit(event : Event) void
  -validate() FieldErrors
}
class TaskDetailsComponent {
  <<Controller>>
  -tasksApi : TasksApiService
  -toast : ToastService
  -id : string
  -parentPath : string
  #isPoster : boolean
  #loading : WritableSignal~boolean~
  #rawTask : WritableSignal~TaskResponse~
  #task : Signal~Task~
  -taskStatus : Signal~TaskStatus~
  #canOpen : Signal~boolean~
  #actionPending : WritableSignal~boolean~
  +constructor()
  #openTask() void
  -runAction(request : Observable~void~, onSuccess, onError, successMessage, errorOverrides) void
  -loadTask() void
}
class TaskCardComponent {
  <<Controller>>
  +task : InputSignal~Task~
  +opened : OutputEmitterRef~string~
  #status : Signal~StatusBadge~
}
class TasksApiService {
  <<Boundary>>
  -http : HttpClient
  +createOrganizationTask(request) Observable~CreateOrganizationTaskResponse~
  +updateTaskStatus(id : string, request) Observable~void~
  +getMyTasks() Observable~TaskResponse[]~
  +getTask(id : string) Observable~TaskResponse~
}
class TaskCategoriesApiService {
  <<Boundary>>
  -http : HttpClient
  +getCategories() Observable~TaskCategoryResponse[]~
}
class SessionService {
  <<Service>>
  +accessToken() string
}
class ToastService {
  <<Service>>
  +success(message : string) void
  +error(message : string) void
}
class Task {
  <<Model>>
  +id : string
  +title : string
  +status : TaskStatus
}
class TaskStatus {
  <<enum>>
  DRAFT
  OPEN
  IN_PROGRESS
  COMPLETED
  CANCELLED
}
class Router {
  <<Framework>>
}
class HttpClient {
  <<Framework>>
}
PostedTasksComponent --> TasksApiService : -tasksApi
PostedTasksComponent --> ToastService : -toast
PostedTasksComponent --> Task : -myTasks
PostedTasksComponent --> Router : -router
PostedTasksComponent ..> TaskFormDialogComponent : uses
PostedTasksComponent ..> TaskCardComponent : uses
TaskFormDialogComponent --> TasksApiService : -tasksApi
TaskFormDialogComponent --> TaskCategoriesApiService : -categoriesApi
TaskDetailsComponent --> TasksApiService : -tasksApi
TaskDetailsComponent --> ToastService : -toast
TaskDetailsComponent --> Task : -task
TaskDetailsComponent ..> TaskStatus : uses
TaskCardComponent --> Task : -task
Task --> TaskStatus : -status
TasksApiService --> HttpClient : -http
TaskCategoriesApiService --> HttpClient : -http
```
