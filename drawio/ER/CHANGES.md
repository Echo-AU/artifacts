# ER-diagram: ændringslog (`merged-updated.drawio`)

Denne version er lavet ud fra `final-frfr.drawio` (den nyeste Task-opdatering) som
base. Payment-domænets opdateringer fra `reneupdate.drawio` er smeltet ind, og
**hele diagrammet er derefter krydstjekket felt-for-felt mod den faktiske kode i
`/echo-backend`** (Domain-klasser + EF Core-konfigurationer i alle fire moduler:
Users, Tasks, Payments, Rewards). Koden er behandlet som Source of Truth —
hvor diagrammet og koden var uenige, er diagrammet rettet til at følge koden.

Selve filen er patchet i stedet for gentegnet: eksisterende tabeller, id'er,
styling og placering fra `final-frfr.drawio` er bevaret hvor de stadig er
korrekte; kun det der faktisk er ændret, er rørt ved.

## Fjernede tabeller (findes ikke i koden)

| Tabel | Hvorfor fjernet |
|---|---|
| `Profile` | Findes ikke. Ingen `profile_name`, `bio`, `avg_rating` osv. nogen steder i koden. `Rating.cs` har ligefrem en `TODO(BLOCKED: Users)`-kommentar om at det venter på en Peer-entitet, der ikke findes. |
| `Peer` | Findes ikke som selvstændig tabel. "Peer" er udelukkende en ASP.NET Identity-**rolle** på `User`. |
| `Organization` | Samme — kun en rolle. `cvr` sidder direkte på `User` (`ApplicationUser.Cvr`). |
| `RewardPartner` | Samme — kun en rolle. |
| `Redemption` | Findes slet ikke som entitet nogen steder i kodebasen (hverken i Rewards- eller Payments-modulet). `quantity`, `remaining_quantity`, `unit_cost`, `total_cost`, `REDEMPTION_STATUS` er alle udokumenterede/aspirational. |

Beslutningen om at fjerne dem fremfor at beholde dem som "planlagt" blev
bekræftet eksplicit undervejs i opgaven.

## Nye tabeller

| Tabel | Hvorfor |
|---|---|
| `Role` | Erstatter User/Peer/Organization/RewardPartner-hierarkiet. Modellerer den reelle ASP.NET Identity-rolle (`AspNetRoles`/`AspNetUserRoles`): Peer, Organization, RewardPartner, Admin. Relation `User --N:M-- Role` (via `har`). |
| `RewardCategory` | `Reward.CategoryId` er i koden en rigtig FK til en `RewardCategory`-tabel (`RewardCategoryConfiguration.cs`), ikke et enum som diagrammet antog. |

## Felt-ændringer pr. tabel

**User** (7 → 6 felter) — forenklet til kun de felter der reelt bruges af
forretningslogikken (ASP.NET Identity-støj som `SecurityStamp`,
`ConcurrencyStamp`, `PhoneNumber`, `LockoutEnd` m.fl. er udeladt):
- Fjernet: `email_verification_token` (findes ikke — emailbekræftelse bruger
  `EmailConfirmed`-flaget + et genereret token, intet gemmes), `created_at`,
  `updated_at`, `is_admin` (ingen af disse findes på `ApplicationUser`).
- Tilføjet: `email_confirmed BOOLEAN`, `name TEXT`, `cvr TEXT?` (flyttet ind
  fra den nu fjernede `Organization`-tabel; `UQ`).

**Task** (9 → 12 felter) — tilføjet 3 felter der findes i `Task.cs` men manglede
i begge gamle diagrammer: `posted_by_name TEXT` (navne-snapshot), `location
VARCHAR(200)`, `time_slot VARCHAR(100)`.

**TaskApplication** (6 → 7 felter) — tilføjet `applicant_name TEXT`
(navne-snapshot, findes i `TaskApplication.cs` men manglede i diagrammet).

**PeerTask** — `currency`-feltets type omdøbt fra `VALUTA` til `ASSET`: det er
samme delte `Asset`-enum (KK/DKK) som bruges i Payments, ikke en separat
valuta med EUR/USD.

**Account** (2 → 5 felter, **tabellen generaliseret**) — gammel model var
`peer_id` som PK+FK (præcis 1 konto pr. Peer). Ny model følger
`Account.cs`/`AccountConfiguration.cs`:
- `id UUID` (egen PK, ikke længere delt med ejeren)
- `owner_user_id UUID?` (FK, nullable — platformskonti har ingen ejer)
- `type ACCOUNT_TYPE` (USER / KARMA_ISSUANCE / ESCROW / EXTERNAL)
- `asset ASSET`
- `created_at TIMESTAMPTZ`

**Transaction** (9 → 10 felter):
- Tilføjet `task_id UUID?` (FK) — `Transaction.cs` har tre nullable
  oprindelser (Task, Contribution, Redemption), diagrammet havde kun to.
- `contributor_id` → `contribution_id` — det peger reelt på `Contribution.Id`,
  ikke en Peer/contributor. (Dette var en åben "antagelse til afklaring" i
  det gamle diagrams note 1003 — nu bekræftet af koden og rettet.)
- `idempotency_key` type rettet fra `UUID` til `TEXT` (det er en streng i koden).
- `redemption_id` beholdt som felt (findes i `Transaction.cs`), men uden
  `FK`-mærkat og uden tegnet relation, da der ingen `Redemption`-tabel er at
  pege på — med en note på diagrammet om det.

**LedgerEntry** (5 → 5 felter, indhold ændret):
- `amount` præcision rettet fra `NUMERIC(20,4)` til `NUMERIC(20,2)`
  (`LedgerEntryConfiguration.cs`: `HasPrecision(20, 2)`).
- `created_at` fjernet (findes ikke på `LedgerEntry.cs`).
- `asset ASSET` tilføjet (kommer fra `Money`-value-objektets `Asset`-kolonne,
  mappet eksplicit i `LedgerEntryConfiguration.cs`). Dette var allerede
  Renés rettelse i `reneupdate.drawio` og er bekræftet korrekt mod koden.

**Reward** (11 → 9 felter):
- Tilføjet `partner_name TEXT` (navne-snapshot, findes i `Reward.cs`).
- `category` (enum) → `category_id UUID` (**FK** til ny `RewardCategory`-tabel).
- `karma_cost BIGINT` → `price_kk INT`.
- `is_active BOOLEAN` + `valid_until DATE?` → `status REWARD_STATUS`
  (enum `ACTIVE`/`WITHDRAWN` i `RewardStatus.cs`).
- Fjernet: `redemption_terms`, `updated_at` (findes ikke i koden).

## Relations-ændringer

- `User --har--> Role` (N:M) — ny, erstatter `User --har--> Profile` og de tre
  `User --er--> Peer/Organization/RewardPartner`-relationer (alle fjernet,
  da subtype-tabellerne er væk).
- `User --ansøger--> TaskApplication` — omdirigeret fra `Peer` til `User`.
- `User --ejer--> Account` (1 : 0..N) — omdøbt fra `Peer --har--> Account`
  (1:1); kardinalitet opdateret til at afspejle at en konto kan eje 0..N
  konti (én pr. Asset) eller slet ingen (platformskonti).
- `User --opretter--> Reward` — omdirigeret fra `RewardPartner` til `User`.
- `RewardCategory --har--> Reward` — ny.
- `Task --udløser--> Transaction` — ny (1:N), for `Transaction.TaskId`.
- `User --bedømmer--> Rating` — ny (1:N), for `Rating.RaterId`; manglede helt
  i begge gamle diagrammer selvom feltet var markeret `FK`.
- Fjernet helt: `Peer --indløser--> Redemption`, `Reward --indløses som-->
  Redemption`, `Redemption --udløser--> Transaction` (al relation til
  `Redemption`, som ikke findes i koden).

## Enum-/typebokse

- `TRANSACTION_TYPE`: udvidet fra 4 til alle 8 værdier i `TransactionType.cs`
  (manglede `ESCROW_HOLD`, `ESCROW_RELEASE`, `ESCROW_REFUND`, `PAYOUT`).
- `ASSET_TYPE` omdøbt til `ASSET` (samme enum bruges nu konsekvent for
  `PeerTask.currency`, `Account.asset`, `Transaction.asset`, `LedgerEntry.asset`).
- `CONTRIBUTRION_STATUS` → rettet stavefejl til `CONTRIBUTION_STATUS`.
- Fjernet: `REWARD_CATEGORY`-boksen (er nu en rigtig tabel, ikke et enum) og
  `REDEMPTION_STATUS`-boksen (ingen `Redemption`).
- Tilføjet: `ACCOUNT_TYPE` (USER/KARMA_ISSUANCE/ESCROW/EXTERNAL) og
  `REWARD_STATUS` (ACTIVE/WITHDRAWN).

## Noter/constraints på diagrammet

- Fjernet to constraint-bokse der ikke længere giver mening uden subtype-
  tabellerne ("en User tilhører præcis 1 subtype", "alle User har præcis 1
  Profile").
- Fjernet et åbent spørgsmål ("bedre naming?") ved den gamle
  Peer–Account-relation — besvaret af den nye Account-model.
- Opdateret "Antagelser til afklaring"-boksen: fjernet den nu bekræftede
  `contributor_id`/`contribution_id`-antagelse, og tilføjet at en Transaction
  altid oprettes med præcis 2 LedgerEntries på én gang (`Transaction.Initiate`),
  og at der nu er tre (ikke to) nullable oprindelser på Transaction, med en
  reel CHECK-constraint i databasen (`num_nonnulls(...) <= 1`).
- Tilføjet note ved `Transaction.redemption_id` om at feltet peger på en
  fremtidig `Redemption`-tabel, der endnu ikke findes i koden.

## Ting der *ikke* er ændret

`OrganizationTask`, `TaskCategory`, `Contribution`, `Rating` matchede allerede
koden og er ladet urørt. Farvekodningen pr. domæne (grøn=Users, blå=Tasks,
gul=Task-interaktioner, rød=Payments, lilla=Rewards) og den oprindelige
Chen-notation (rudeformede relationer) er bevaret uændret.
