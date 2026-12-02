# US4b: Peer opretter og offentliggør en opgave — Klassediagram (delta)

Dette dokument bygger ovenpå [`US4a_Klassediagram.md`](../US4a/US4a_Klassediagram.md)
og gentegner ikke dets klasser. Her vises kun:

- **Nye klasser** — klasser der slet ikke var med i US4a, i fuld detalje.
- **Nye/udvidede metoder og attributter** — nye medlemmer på klasser, der
  allerede findes i US4a (fx `TaskService` får et nyt felt og en ny metode,
  men gentages ikke i sin helhed).
- **Nye relationer** — herunder relationer der *bruger* en allerede-kendt
  klasse (fx `CreatePeerTaskEndpoint` → `TaskOutcomeResults`). I Mermaid-koden
  optræder sådan en allerede-kendt klasse derfor som en tom, ustereotypet
  boks — det er forventet; se US4a for dens fulde indhold.

Klasserne er identificeret ud fra denne User Storys egne "2 - klasser"-sider
(`US4b/BE/US4b_{1,2}_*.drawio` og `US4b/FE/US4b_{1,2}_*.drawio`), kombineret
fra Create- og Publish-flowet, ligesom i US4a.

**Et par facit-sider nævner klasser, der viser sig ikke reelt at være en del
af "opretter og offentliggør"-flowet** (samme situation som `PeerTask`/
`TaskApplication`/`Contribution` i US4a-kæden): `TaskApplication` og
`Contribution` optræder på Publish-siden, men `UpdateStatusAsync`s
OPEN-gren (selve "Publicér") rører dem stadig slet ikke — det gør kun
CANCELLED-grenen og GetTask/GetMyTasks' deltagertælling. De er derfor
bevidst udeladt her, af samme grund som i US4a. `ShellComponent`,
`NAVIGATION` og `TASK_STATUS` nævnes også på Frontend-facit-siderne, men er
uændrede og tilføjer intet nyt til Peer-flowet, så de er heller ikke
gentegnet.

## Backend

### Nye klasser

| Klasse | Stereotype | Rolle |
|---|---|---|
| `CreatePeerTaskEndpoint` | «Boundary» | HTTP POST /tasks/peer — opretter en Task som DRAFT. Samme mønster som `CreateOrganizationTaskEndpoint`. |
| `CreatePeerTask.Handler` | «Controller» | Orkestrerer oprettelse af en Peer Task. Ren gennemstilling til `ITaskService.CreatePeerTaskAsync` — ingen egen logik. |
| `CreatePeerTask.Command` | «Command» | Input til `CreatePeerTask.Handler`. |
| `PeerTask` | «Entity» | Peer-specifik tillægsrække (1:1 med Task via TaskId) — beløb og valuta for belønningen. Var i US4a kun refereret via en gren, der ikke hørte til "opretter og offentliggør"; oprettes og bruges reelt for første gang i kæden her. |
| `Asset` | «Enumeration» | Valuta/enhed en belønning udbetales i: `KK` (Karma Koins, Organization Tasks) eller `DKK` (Peer Tasks). |
| `IPayments` | «Interface» (Payments-modulet) | Kontrakt for betalingsmodulet — kun `HoldEscrowAsync` er relevant her; `RewardContributionAsync`/`ReleaseEscrowAsync`/`RefundEscrowAsync` hører til bedømmelse/annullering/completion i senere User Stories. |
| `EscrowHoldOutcome` | «Enumeration» | Resultatet af et escrow-hold: `Held` eller `CardDeclined`. |
| `PaymentsService` | «Service» | Implementerer `IPayments`. Holder beløbet (`RewardAmount × MaxParticipants`) i escrow, når en Peer Task åbnes. |
| `ILedger` | «Interface» (Payments-modulet) | Kontrakt for den interne ledger — kun `TransferAsync`/`CompleteAsync` er relevante her; `GetBalanceAsync`/`GetHistoryAsync` hører til saldo-/historikvisning, ikke en del af denne kæde. |
| `LedgerService` | «Service» | Implementerer `ILedger`. Bogfører en overførsel som to `LedgerEntry`-linjer på én `Transaction`; går via kortudbyderen, hvis Posterens saldo ikke dækker. |
| `IPaymentProvider` | «Interface» (Payments-modulet) | Kontrakt for det eksterne kort-gateway — kun `ChargeAsync` er relevant her; `PayOutAsync` hører til en senere udbetalingsflow. |
| `FakePaymentProvider` | «ExternalService» | Stand-in for en rigtig korthenter. `ChargeAsync` returnerer altid `true` — en reel kortafvisning (`CardDeclined`) kan derfor ikke udløses, før den erstattes af en rigtig udbyder. |
| `PaymentsDbContext` | «UnitOfWork» | EF Core DbContext for Payments-modulet. |
| `Account` | «Entity» | Kun refereret — `LedgerService` læser/opretter konti (Posterens, platformens Escrow-konto, og evt. External) som del af et hold. |
| `Transaction` | «Entity» | Kun refereret — et hold bogfører én `ESCROW_HOLD`-transaktion (og evt. én `DEPOSIT`, hvis saldoen ikke dækker). |
| `LedgerEntry` | «Entity» | Kun refereret — hver `Transaction` opretter to `LedgerEntry`-linjer (debet/kredit). |

### Nye/udvidede metoder og attributter på eksisterende klasser

- **`ITaskService`** (eksisterende «Interface»): ny metode
  `CreatePeerTaskAsync(postedBy, postedByName, content: TaskContent, rewardAmount: decimal, currency: Asset, ct): Task<CreateTaskResult>`
  (5. af de 10 metoder i den fulde grænseflade er nu i brug i kæden).
- **`TaskService`** (eksisterende «Service»): samme nye metode
  `CreatePeerTaskAsync(...)` (ren DRAFT-oprettelse — rører ikke `IPayments`
  overhovedet); nyt privat felt `-payments: IPayments`; ny privat metode
  `-FindPeerTaskAsync(taskId: Guid, ct): Task<PeerTask?>`, som
  `UpdateStatusAsync`s OPEN-gren bruger til at afgøre, om Tasken er en Peer
  Task og dermed skal have escrow holdt (`task.MaxParticipants × PeerTask.RewardAmount`).
  **`UpdateStatusAsync`s egen signatur er uændret** — al ny adfærd ligger i
  metodens krop, ikke i dens parametre, så den gentegnes ikke her.
- **`TasksDbContext`** (eksisterende «UnitOfWork»): nyt DbSet
  `+PeerTasks: DbSet<PeerTask>` (var udeladt i US4a, fordi intet dengang
  brugte det).
- **`TaskOutcome`** (eksisterende «Enumeration»): ny værdi `PaymentDeclined`
  — returneres af `UpdateStatusAsync`, når escrow-holdet afvises af
  kortudbyderen (mappes til HTTP 402 af `TaskOutcomeResults`, som i sig selv
  er uændret).

`CreatePeerTaskEndpoint`/`.Handler`/`.Command` rører slet ikke Payments —
bekræftet i kildekoden: oprettelse er ren indsættelse af en DRAFT Task +
PeerTask-række. Escrow-holdet sker udelukkende, når Tasken senere
**publiceres** via den allerede eksisterende
`UpdateTaskStatusEndpoint → UpdateTaskStatus.Handler → TaskService.UpdateStatusAsync`-kæde
fra US4a, som ikke selv har fået nye medlemmer (kun `TaskService`s interne
krop er udvidet).

### Nye relationer

- `CreatePeerTaskEndpoint` **bruger** `CreatePeerTask.Handler`
- `CreatePeerTaskEndpoint` **bruger** `TaskOutcomeResults` (fejl-grenen, samme mønster som `CreateOrganizationTaskEndpoint`)
- `CreatePeerTask.Handler` **-tasks** → `ITaskService`
- `CreatePeerTask.Handler` **bruger** `CreatePeerTask.Command`
- `TaskService` **-payments** → `IPayments`
- `TaskService` **bruger** `PeerTask` (via `FindPeerTaskAsync`, kaldt fra `UpdateStatusAsync`s OPEN-gren)
- `TasksDbContext` **+PeerTasks** → `PeerTask`
- `PeerTask` **+Currency** → `Asset`
- `CreatePeerTask.Command` **+Currency** → `Asset`
- `IPayments` **bruger** `EscrowHoldOutcome`
- `PaymentsService` **implementerer** `IPayments`
- `PaymentsService` **bruger** `EscrowHoldOutcome`
- `PaymentsService` **-ledger** → `ILedger`
- `PaymentsService` **-provider** → `IPaymentProvider`
- `LedgerService` **implementerer** `ILedger`
- `LedgerService` **-db** → `PaymentsDbContext`
- `FakePaymentProvider` **implementerer** `IPaymentProvider`
- `PaymentsDbContext` **+Accounts** → `Account`
- `PaymentsDbContext` **+Transactions** → `Transaction`
- `PaymentsDbContext` **+LedgerEntries** → `LedgerEntry`

### Mermaid

```mermaid
classDiagram
class CreatePeerTaskEndpoint {
  <<Boundary>>
  +Map(peer : IEndpointRouteBuilder) void [static]
  -HandleRequestAsync(request, user : ClaimsPrincipal, handler : Handler, ct) Task~IResult~ [static]
}
class CreatePeerTask_Handler["CreatePeerTask.Handler"] {
  <<Controller>>
  -tasks : ITaskService
  +HandleAsync(command : Command, ct) Task~CreateTaskResult~
}
class CreatePeerTask_Command["CreatePeerTask.Command"] {
  <<Command>>
  +PostedBy : Guid
  +PostedByName : string
  +Title : string
  +Description : string
  +CategoryId : Guid
  +MaxParticipants : int
  +Location : string
  +TimeSlot : string
  +RewardAmount : decimal
  +Currency : Asset
}
class PeerTask {
  <<Entity>>
  +MinRewardAmount : decimal
  +MaxRewardAmount : decimal
  +TaskId : Guid
  +RewardAmount : decimal
  +Currency : Asset
}
class Asset {
  <<enumeration>>
  KK
  DKK
}
class IPayments {
  <<Interface>>
  +HoldEscrowAsync(taskId : Guid, posterId : Guid, kroner : decimal, ct) Task~EscrowHoldOutcome~
}
class EscrowHoldOutcome {
  <<enumeration>>
  Held
  CardDeclined
}
class PaymentsService {
  <<Service>>
  -ledger : ILedger
  -provider : IPaymentProvider
  +HoldEscrowAsync(taskId : Guid, posterId : Guid, kroner : decimal, ct) Task~EscrowHoldOutcome~
  -DepositAsync(taskId : Guid, posterId : Guid, amount : Money, ct) Task~bool~
}
class ILedger {
  <<Interface>>
  +TransferAsync(request : TransferRequest, ct) Task~TransferResult~
  +CompleteAsync(transactionId : Guid, succeeded : bool, ct) Task
}
class LedgerService {
  <<Service>>
  -db : PaymentsDbContext
  +TransferAsync(request : TransferRequest, ct) Task~TransferResult~
  +CompleteAsync(transactionId : Guid, succeeded : bool, ct) Task
}
class IPaymentProvider {
  <<Interface>>
  +ChargeAsync(userId : Guid, amount : Money, transactionId : Guid, ct) Task~bool~
}
class FakePaymentProvider {
  <<ExternalService>>
  +ChargeAsync(userId : Guid, amount : Money, transactionId : Guid, ct) Task~bool~
}
class PaymentsDbContext {
  <<UnitOfWork>>
  +Accounts : DbSet~Account~
  +Transactions : DbSet~Transaction~
  +LedgerEntries : DbSet~LedgerEntry~
}
class Account {
  <<Entity>>
}
class Transaction {
  <<Entity>>
}
class LedgerEntry {
  <<Entity>>
}
class ITaskService {
  <<Interface>>
  +CreatePeerTaskAsync(postedBy, postedByName, content : TaskContent, rewardAmount : decimal, currency : Asset, ct) Task~CreateTaskResult~
}
class TaskService {
  <<Service>>
  -payments : IPayments
  +CreatePeerTaskAsync(postedBy, postedByName, content : TaskContent, rewardAmount : decimal, currency : Asset, ct) Task~CreateTaskResult~
  -FindPeerTaskAsync(taskId : Guid, ct) Task~PeerTask?~
}
class TasksDbContext {
  <<UnitOfWork>>
  +PeerTasks : DbSet~PeerTask~
}
class TaskOutcome {
  <<enumeration>>
  PaymentDeclined
}
CreatePeerTaskEndpoint ..> CreatePeerTask_Handler : uses
CreatePeerTaskEndpoint ..> TaskOutcomeResults : uses
CreatePeerTask_Handler --> ITaskService : -tasks
CreatePeerTask_Handler ..> CreatePeerTask_Command : uses
TaskService --> IPayments : -payments
TaskService ..> PeerTask : uses
TasksDbContext --> PeerTask : +PeerTasks
PeerTask --> Asset : +Currency
CreatePeerTask_Command --> Asset : +Currency
IPayments ..> EscrowHoldOutcome : uses
PaymentsService ..|> IPayments
PaymentsService ..> EscrowHoldOutcome : uses
PaymentsService --> ILedger : -ledger
PaymentsService --> IPaymentProvider : -provider
LedgerService ..|> ILedger
LedgerService --> PaymentsDbContext : -db
FakePaymentProvider ..|> IPaymentProvider
PaymentsDbContext --> Account : +Accounts
PaymentsDbContext --> Transaction : +Transactions
PaymentsDbContext --> LedgerEntry : +LedgerEntries
```

## Frontend

### Nye klasser

| Klasse | Stereotype | Rolle |
|---|---|---|
| `taskErrorMessage` | «Utility» | Oversætter en fejlet Task-request til en dansk besked ud fra HTTP-status. Blev allerede kaldt stiltiende af `TaskFormDialogComponent`/`TaskDetailsComponent` i US4a, men bliver først værd at vise som egen klasse nu, pga. den nye 402-gren ("Kortet blev afvist, så opgaven blev ikke publiceret.") ved publicering af en Peer Task. |

### Nye/udvidede metoder og attributter på eksisterende klasser

- **`TasksApiService`** (eksisterende «Boundary»): ny metode
  `createPeerTask(request): Observable<CreatePeerTaskResponse>` (5. af de 10
  metoder i den fulde service er nu i brug i kæden).
- **`Task`** (eksisterende «Model»): to nye felter, begge allerede i
  modellen siden US4a men først værd at vise nu, fordi beløb og opgavetype
  først bliver meningsfuldt forskellige, når Peer- og Organization-opgaver
  optræder side om side:
  - `price: { amount: number, currency?: string }` (vist i diagrammet som `Price`, samme princip som `StatusBadge` — se US4a)
  - `requesterType: 'organization' | 'peer'`
- **`TaskCardComponent`** (eksisterende «Controller»): ny beregnet egenskab
  `taskTypeIcon: Signal<string>` — ikonet der viser, om Tasken er postet af
  en Organization eller en Peer.

### Nye relationer

- `TaskFormDialogComponent` **bruger** `taskErrorMessage` (reelt uændret siden US4a — først tegnet nu)
- `TaskDetailsComponent` **bruger** `taskErrorMessage` (samme bemærkning — kaldt af `runAction`s fejlhåndtering)
- `TaskCardComponent` **bruger** `requesterType` på sin eksisterende `-task` → `Task`-association (ingen ny association, kun et nyt felt i brug)

### Mermaid

```mermaid
classDiagram
class taskErrorMessage {
  <<Utility>>
  +taskErrorMessage(error : unknown, fallback : string, overrides : Partial~Record~number,string~~) string
}
class TasksApiService {
  <<Boundary>>
  +createPeerTask(request) Observable~CreatePeerTaskResponse~
}
class Task {
  <<Model>>
  +price : Price
  +requesterType : 'organization' | 'peer'
}
class TaskCardComponent {
  <<Controller>>
  #taskTypeIcon : Signal~string~
}
TaskFormDialogComponent ..> taskErrorMessage : uses
TaskDetailsComponent ..> taskErrorMessage : uses
```
