# US8: Poster bedømmer Contributors og afslutter Task — Klassediagram (delta)

Dette dokument bygger ovenpå [`US7_Klassediagram.md`](../US7/US7_Klassediagram.md)
(der bygger på US6, US5, US4b og US4a) og gentegner ikke deres klasser — se
dem for alt, der ikke nævnes her. Samme delta-princip som før. **Dette er
den sidste User Story i kæden.**

Klasserne er identificeret ud fra denne User Storys egen "2 - klasser"-side
(`US8/BE/US8_RateContributors.drawio` og `US8/FE/US8_RateContributors.drawio`).

**Den vigtigste opdagelse i denne User Story**: betaling sker **ved hver
bedømmelse, én Contribution ad gangen** — ikke samlet, når Tasken
afsluttes. `RatingService.SubmitAsync` betaler Contributoren (KK for en
Organization Task, DKK-frigivelse fra escrow for en Peer Task) **før** den
gemmer selve bedømmelsen, netop for at en fejlet gemning kan prøves igen
uden at betale to gange. `TaskService.CompleteAsync` gør kun to ting: tjekker
at alle Contributions er bedømt, og refunderer **ubrugt** escrow (hvis en
Peer Task ikke fik fyldt alle pladser) — den rører ikke selve
udbetalingen. Dermed lukkes `IPayments`-grænsefladen helt i denne User
Story: alle 4 metoder er nu i brug i kæden.

## Backend

### Nye klasser

| Klasse | Stereotype | Rolle |
|---|---|---|
| `SubmitRatingEndpoint` | «Boundary» | HTTP POST /tasks/{taskId}/contributions/{contributionId}/rating — Posteren bedømmer én Contribution 1-5 stjerner. |
| `CompleteTaskEndpoint` | «Boundary» | HTTP POST /tasks/{id}/complete. |
| `RatingOutcomeResults` | «Boundary» | Oversætter et `RatingOutcome` til det rigtige HTTP-svar — parallel til `TaskOutcomeResults`/`ApplicationOutcomeResults`. |
| `SubmitRating.Handler` | «Controller» | Ren gennemstilling til `IRatingService.SubmitAsync`. |
| `CompleteTask.Handler` | «Controller» | Ren gennemstilling til `ITaskService.CompleteAsync`. |
| `SubmitRating.Command` | «Command» | Input til `SubmitRating.Handler`. |
| `CompleteTask.Command` | «Command» | Input til `CompleteTask.Handler`. |
| `IRatingService` | «Interface» | Kontrakt for `RatingService` — kun én metode i hele grænsefladen, `SubmitAsync`. |
| `RatingService` | «Service» | Bedømmer en Contribution og betaler Contributoren med det samme (før `SaveChangesAsync`). Samme `TasksDbContext`, samme `IPayments` som `TaskService` allerede bruger. |
| `Rating` | «Entity» | En Posters bedømmelse af én Contribution. Uforanderlig — ingen state-transition-metoder. |
| `RatingOutcome` | «Enumeration» | Alle 6 reelle værdier vist — det er den fulde liste `SubmitAsync` kan returnere. |

### Nye/udvidede metoder og attributter på eksisterende klasser

- **`ITaskService`** (eksisterende «Interface»): ny metode
  `CompleteAsync(id: Guid, postedBy: Guid, ct): Task<TaskOutcome>` (7. af
  de 10 metoder i den fulde grænseflade er nu i brug i kæden — resten,
  `DeleteAsync`/`UpdateContentAsync`/`StartAsync`, bliver aldrig krævet af
  nogen af de 8 User Stories i denne kæde).
- **`TaskService`**: samme nye metode. Genbruger det allerede kendte
  private `-FindPeerTaskAsync`-tjek (fra US4b) til at afgøre, om der er
  ubrugt escrow at refundere — ingen nye felter, kun ny metode-krop.
- **`Contribution`** (eksisterende «Entity»): ny metode
  `+Complete(completedAt: DateTimeOffset): bool` (sætter Status til
  COMPLETED, kun fra IN_PROGRESS — kaldt af `SubmitAsync`, ikke af
  `CompleteAsync`).
- **`TaskOutcome`** (eksisterende «Enumeration»): ny værdi
  `ContributionsNotRated` (7 af de 9 reelle værdier er nu vist i kæden —
  `NoContributors`/`ContributionsInProgress` hører til Start/Cancel, som
  aldrig bliver en del af denne kæde).
- **`IPayments`** (eksisterende «Interface»): tre nye metoder —
  `RewardContributionAsync(contributionId, contributorId, karmaKoins, ct)`
  (Organization Tasks, KK), `ReleaseEscrowAsync(contributionId,
  contributorId, kroner, ct)` (Peer Tasks, DKK — frigiver fra escrow til
  Contributoren), `RefundEscrowAsync(taskId, posterId, kroner, ct)` (Peer
  Tasks — refunderer ubrugt escrow ved `CompleteAsync`). **Alle 4 af 4
  metoder er nu i brug** — `IPayments`-grænsefladen er komplet.
- **`PaymentsService`**: samme tre nye metoder. Alle tre er simple,
  enkeltstående `ILedger.TransferAsync`-kald — ingen af dem rører
  `IPaymentProvider` (det gør kun `HoldEscrowAsync`s korthenter-fallback,
  via `DepositAsync`, allerede vist i US4b).

> `IPaymentProvider.PayOutAsync` forbliver ubrugt i hele denne kæde — den
> hører til en separat, selvstændig udbetalingsflow i Payments-modulet
> (brugeren hæver sin egen saldo til banken), som ingen af de 8 User
> Stories dækker.

### Nye relationer

- `SubmitRatingEndpoint` **bruger** `SubmitRating.Handler`
- `SubmitRatingEndpoint` **bruger** `RatingOutcomeResults`
- `CompleteTaskEndpoint` **bruger** `CompleteTask.Handler`
- `CompleteTaskEndpoint` **bruger** `TaskOutcomeResults`
- `SubmitRating.Handler` **-ratings** → `IRatingService`
- `SubmitRating.Handler` **bruger** `SubmitRating.Command`
- `CompleteTask.Handler` **-tasks** → `ITaskService`
- `CompleteTask.Handler` **bruger** `CompleteTask.Command`
- `RatingService` **implementerer** `IRatingService`
- `RatingService` **-db** → `TasksDbContext`
- `RatingService` **-payments** → `IPayments`
- `RatingService` **opretter** `Rating`
- `Rating` **+ContributionId** → `Contribution`
- `RatingOutcomeResults` **bruger** `RatingOutcome`

### Mermaid

```mermaid
classDiagram
class SubmitRatingEndpoint {
  <<Boundary>>
  +Map(contributions : IEndpointRouteBuilder) void [static]
  -HandleRequestAsync(taskId : Guid, contributionId : Guid, request, user : ClaimsPrincipal, handler : Handler, ct) Task~IResult~ [static]
}
class CompleteTaskEndpoint {
  <<Boundary>>
  +Map(tasks : IEndpointRouteBuilder) void [static]
  -HandleRequestAsync(id : Guid, user : ClaimsPrincipal, handler : Handler, ct) Task~IResult~ [static]
}
class RatingOutcomeResults {
  <<Boundary>>
  +ToResult(this outcome : RatingOutcome) IResult [static]
}
class SubmitRating_Handler["SubmitRating.Handler"] {
  <<Controller>>
  -ratings : IRatingService
  +HandleAsync(command : Command, ct) Task~RatingOutcome~
}
class CompleteTask_Handler["CompleteTask.Handler"] {
  <<Controller>>
  -tasks : ITaskService
  +HandleAsync(command : Command, ct) Task~TaskOutcome~
}
class SubmitRating_Command["SubmitRating.Command"] {
  <<Command>>
  +ContributionId : Guid
  +TaskId : Guid
  +PosterId : Guid
  +Score : int
}
class CompleteTask_Command["CompleteTask.Command"] {
  <<Command>>
  +Id : Guid
  +PostedBy : Guid
}
class IRatingService {
  <<Interface>>
  +SubmitAsync(contributionId : Guid, taskId : Guid, posterId : Guid, score : int, ct) Task~RatingOutcome~
}
class RatingService {
  <<Service>>
  -db : TasksDbContext
  -payments : IPayments
  +SubmitAsync(contributionId : Guid, taskId : Guid, posterId : Guid, score : int, ct) Task~RatingOutcome~
}
class Rating {
  <<Entity>>
  +Id : Guid
  +ContributionId : Guid
  +RaterId : Guid
  +Score : int
  +CreatedAt : DateTimeOffset
}
class RatingOutcome {
  <<enumeration>>
  Succeeded
  NotFound
  TaskNotInProgress
  AlreadyRated
  ContributionCancelled
  ConcurrentChange
}
class ITaskService {
  <<Interface>>
  +CompleteAsync(id : Guid, postedBy : Guid, ct) Task~TaskOutcome~
}
class TaskService {
  <<Service>>
  +CompleteAsync(id : Guid, postedBy : Guid, ct) Task~TaskOutcome~
}
class Contribution {
  <<Entity>>
  +Complete(completedAt : DateTimeOffset) bool
}
class TaskOutcome {
  <<enumeration>>
  ContributionsNotRated
}
class IPayments {
  <<Interface>>
  +RewardContributionAsync(contributionId : Guid, contributorId : Guid, karmaKoins : long, ct) Task
  +ReleaseEscrowAsync(contributionId : Guid, contributorId : Guid, kroner : decimal, ct) Task
  +RefundEscrowAsync(taskId : Guid, posterId : Guid, kroner : decimal, ct) Task
}
class PaymentsService {
  <<Service>>
  +RewardContributionAsync(contributionId : Guid, contributorId : Guid, karmaKoins : long, ct) Task
  +ReleaseEscrowAsync(contributionId : Guid, contributorId : Guid, kroner : decimal, ct) Task
  +RefundEscrowAsync(taskId : Guid, posterId : Guid, kroner : decimal, ct) Task
}
SubmitRatingEndpoint ..> SubmitRating_Handler : uses
SubmitRatingEndpoint ..> RatingOutcomeResults : uses
CompleteTaskEndpoint ..> CompleteTask_Handler : uses
CompleteTaskEndpoint ..> TaskOutcomeResults : uses
SubmitRating_Handler --> IRatingService : -ratings
SubmitRating_Handler ..> SubmitRating_Command : uses
CompleteTask_Handler --> ITaskService : -tasks
CompleteTask_Handler ..> CompleteTask_Command : uses
RatingService ..|> IRatingService
RatingService --> TasksDbContext : -db
RatingService --> IPayments : -payments
RatingService --> Rating : creates
Rating --> Contribution : +ContributionId
RatingOutcomeResults ..> RatingOutcome : uses
PaymentsService ..|> IPayments
```

## Frontend

### Nye klasser

| Klasse | Stereotype | Rolle |
|---|---|---|
| `RatePeerDialogComponent` | «Controller» | Bekræftelsesdialog til at bedømme én Contributor 1-5 stjerner. Nulstiller altid til 5, hver gang den åbnes. |
| `RatingsApiService` | «Boundary» | HTTP-klient mod Ratings — kun én metode i hele servicen: `submitRating`. |

### Nye/udvidede metoder og attributter på eksisterende klasser

- **`TaskDetailsComponent`** (eksisterende «Controller»): hele
  "Afslut & overfør"-flowet bliver relevant nu — dialogen bedømmer én
  Contributor ad gangen, og til sidst kalder Client `completeTask()` —
  `-ratingsApi: RatingsApiService`,
  `+ratingTarget: WritableSignal<ContributionResponse | null>`,
  `+ratingDialogOpen: WritableSignal<boolean>`,
  `+finishing: WritableSignal<boolean>`, `+canFinish: Signal<boolean>`,
  `+finishTask(): void`, `-openRating(contribution): void`,
  `+onRatingDialogOpenChange(open): void`, `-rateNextRemaining(): void`,
  `+confirmRating(score): void`.
- **`TasksApiService`** (eksisterende «Boundary»): ny metode
  `completeTask(id): Observable<void>` (7. af de 10 metoder er nu i brug i
  kæden — `startTask`/`deleteTask`/`updateTaskContent` bliver aldrig
  krævet af nogen af de 8 User Stories).

### Nye relationer

- `TaskDetailsComponent` **-ratingsApi** → `RatingsApiService`
- `TaskDetailsComponent` **bruger** `RatePeerDialogComponent`

### Mermaid

```mermaid
classDiagram
class RatePeerDialogComponent {
  <<Controller>>
  +open : ModelSignal~boolean~
  +peerName : InputSignal~string~
  +pending : InputSignal~boolean~
  +confirmed : OutputEmitterRef~number~
  #score : WritableSignal~number~
  +constructor()
}
class RatingsApiService {
  <<Boundary>>
  +submitRating(taskId, contributionId, request) Observable~void~
}
class TaskDetailsComponent {
  <<Controller>>
  -ratingsApi : RatingsApiService
  +ratingTarget : WritableSignal~ContributionResponse~
  +ratingDialogOpen : WritableSignal~boolean~
  +finishing : WritableSignal~boolean~
  +canFinish : Signal~boolean~
  +finishTask() void
  -openRating(contribution) void
  +onRatingDialogOpenChange(open : boolean) void
  -rateNextRemaining() void
  +confirmRating(score : number) void
}
TaskDetailsComponent --> RatingsApiService : -ratingsApi
TaskDetailsComponent ..> RatePeerDialogComponent : uses
```

## Kæden er nu komplet

Otte User Stories, ét gennemgående klassediagram i delta-form. Slutstatus
for de grænseflader, der er bygget op gradvist gennem kæden:

| Grænseflade | Metoder i brug | Fulde antal |
|---|---|---|
| `ITaskService` | 7 (`CreateOrganizationTaskAsync`, `CreatePeerTaskAsync`, `UpdateStatusAsync`, `GetAsync`, `GetMineAsync`, `GetOpenAsync`, `CompleteAsync`) | 10 |
| `ITaskApplicationService` | 6 (alle undtagen `GetAsync`) | 7 |
| `IContributionService` | 1 (`GetForTaskAsync`) | 2 |
| `IRatingService` | 1 (`SubmitAsync`) | 1 |
| `IPayments` | 4 (alle) | 4 |
| `TasksApiService` (FE) | 7 (alle undtagen `startTask`/`deleteTask`/`updateTaskContent`) | 10 |
| `ApplicationsApiService` (FE) | 6 (alle) | 6 |
| `ContributionsApiService` (FE) | 1 (alle) | 1 |
| `RatingsApiService` (FE) | 1 (alle) | 1 |

De metoder, der aldrig blev krævet (`ITaskService.DeleteAsync`/
`UpdateContentAsync`/`StartAsync`, `ITaskApplicationService.GetAsync`,
`IContributionService.GetAsync`, `TasksApiService.startTask`/`deleteTask`/
`updateTaskContent`, `IPaymentProvider.PayOutAsync`), hører til
funktionalitet (redigering, start af Task, sletning, enkelt-opslag,
selvstændig udbetaling) som ingen af de 8 User Stories i denne kæde dækker.
