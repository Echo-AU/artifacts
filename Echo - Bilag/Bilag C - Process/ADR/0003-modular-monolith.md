# The backend is a modular monolith with one schema per module

The backend is still one deployable API, but it is split into modules that follow the areas in CONTEXT.md (Users, Tasks, Payments; Rewards to come), not into technical layers. Each module is one project (`EchoBackend.Modules.<Name>`) holding its own Domain, Application, Infrastructure and Api folders, its own `DbContext`, and its own PostgreSQL schema with its own migrations. Before this, the code was split into Api, Application, Domain and Infrastructure projects that every feature cut across, and a single `EchoDbContext` let any feature read and write any table. We chose modules because several team members build separate features in parallel, and the ledger (ADR 0001, ADR 0002) is exactly the kind of data one module must own and others must not write to directly.

## Consequences

- A module never depends on another module. What several modules need lives in `EchoBackend.Shared` (`Roles`, `Asset`, the signed-in User's id), which stays small and holds no behaviour of its own. The API host is the only project that references every module. Amended by ADR 0004: a module may reference another module's `*.Contracts` project, never the module itself.
- Data that crosses modules is linked by id only. There are no foreign keys between schemas, so the database no longer stops a Task from pointing at a User that does not exist, or a User with Tasks from being deleted. User ids in the Tasks module come from the signed-in User's token, so they exist when written. Deleting Users, when it is built, must be handled by the modules that hold their ids.
- A change that spans two modules cannot be one database transaction through EF. It has to go through the owning module's contract, and if it must be atomic, be designed for that explicitly (e.g. an outbox).
- Each module registers its own services, validation and endpoints (`AddXModule`, `MapXModule`). The host applies every module's migrations at startup.
- Migrations are added per module, e.g. `dotnet ef migrations add <Name> --project EchoBackend.Modules.Tasks --startup-project EchoBackend --context TasksDbContext --output-dir Infrastructure/Persistence/Migrations`.
- The migration history was reset when the modules were introduced, so existing databases had to be wiped.
