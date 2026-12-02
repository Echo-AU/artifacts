# US7: Poster accepterer/afviser en Task Application — Klassediagram (delta)

Dette dokument bygger ovenpå [`US6_Klassediagram.md`](../US6/US6_Klassediagram.md)
(der bygger på US5, US4b og US4a) og gentegner ikke deres klasser — se dem
for alt, der ikke nævnes her. Samme delta-princip som før.

Klasserne er identificeret ud fra denne User Storys egen "2 - klasser"-side
(`US7/BE/US7_AcceptApplicant.drawio` og `US7/FE/US7_AcceptApplicant.drawio`).

**Denne User Story lukker `ApplicationOutcome`-kæden**: alle 10 reelle
værdier er nu i brug et sted i kæden (de sidste to, `TaskFull` og
`ConcurrentChange`, hører til selve accept-handlingen). Den introducerer
også `IContributionService`/`ContributionService` — en ren
læse-side-service; selve oprettelsen af en `Contribution` sker stadig i
`TaskApplicationService.AcceptAsync` (bekræftet i `ContributionService`s
egen doc-kommentar: "A Contribution is created by accepting an
Application... This service only reads them."). At acceptere/afvise er
**Task-type-agnostisk** — ingen kode her kigger på, om Tasken er en
Organization- eller PeerTask (det gjorde kun escrow-holdet i US4b, og det
gør kun belønningsudbetalingen i US8).

## Backend

### Nye klasser

| Klasse | Stereotype | Rolle |
|---|---|---|
| `GetTaskApplicationsEndpoint` | «Boundary» | HTTP GET — Posterens Applications til en Task, med valgfrit status-filter. 404 hvis Tasken ikke findes, eller den kaldende ikke er Posteren. |
| `GetTaskContributionsEndpoint` | «Boundary» | HTTP GET — Posterens Contributions til en Task, med valgfrit status-filter. Samme 404-mønster. |
| `AcceptTaskApplicationEndpoint` | «Boundary» | HTTP POST /{id}/accept. |
| `RejectTaskApplicationEndpoint` | «Boundary» | HTTP POST /{id}/reject. |
| `GetTaskApplications.Handler` | «Controller» | Ren gennemstilling til `ITaskApplicationService.GetForTaskAsync`. |
| `GetTaskContributions.Handler` | «Controller» | Ren gennemstilling til `IContributionService.GetForTaskAsync`. |
| `AcceptTaskApplication.Handler` | «Controller» | Ren gennemstilling til `ITaskApplicationService.AcceptAsync`. |
| `RejectTaskApplication.Handler` | «Controller» | Ren gennemstilling til `ITaskApplicationService.RejectAsync`. |
| `GetTaskApplications.Query` | «Query» | Input til `GetTaskApplications.Handler`. |
| `GetTaskContributions.Query` | «Query» | Input til `GetTaskContributions.Handler`. |
| `AcceptTaskApplication.Command` | «Command» | Input til `AcceptTaskApplication.Handler`. |
| `RejectTaskApplication.Command` | «Command» | Input til `RejectTaskApplication.Handler`. |
| `IContributionService` | «Interface» | Kontrakt for `ContributionService` (kun `GetForTaskAsync` er relevant her — `GetAsync` er, ligesom `ITaskApplicationService.GetAsync`, ikke krævet af nogen User Story endnu). |
| `ContributionService` | «Service» | Ren læse-side for Contributions. Samme `TasksDbContext` — ingen ny DbContext. |

### Nye/udvidede metoder og attributter på eksisterende klasser

- **`ITaskApplicationService`** (eksisterende «Interface»): tre nye metoder
  — `AcceptAsync(id, taskId, posterId, ct)`, `RejectAsync(id, taskId,
  posterId, ct)`, `GetForTaskAsync(taskId, posterId, status, ct)` — alle
  `Task<ApplicationOutcome>` undtagen `GetForTaskAsync`, som returnerer
  `Task<List<TaskApplicationDto>?>`. 6 af de 7 metoder er nu i brug i
  kæden — kun `GetAsync` mangler stadig.
- **`TaskApplicationService`**: samme tre nye metoder. `AcceptAsync` er
  pakket i en `Serializable`-transaktion og tæller
  "aktive" Contributions (`Status != CANCELLED`) op mod `Task.MaxParticipants`,
  for at gøre kapacitets-tjekket atomisk mod to samtidige accepter af samme
  sidste plads (deraf `ConcurrentChange`). Ved succes: kalder
  `application.Accept()` og opretter en ny `Contribution`-række
  (`ApplicationId` sat, resten defaults). `RejectAsync` har ingen
  transaktion og rører aldrig `Contribution` (en stadig-PENDING ansøgning
  havde aldrig en).
- **`TaskApplication`** (eksisterende «Entity»): to nye metoder —
  `+Accept(): bool`, `+Reject(): bool` (begge kun fra PENDING).
- **`ApplicationOutcome`** (eksisterende «Enumeration»): de sidste to
  værdier — `TaskFull` ("Tasken har allerede `MaxParticipants`
  Contributors") og `ConcurrentChange` ("en anden request ændrede Tasken i
  samme øjeblik; prøv igen"). Alle 10 reelle værdier er nu vist i kæden.

### Nye relationer

- `GetTaskApplicationsEndpoint` **bruger** `GetTaskApplications.Handler`
- `GetTaskContributionsEndpoint` **bruger** `GetTaskContributions.Handler`
- `AcceptTaskApplicationEndpoint` **bruger** `AcceptTaskApplication.Handler`
- `AcceptTaskApplicationEndpoint` **bruger** `ApplicationOutcomeResults`
- `RejectTaskApplicationEndpoint` **bruger** `RejectTaskApplication.Handler`
- `RejectTaskApplicationEndpoint` **bruger** `ApplicationOutcomeResults`
- `GetTaskApplications.Handler` **-applications** → `ITaskApplicationService`
- `GetTaskContributions.Handler` **-contributions** → `IContributionService`
- `AcceptTaskApplication.Handler` **-applications** → `ITaskApplicationService`
- `AcceptTaskApplication.Handler` **bruger** `AcceptTaskApplication.Command`
- `RejectTaskApplication.Handler` **-applications** → `ITaskApplicationService`
- `RejectTaskApplication.Handler` **bruger** `RejectTaskApplication.Command`
- `ContributionService` **implementerer** `IContributionService`
- `ContributionService` **-db** → `TasksDbContext`

### Mermaid

```mermaid
classDiagram
class GetTaskApplicationsEndpoint {
  <<Boundary>>
  +Map(applications : IEndpointRouteBuilder) void [static]
  -HandleRequestAsync(taskId : Guid, status : ApplicationStatus, user : ClaimsPrincipal, handler : Handler, ct) Task~IResult~ [static]
}
class GetTaskContributionsEndpoint {
  <<Boundary>>
  +Map(applications : IEndpointRouteBuilder) void [static]
  -HandleRequestAsync(taskId : Guid, status : ContributionStatus, user : ClaimsPrincipal, handler : Handler, ct) Task~IResult~ [static]
}
class AcceptTaskApplicationEndpoint {
  <<Boundary>>
  +Map(applications : IEndpointRouteBuilder) void [static]
  -HandleRequestAsync(taskId : Guid, id : Guid, user : ClaimsPrincipal, handler : Handler, ct) Task~IResult~ [static]
}
class RejectTaskApplicationEndpoint {
  <<Boundary>>
  +Map(applications : IEndpointRouteBuilder) void [static]
  -HandleRequestAsync(taskId : Guid, id : Guid, user : ClaimsPrincipal, handler : Handler, ct) Task~IResult~ [static]
}
class GetTaskApplications_Handler["GetTaskApplications.Handler"] {
  <<Controller>>
  -applications : ITaskApplicationService
  +HandleAsync(query : Query, ct) Task~List~TaskApplicationDto~~
}
class GetTaskContributions_Handler["GetTaskContributions.Handler"] {
  <<Controller>>
  -contributions : IContributionService
  +HandleAsync(query : Query, ct) Task~List~ContributionDto~~
}
class AcceptTaskApplication_Handler["AcceptTaskApplication.Handler"] {
  <<Controller>>
  -applications : ITaskApplicationService
  +HandleAsync(command : Command, ct) Task~ApplicationOutcome~
}
class RejectTaskApplication_Handler["RejectTaskApplication.Handler"] {
  <<Controller>>
  -applications : ITaskApplicationService
  +HandleAsync(command : Command, ct) Task~ApplicationOutcome~
}
class GetTaskApplications_Query["GetTaskApplications.Query"] {
  <<Query>>
  +TaskId : Guid
  +PosterId : Guid
  +Status : ApplicationStatus
}
class GetTaskContributions_Query["GetTaskContributions.Query"] {
  <<Query>>
  +TaskId : Guid
  +PosterId : Guid
  +Status : ContributionStatus
}
class AcceptTaskApplication_Command["AcceptTaskApplication.Command"] {
  <<Command>>
  +Id : Guid
  +TaskId : Guid
  +PosterId : Guid
}
class RejectTaskApplication_Command["RejectTaskApplication.Command"] {
  <<Command>>
  +Id : Guid
  +TaskId : Guid
  +PosterId : Guid
}
class IContributionService {
  <<Interface>>
  +GetForTaskAsync(taskId : Guid, posterId : Guid, status : ContributionStatus, ct) Task~List~ContributionDto~~
}
class ContributionService {
  <<Service>>
  -db : TasksDbContext
  +GetForTaskAsync(taskId : Guid, posterId : Guid, status : ContributionStatus, ct) Task~List~ContributionDto~~
}
class ITaskApplicationService {
  <<Interface>>
  +AcceptAsync(id : Guid, taskId : Guid, posterId : Guid, ct) Task~ApplicationOutcome~
  +RejectAsync(id : Guid, taskId : Guid, posterId : Guid, ct) Task~ApplicationOutcome~
  +GetForTaskAsync(taskId : Guid, posterId : Guid, status : ApplicationStatus, ct) Task~List~TaskApplicationDto~~
}
class TaskApplicationService {
  <<Service>>
  +AcceptAsync(id : Guid, taskId : Guid, posterId : Guid, ct) Task~ApplicationOutcome~
  +RejectAsync(id : Guid, taskId : Guid, posterId : Guid, ct) Task~ApplicationOutcome~
  +GetForTaskAsync(taskId : Guid, posterId : Guid, status : ApplicationStatus, ct) Task~List~TaskApplicationDto~~
}
class TaskApplication {
  <<Entity>>
  +Accept() bool
  +Reject() bool
}
class ApplicationOutcome {
  <<enumeration>>
  TaskFull
  ConcurrentChange
}
GetTaskApplicationsEndpoint ..> GetTaskApplications_Handler : uses
GetTaskContributionsEndpoint ..> GetTaskContributions_Handler : uses
AcceptTaskApplicationEndpoint ..> AcceptTaskApplication_Handler : uses
AcceptTaskApplicationEndpoint ..> ApplicationOutcomeResults : uses
RejectTaskApplicationEndpoint ..> RejectTaskApplication_Handler : uses
RejectTaskApplicationEndpoint ..> ApplicationOutcomeResults : uses
GetTaskApplications_Handler --> ITaskApplicationService : -applications
GetTaskContributions_Handler --> IContributionService : -contributions
AcceptTaskApplication_Handler --> ITaskApplicationService : -applications
AcceptTaskApplication_Handler ..> AcceptTaskApplication_Command : uses
RejectTaskApplication_Handler --> ITaskApplicationService : -applications
RejectTaskApplication_Handler ..> RejectTaskApplication_Command : uses
ContributionService ..|> IContributionService
ContributionService --> TasksDbContext : -db
```

## Frontend

### Nye klasser

| Klasse | Stereotype | Rolle |
|---|---|---|
| `ContributionsApiService` | «Boundary» | HTTP-klient mod Contributions — kun én metode i hele servicen: `getContributionsForTask`. |

### Nye/udvidede metoder og attributter på eksisterende klasser

- **`ApplicationsApiService`** (eksisterende «Boundary»): tre nye metoder —
  `getApplicationsForTask(taskId, status?)`, `acceptApplication(taskId,
  applicationId)`, `rejectApplication(taskId, applicationId)`. Alle 6 af
  de 6 metoder er nu i brug i kæden.
- **`TaskDetailsComponent`** (eksisterende «Controller»): hele
  Poster-siden af deltager-styringen —
  `-contributionsApi: ContributionsApiService`,
  `-pendingApplications: WritableSignal<TaskApplicationResponse[]>`,
  `-contributions: WritableSignal<ContributionResponse[]>`,
  `-activeTab: WritableSignal<'about'|'participants'>`,
  `#tabOptions: Signal<...>`, `#assignedSpots: Signal<number>`,
  `#isTaskFull: Signal<boolean>`, `#showApplicants: Signal<boolean>`,
  `#showContributors: Signal<boolean>`, `#acceptApplication(applicationId): void`,
  `#rejectApplication(applicationId): void`, `-loadApplicants(): void`,
  `-loadContributions(onSuccess?): void`.
- **`PostedTasksComponent`** (eksisterende «Controller»): badgen for
  ventende ansøgninger på "Mine opgaver" bliver relevant nu —
  `-applicationsApi: ApplicationsApiService`,
  `-loadPendingApplicationCounts(tasks): void`.
- **`TaskCardComponent`** (eksisterende «Controller»): tre nye beregnede
  egenskaber, alle drevet af `Task.pendingApplicationCount` —
  `#pendingApplicationsCount: Signal<number>`,
  `#pendingApplicationsDisplay: Signal<string>`,
  `#pendingApplicationsLabel: Signal<string>`.

> `ApplicationStatus`/`ContributionStatus` (frontend) er fortsat rene
> union-typer og får ikke egne klasseboks, samme princip som
> `ParticipationStatus`/`WithdrawableParticipation` tidligere i kæden.

### Nye relationer

- `TaskDetailsComponent` **-contributionsApi** → `ContributionsApiService`
- `PostedTasksComponent` **-applicationsApi** → `ApplicationsApiService`

### Mermaid

```mermaid
classDiagram
class ContributionsApiService {
  <<Boundary>>
  +getContributionsForTask(taskId, status) Observable~ContributionResponse[]~
}
class ApplicationsApiService {
  <<Boundary>>
  +getApplicationsForTask(taskId, status) Observable~TaskApplicationResponse[]~
  +acceptApplication(taskId, applicationId) Observable~void~
  +rejectApplication(taskId, applicationId) Observable~void~
}
class TaskDetailsComponent {
  <<Controller>>
  -contributionsApi : ContributionsApiService
  -pendingApplications : WritableSignal~TaskApplicationResponse[]~
  -contributions : WritableSignal~ContributionResponse[]~
  -activeTab : WritableSignal~string~
  #tabOptions : Signal~LabelValue[]~
  #assignedSpots : Signal~number~
  #isTaskFull : Signal~boolean~
  #showApplicants : Signal~boolean~
  #showContributors : Signal~boolean~
  #acceptApplication(applicationId : string) void
  #rejectApplication(applicationId : string) void
  -loadApplicants() void
  -loadContributions(onSuccess) void
}
class PostedTasksComponent {
  <<Controller>>
  -applicationsApi : ApplicationsApiService
  -loadPendingApplicationCounts(tasks) void
}
class TaskCardComponent {
  <<Controller>>
  #pendingApplicationsCount : Signal~number~
  #pendingApplicationsDisplay : Signal~string~
  #pendingApplicationsLabel : Signal~string~
}
TaskDetailsComponent --> ContributionsApiService : -contributionsApi
PostedTasksComponent --> ApplicationsApiService : -applicationsApi
```
