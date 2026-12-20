# 06 — Architecture: Balancing Performance, Cost and Security

## The architectural challenge

Ziflet has three user-facing applications with different responsibilities.

The Visitor application is read-heavy. It discovers relevant PGs, ranks availability and returns public information.

The Owner application is write-sensitive. It manages physical inventory, occupancy and vacancy operations, including offline mutations.

The Super Admin application manages platform-level operations such as owners, PGs, locations and configuration.

I needed an architecture that could support these different workloads and access requirements without introducing unnecessary infrastructure or coupling unrelated application responsibilities.

My architectural objective was:

**Build clear application, data and security boundaries while keeping infrastructure and operational complexity proportionate to the product's needs.**

## 6.1 The overall architecture

I chose a modular monolith with two production Workers sharing one Cloudflare D1 database.

The production architecture consists of:

| Component | Technology | Responsibility |
|---|---|---|
| Visitor application | Next.js / OpenNext | Public accommodation discovery |
| Owner application | React / Vite PWA | Inventory and vacancy operations |
| Super Admin application | React / Vite | Platform administration |
| Public execution | Cloudflare Worker | Visitor server-side application |
| Private backend | Hono / Cloudflare Worker | Owner and Super Admin API operations |
| Database | Cloudflare D1 | Shared relational data store |

The applications use shared packages for domain logic, contracts, database access, API clients and core utilities.

There are three user-facing applications, but only two production Worker deployments.

This is deliberately smaller than a conventional microservice architecture.

[VISUAL PLACEHOLDER: Overall architecture showing three frontend applications, the public Visitor Worker, the private Hono Worker and one shared D1 database. Distinguish public and private trust boundaries.]

## 6.2 Why a modular monolith?

The initial product did not require every business capability to be deployed as an independently operated service.

Inventory, occupancy and vacancy transitions are closely related. They share a domain model and need consistent database operations.

Splitting these capabilities into separate services would introduce additional responsibilities:

- Network communication between services.
- Service-to-service authentication.
- Distributed failure handling.
- Additional deployment pipelines.
- Cross-service consistency problems.
- More configuration and operational monitoring.

I therefore chose a modular architecture with explicit boundaries inside the application rather than distributing related business logic prematurely.

The design separates application responsibilities without requiring a separate service for every domain capability.

**Decision:** Use a modular monolith with explicit module boundaries.

**Goal:** Preserve maintainability and domain separation without unnecessary service distribution.

**Trade-off:** Shared deployment and database constraints remain. Future service separation should be driven by demonstrated workload, ownership or organisational requirements.

## 6.3 Dependency direction and shared packages

I organised the code around explicit responsibilities.

| Layer | Responsibility |
|---|---|
| Applications | User interfaces and application-specific workflows |
| API clients | Typed HTTP communication and error handling |
| Contracts | Request validation, DTOs and generated API types |
| Domain | Business rules and mutation planning |
| Database | Prepared SQL, D1 access and schema ownership |
| Core | Shared invariants, date rules, normalisation and queue protocol |
| Infrastructure | Worker configuration, migrations and deployment procedures |

The dependency direction is deliberate.

Frontend applications depend on the appropriate API clients, contracts and UI packages.

Backend controllers delegate to domain services.

Domain logic uses the database abstraction and shared core rules.

Core domain rules do not depend on React, Next.js, Hono or infrastructure-specific frameworks.

This keeps business behaviour separate from the frameworks used to deliver it.

**Decision:** Use shared packages with explicit dependency direction.

**Goal:** Keep business rules consistent and testable across applications.

**Trade-off:** A modular structure requires discipline. Responsibilities must remain clear rather than allowing shared packages to become collections of unrelated utilities.

## 6.4 Two Workers with separate responsibilities

The Visitor and private application workloads have different trust boundaries.

Visitor discovery is publicly accessible and must expose only explicitly permitted information.

Owner operations require authenticated access.

Super Admin operations use a separate authentication and authorization model.

I separated these execution paths into two Workers.

### Public Visitor Worker

The Next.js application runs through OpenNext on Cloudflare.

Its server-side execution path uses public read logic directly rather than making another network request to the private Owner API.

This avoids adding an unnecessary application-to-application network hop to anonymous discovery.

### Private Hono Worker

The private Hono backend handles Owner and Super Admin API operations.

The Owner and Admin interfaces have separate responsibilities and authentication requirements, even though their backend operations are served through the same private Worker.

The Super Admin access boundary uses Cloudflare Access rather than relying on Owner credentials.

**Decision:** Separate public and private execution boundaries while keeping related private backend operations within one Worker.

**Goal:** Reduce unnecessary network communication and prevent private mutation APIs from becoming part of the anonymous discovery path.

**Trade-off:** Both execution paths depend on the same underlying database, so their workloads still require coordinated capacity planning.

## 6.5 Why one shared D1 database?

Both production Workers use the same Cloudflare D1 database.

This avoids introducing separate data stores for public discovery and private inventory management.

There is one authoritative inventory and occupancy model from which the public discovery read models are derived.

The database remains responsible for important relationships and invariants.

Owner mutations use atomic D1 batch operations to keep mutation receipts, business changes and audit events within the same consistency boundary.

The architecture also uses versioned SQL migrations as the authoritative schema definition.

Prepared SQL is used for runtime database operations.

I chose not to introduce a separate revision table. PG revision management is integrated into the existing mutation receipt and database-trigger mechanism.

**Decision:** Use one shared relational database with separate public and private data access paths.

**Goal:** Avoid unnecessary data duplication and infrastructure while maintaining a consistent source of inventory information.

**Trade-off:** Public reads and private writes share database capacity. D1 contention and workload limits therefore remain important considerations as usage grows.

## 6.6 Cost optimisation through fewer moving parts

Cost optimisation influenced the architecture from the beginning.

I wanted to avoid introducing infrastructure simply because a particular feature could be implemented with another service.

The initial design uses:

- Two production Workers.
- One shared D1 database.
- A modular backend instead of multiple independent services.
- IndexedDB for the Owner's local durable mutation queue.
- Browser-local coordination instead of a separate distributed lock service.
- Direct public read execution rather than an additional private API network hop.
- No separate cache database for mutable inventory.

These decisions limit the number of independently operated components.

They also reduce the number of places where authentication, data consistency, deployment and monitoring need to be managed.

However, fewer services do not automatically mean lower total operating costs.

Database execution, storage, requests, traffic patterns and operational usage still need to be measured.

**Decision:** Prefer a proportionate infrastructure footprint and controlled application work over adding services before the product requires them.

**Goal:** Keep early product economics sustainable without unnecessarily limiting engineering quality.

**Trade-off:** A shared database can become a contention point as public reads and private mutations increase. Query efficiency and workload monitoring remain essential.

## 6.7 Security through explicit trust boundaries

Security is treated as an architectural requirement rather than a frontend-only responsibility.

The system has different access models for Visitor, Owner and Super Admin.

### Visitor boundary

Visitor discovery is anonymous and read-only.

The public execution path exposes explicitly permitted information through public DTOs.

Resident details, stay records and private account information are not included in public responses.

Mutable public inventory responses use no-store caching.

### Owner boundary

Owner operations require an authenticated session.

Mutations validate request requirements, verify permissions and confirm that nested inventory identifiers belong to the selected PG.

Ownership and revision conditions are checked again at the database operation boundary.

The browser's local state is not considered proof of server authorization.

### Super Admin boundary

Super Admin access uses Cloudflare Access and a separate identity and authorization mechanism.

Admin access is not delegated to Owner credentials.

### Database boundary

Database constraints, triggers and domain invariants provide additional enforcement.

Client-supplied entity identifiers are never treated as proof of ownership.

The application and database layers work together to prevent unauthorized or inconsistent inventory mutations.

[VISUAL PLACEHOLDER: Security boundary diagram showing anonymous Visitor access, authenticated Owner access, Cloudflare Access-protected Admin access and the shared database.]

**Decision:** Enforce trust boundaries across applications, backend operations, domain rules and database writes.

**Goal:** Prevent accidental exposure of private information and unauthorized inventory mutations.

**Trade-off:** Multiple access boundaries require deliberate authentication, authorization and integration testing.

## 6.8 Architecture trade-offs

The architecture combines different strategies for different workloads.

| Concern | Architectural choice | Trade-off |
|---|---|---|
| Visitor workload | Public read models and bounded SQL | More deliberate query design |
| Owner workload | Durable local mutation queue | Browser persistence complexity |
| Public/private separation | Two Worker execution paths | Shared database remains a common dependency |
| Database consistency | Atomic batches and revision checks | Mutation plans must be carefully bounded |
| Infrastructure | Modular monolith and two Workers | Shared deployment and database constraints |
| Mutable data freshness | No-store responses | Less HTTP cache reuse |
| Browser coordination | Web Locks and IndexedDB lease | Browser lifecycle complexity |

The objective was not to minimise every technical component regardless of consequences.

It was to avoid unnecessary infrastructure while investing in the data modelling, security and correctness mechanisms that the product actually needs.

## 6.9 What the architecture has not yet proven

Architecture choices are not performance measurements.

The current implementation and automated tests demonstrate meaningful functional and consistency behaviour, but they do not establish:

- Maximum concurrent visitor capacity.
- Maximum concurrent Owner mutation throughput.
- Production p95 or p99 query latency under representative load.
- A percentage reduction in infrastructure cost.
- Unlimited scalability through the shared database.

These require controlled remote workload tests and measured production usage.

A shared D1 database is an intentional early-stage trade-off, not a claim that all workload growth will be handled without architectural change.

## The architectural decision

I chose a small cloud-native deployment with explicit application boundaries, a modular backend and a shared relational database.

I avoided introducing microservices, separate cache stores and dedicated background infrastructure without a demonstrated need.

The resulting architecture is designed to support two distinct engineering requirements:

- Efficient, fresh and bounded Visitor discovery.
- Reliable and consistent Owner inventory operations.

The infrastructure is deliberately small, but the data model and correctness mechanisms are not simplistic.

**Engineering principle: keep infrastructure proportionate, domain boundaries explicit and correctness inside the system rather than relying on operational complexity to compensate for weak design.**