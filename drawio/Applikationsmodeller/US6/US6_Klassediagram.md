# US6: Peer trækker en Application tilbage — Klassediagram (delta)

Dette dokument bygger ovenpå [`US5_Klassediagram.md`](../US5/US5_Klassediagram.md)
(der bygger på US4b, der bygger på US4a) og gentegner ikke deres klasser —
se dem for alt, der ikke nævnes her. Samme delta-princip som før: **Nye
klasser** vises i fuld detalje; **nye metoder/attributter** på
allerede-kendte klasser vises som en tilføjelse, ikke en gentegning.

Klasserne er identificeret ud fra denne User Storys egen "2 - klasser"-side
(`US6/BE/US6_WithdrawApplication.drawio` og
`US6/FE/US6_WithdrawApplication.drawio`).

**En Peer kan trække sin Application tilbage, uanset om den stadig er
PENDING (en anmodning) eller allerede ACCEPTED (de er en aktiv
Contributor).** Det er her `Contribution`-entiteten for første gang får sin
fulde detalje i kæden (den var kun en tom reference-boks siden US5) — fordi
at trække en allerede-accepteret Application tilbage reelt annullerer det
tilhørende Contribution. At trække den tilbage rører **ikke** escrow/
betalinger: en enkelt Contributor, der forlader opgaven, udløser ingen
refusion (det sker kun når hele Tasken annulleres af Posteren — ikke en del
af denne kæde).

## Backend

### Nye klasser

| Klasse | Stereotype | Rolle |
|---|---|---|
| `WithdrawTaskApplicationEndpoint` | «Boundary» | HTTP DELETE — Peer trækker sin egen Application tilbage (route-params: Task-id + Application-id). Ingen request body, så ingen DTO og ingen 400-validering — kun ASP.NET's egen 401/403-pipeline før endpointet kaldes. |
| `WithdrawTaskApplication.Handler` | «Controller» | Ren gennemstilling til `ITaskApplicationService.WithdrawAsync`. |
| `WithdrawTaskApplication.Command` | «Command» | Input til `WithdrawTaskApplication.Handler`. |

### Nye/udvidede metoder og attributter på eksisterende klasser

- **`ITaskApplicationService`** (eksisterende «Interface»): ny metode
  `WithdrawAsync(id: Guid, taskId: Guid, peerId: Guid, ct): Task<ApplicationOutcome>`
  (3. af de 7 metoder er nu i brug i kæden).
- **`TaskApplicationService`**: samme nye metode. Tjekker ejerskab, at
  Tasken stadig tillader ansøgnings-ændringer (`Task.AllowsApplicationChanges`,
  allerede kendt fra tidligere i kæden), og — hvis Applicationen er
  ACCEPTED — finder og annullerer den tilhørende `Contribution` (inline
  forespørgsel, ingen navngiven hjælpemetode).
- **`TaskApplication`** (eksisterende «Entity»): ny metode `+Withdraw(): bool`
  (sætter Status til WITHDRAWN, kun fra PENDING eller ACCEPTED). `Accept()`/
  `Reject()` hører stadig til US7.
- **`Contribution`** (eksisterende «Entity», hidtil tom reference-boks): nu
  med fulde felter — `+Id: Guid`, `+ApplicationId: Guid`,
  `+Status: ContributionStatus`, `+JoinedAt: DateTimeOffset`,
  `+CompletedAt: DateTimeOffset?`, og metoden `+Cancel(): bool` (kaldt af
  `WithdrawAsync`). `+Complete(completedAt): bool` hører til US8.
- **`ApplicationOutcome`** (eksisterende «Enumeration»): tre nye værdier
  reachable fra `WithdrawAsync` — `ApplicationNotFound`, `TaskClosed`,
  `InvalidStatus` (nu 8 af de 10 reelle værdier vist i kæden; kun `TaskFull`
  og `ConcurrentChange` mangler, begge Accept-specifikke, US7).

### Nye klasser (enum)

| Klasse | Stereotype | Rolle |
|---|---|---|
| `ContributionStatus` | «Enumeration» | Et Contributions livscyklus-status (alle 3 værdier vist: `IN_PROGRESS`, `COMPLETED`, `CANCELLED`). |

### Nye relationer

- `WithdrawTaskApplicationEndpoint` **bruger** `WithdrawTaskApplication.Handler`
- `WithdrawTaskApplicationEndpoint` **bruger** `ApplicationOutcomeResults`
- `WithdrawTaskApplication.Handler` **-service** → `ITaskApplicationService`
- `WithdrawTaskApplication.Handler` **bruger** `WithdrawTaskApplication.Command`
- `Contribution` **+Status** → `ContributionStatus`

### Mermaid

```mermaid
classDiagram
class WithdrawTaskApplicationEndpoint {
  <<Boundary>>
  +Map(applications : IEndpointRouteBuilder) void [static]
  -HandleRequestAsync(taskId : Guid, id : Guid, user : ClaimsPrincipal, handler : Handler, ct) Task~IResult~ [static]
}
class WithdrawTaskApplication_Handler["WithdrawTaskApplication.Handler"] {
  <<Controller>>
  -service : ITaskApplicationService
  +HandleAsync(command : Command, ct) Task~ApplicationOutcome~
}
class WithdrawTaskApplication_Command["WithdrawTaskApplication.Command"] {
  <<Command>>
  +Id : Guid
  +TaskId : Guid
  +PeerId : Guid
}
class ITaskApplicationService {
  <<Interface>>
  +WithdrawAsync(id : Guid, taskId : Guid, peerId : Guid, ct) Task~ApplicationOutcome~
}
class TaskApplicationService {
  <<Service>>
  +WithdrawAsync(id : Guid, taskId : Guid, peerId : Guid, ct) Task~ApplicationOutcome~
}
class TaskApplication {
  <<Entity>>
  +Withdraw() bool
}
class Contribution {
  <<Entity>>
  +Id : Guid
  +ApplicationId : Guid
  +Status : ContributionStatus
  +JoinedAt : DateTimeOffset
  +CompletedAt : DateTimeOffset
  +Cancel() bool
}
class ApplicationOutcome {
  <<enumeration>>
  ApplicationNotFound
  TaskClosed
  InvalidStatus
}
class ContributionStatus {
  <<enumeration>>
  IN_PROGRESS
  COMPLETED
  CANCELLED
}
WithdrawTaskApplicationEndpoint ..> WithdrawTaskApplication_Handler : uses
WithdrawTaskApplicationEndpoint ..> ApplicationOutcomeResults : uses
WithdrawTaskApplication_Handler --> ITaskApplicationService : -service
WithdrawTaskApplication_Handler ..> WithdrawTaskApplication_Command : uses
Contribution --> ContributionStatus : +Status
```

## Frontend

### Nye klasser

| Klasse | Stereotype | Rolle |
|---|---|---|
| `WithdrawDialogComponent` | «Controller» | Bekræftelsesdialog for at trække en Application tilbage (eller forlade en opgave, hvis den allerede var accepteret). |

> `WithdrawableParticipation` (`'requested' \| 'accepted'`) er bevidst ikke
> givet sin egen klasseboks — ren union-type, ligesom `ParticipationStatus`.

### Nye/udvidede metoder og attributter på eksisterende klasser

- **`TaskDetailsComponent`** (eksisterende «Controller»): hele
  "træk tilbage/forlad"-flowet bliver relevant nu —
  `#canWithdraw: Signal<boolean>`,
  `#withdrawParticipation: Signal<WithdrawableParticipation>`,
  `#withdrawLabel: Signal<string>`,
  `#withdrawDialogOpen: WritableSignal<boolean>`,
  `#withdrawing: WritableSignal<boolean>`,
  `#confirmWithdraw(): void`.
- **`ApplicationsApiService`** (eksisterende «Boundary»): ny metode
  `withdrawApplication(taskId, applicationId): Observable<void>` (3. af de
  6 metoder er nu i brug i kæden).

### Nye relationer

- `TaskDetailsComponent` **bruger** `WithdrawDialogComponent`

### Mermaid

```mermaid
classDiagram
class WithdrawDialogComponent {
  <<Controller>>
  +open : ModelSignal~boolean~
  +participation : InputSignal~WithdrawableParticipation~
  +pending : InputSignal~boolean~
  +confirmed : OutputEmitterRef~void~
  #label : Signal~string~
  #warning : Signal~string~
}
class TaskDetailsComponent {
  <<Controller>>
  #canWithdraw : Signal~boolean~
  #withdrawParticipation : Signal~WithdrawableParticipation~
  #withdrawLabel : Signal~string~
  #withdrawDialogOpen : WritableSignal~boolean~
  #withdrawing : WritableSignal~boolean~
  #confirmWithdraw() void
}
class ApplicationsApiService {
  <<Boundary>>
  +withdrawApplication(taskId, applicationId) Observable~void~
}
TaskDetailsComponent ..> WithdrawDialogComponent : uses
```
