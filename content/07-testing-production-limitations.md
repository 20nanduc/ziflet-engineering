# 07 — Testing, Production and Engineering Evidence

## From architectural decisions to verified behaviour

An architecture is only useful when its important assumptions are tested.

During Ziflet's development, I used layered testing to validate business rules, database operations, API behaviour and application workflows.

The testing approach considered failure scenarios as well as successful operations.

For example:

- What happens when two requests attempt the same mutation?
- Can one PG's identifiers be used to modify another PG?
- Does a stale inventory revision stop an invalid mutation?
- Can a frozen offline request be replayed safely?
- Can commands from one account be sent using another account's session?
- Does the Visitor application expose information belonging to residents or private accounts?

These scenarios influenced the architecture and the tests used to validate it.

## 7.1 Layered testing approach

I organised testing around different engineering boundaries.

### Core and integration tests

These exercise domain rules, database behaviour, backend operations and HTTP boundaries.

Important scenarios include:

- Inventory creation and modification.
- Occupancy and checkout operations.
- Concurrent duplicate mutation requests.
- Mutation receipt uniqueness and replay.
- Stale revision rejection.
- Cross-PG ownership enforcement.
- Authentication and session validation.
- Public location and listing read models.
- Sitemap generation and pagination.
- Cursor validation.
- Public data privacy.

These tests focus on business correctness and important backend failure conditions.

### API-client tests

The API client is a separate transport boundary, so I test request construction independently.

Two current tests validate frozen mutation request construction:

- Bodyless Owner operations omit the request body and Content-Type header.
- Body-bearing Owner operations preserve the original body and Content-Type.

The objective is to ensure that a replayed request retains the semantics of its original operation.

### Component tests

The component suite checks selected user-facing application behaviour.

Examples include Owner vacancy-attention interactions and other application component workflows.

This matters because product correctness is not restricted to backend functions. The interface must also preserve the intended user workflow.

## 7.2 Test execution evidence

I executed three separate test suites against the local repository checkout.

| Test suite | Executed | Passed | Failed |
|---|---:|---:|---:|
| Core unit and integration | 72 | 72 | 0 |
| API-client | 2 | 2 | 0 |
| Component | 30 | 30 | 0 |
| **Total across separate runs** | **104** | **104** | **0** |

The results were obtained through:

- `npm run test:core`
- `npm run test:api-client`
- `npm run test:components`

These were three separate test executions. The total represents their combined test count, not one single combined test invocation.

The core tests use the local SQLite-compatible test infrastructure and produce a Node experimental SQLite warning.

This environment is useful for deterministic domain and integration testing, but it is not equivalent to running the same workload against production Cloudflare D1.

## 7.3 Important reliability tests

Some of the strongest tests validate the failure cases that influenced the architecture.

### Concurrent duplicate mutations

Two concurrent server requests use the same mutation identity and the same underlying operation.

The integration test verifies:

- Both requests receive the same response.
- Only one resident record is created.
- Only one mutation receipt exists.
- Reusing the mutation identity with a different request body is rejected with `IDEMPOTENCY_KEY_REUSED`.

This validates server-side protection against concurrent duplicate business operations.

It does not simulate a committed database transaction followed by deliberate loss of the response.

### Client-side frozen request replay

A queued mutation experiences a simulated transport failure.

The unit test verifies that the next attempt reuses the original frozen request body and expected revision instead of constructing a new mutation.

This tests client-side recovery behaviour and the preservation of mutation identity.

It is separate from the server integration test.

### Stale revision protection

An unrelated inventory change advances the PG revision.

The old queued mutation must fail with a conflict before it is sent.

The dependent draft must not continue as though the earlier mutation succeeded.

### Account isolation

A queue belonging to one account must not be sent using another account's authenticated session.

### Acknowledgement validation

An unexpected mutation acknowledgement must not cause the client to mark the original queued operation as successfully completed.

Together, these tests demonstrate that reliability and consistency were treated as engineering requirements rather than optional enhancements.

## 7.4 Production deployment

Ziflet is deployed as a live early-stage product:

https://ziflet.com

The established production architecture uses separate public and private application Workers and a shared D1 database.

The deployed product provides the Visitor discovery experience and the private Owner and Super Admin application workflows.

However, there is an important distinction between having a live deployment and having a fully validated production workload.

A live deployment demonstrates that the application has been built and released into a real environment.

It does not automatically establish:

- Maximum concurrent visitor capacity.
- Production p95 or p99 latency.
- Maximum Owner write throughput.
- Long-term database cost.
- Behaviour under sustained high-volume traffic.

I treat these as separate operational validation requirements.

## 7.5 Performance validation: what is measured and what remains open

The architecture documentation defines performance targets and a proposed remote workload validation matrix.

The proposed validation covers different PG counts, inventory distributions, request rates and concurrent users.

The intended measurements include:

- Public response latency.
- Write latency.
- Error rate.
- Database rows read and written.
- Platform execution metrics.
- Queueing and concurrency behaviour.

These are design and validation targets, not achieved results.

I did not turn local SQLite timings or small functional test results into claims of production performance.

The next stage of validation is to measure the actual remote D1 workload under representative traffic and record the results.

This distinction matters because a database query that performs well with a small local fixture may behave differently when inventory, concurrency and data distribution increase.

## 7.6 Current product maturity and limitations

Ziflet is an early-stage live MVP.

At the last confirmed product checkpoint, one PG owner was listed.

The main product workflows and engineering architecture exist, but market adoption remains unvalidated.

Important questions remain:

- Will independent PG owners consistently maintain bed-level inventory?
- Will visitors find the availability information useful and accurate?
- Can the product help owners reduce the time beds remain vacant?
- How will shared database workloads behave as visitor and Owner traffic increase?
- What operational improvements will become necessary as the product grows?

These are real product and engineering questions.

I consider it important to distinguish the successful implementation of a product capability from proof of its business impact.

## 7.7 What the evidence demonstrates

The current evidence demonstrates:

- Three implemented user-facing applications.
- A backend with explicit domain and database boundaries.
- Tested inventory and mutation invariants.
- A client-side offline queue and frozen-request replay protocol.
- Server-side mutation identity and duplicate-request protection.
- API transport tests.
- Selected application component tests.
- A deployed early-stage product.

It does not establish scaled marketplace adoption, measured production throughput or a quantified reduction in infrastructure cost.

The engineering work should be evaluated on the decisions implemented and the specific behaviours validated, while remaining performance and product hypotheses continue to be tested.

## Engineering principle

**A successful test is evidence of a specific behaviour, not proof of every possible operating condition.**

I wanted Ziflet's architecture and reliability claims to be backed by executable tests while keeping unmeasured performance and market outcomes explicit.