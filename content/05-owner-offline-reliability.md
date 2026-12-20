# 05 — Engineering Problem Two: Building Reliable Owner Operations Under Unreliable Connectivity

## The engineering problem

The Owner application manages physical PG inventory and vacancy operations.

Unlike the Visitor application, which is primarily read-heavy, Owner operations are write-sensitive.

An owner may update occupancy, check out a resident, modify a bed's availability or manage an upcoming vacancy while using a mobile device with unreliable network connectivity.

An online-only application creates several problems:

- A user may lose a change when a request cannot reach the server.
- A request may reach the server, but its response may never reach the browser.
- Retrying without a stable mutation identity may duplicate a business operation.
- Multiple queued changes may depend on earlier changes.
- Two browser tabs may attempt to process the same pending work.
- The server's inventory may change while the client is offline.

I wanted the Owner experience to remain useful when connectivity is interrupted without sacrificing the correctness of the underlying inventory.

The engineering objective became:

**Preserve owner changes locally, synchronise them safely when connectivity returns, and prevent ambiguous network outcomes from becoming duplicate business operations.**

## 5.1 An installable PWA with durable local persistence

I chose a React-based Progressive Web App for the Owner application.

The PWA provides an installable, browser-based application experience without requiring a separately developed native mobile application for the initial product.

However, installability alone does not provide reliable offline operations.

For that, I needed a durable local mutation mechanism.

I chose IndexedDB as the browser-side persistence layer.

Pending mutations are stored locally so network availability does not have to determine whether an owner can initiate an operation.

Each queued mutation is scoped to an owner account and PG.

The queue retains:
- Mutation identity.
- Account and PG identity.
- Operation and request parameters.
- Mutation body.
- Base revision.
- Predecessor relationship.
- Processing state.
- Frozen request details when ready to synchronise.

The repository uses IndexedDB transactions for queue operations, including enqueueing, freezing, acknowledgement and state changes.

It also enforces a capacity limit of 1,000 pending mutations per account and PG combination.

**Decision:** Use an IndexedDB mutation queue instead of keeping offline changes only in React component state or memory.

**Goal:** Preserve pending owner operations across page reloads and network interruption.

**Trade-off:** Local persistence introduces lifecycle complexity. The application must manage account isolation, storage failures, stale sessions, queue capacity and recovery.

[VISUAL PLACEHOLDER: Owner PWA showing a mutation being stored locally before network synchronisation.]

## 5.2 Ordered mutations and predecessor dependencies

Not every Owner operation is independent.

A later operation may depend on an earlier operation having completed successfully.

For example, an inventory change may depend on a previous operation having created or updated the relevant entity.

I modelled this dependency using a predecessor relationship.

Each queued mutation can reference the preceding mutation in the same account and PG queue.

The queue processor handles the queue head first. A dependent draft cannot be frozen and sent until its predecessor has been acknowledged.

This preserves the logical order of changes.

Consider an illustrative sequence:

| Mutation | Dependency |
|---|---|
| Mutation A | None |
| Mutation B | A must be acknowledged |
| Mutation C | B must be acknowledged |

If A is rejected because the underlying inventory has changed, B and C must not proceed as though A succeeded.

**Decision:** Use ordered mutation chains instead of sending every queued request independently.

**Goal:** Preserve business-operation ordering and prevent dependent changes from using an invalid state.

**Trade-off:** A conflict in an earlier mutation can block subsequent work. This is intentional because silently advancing the queue could produce an incorrect inventory state.

## 5.3 Freeze the request before its first network attempt

One of the most important decisions was to freeze a mutation before sending it.

A draft mutation contains the owner's intended operation, but its final request must be associated with a known revision.

The queue processor determines the revision frontier from the original base revision or the acknowledged predecessor.

Before freezing a new request, it checks the current server revision against the expected frontier.

The frozen request contains:

- Canonicalised request body.
- Expected PG revision.
- Stable mutation ID.

The mutation ID is derived from the original queue item identity.

Once frozen, the request is replayed with the same body, mutation ID and expected revision.

The processor deliberately replays an already frozen request before reading a newer PG revision.

This avoids silently modifying the meaning of an operation during retry.

**Decision:** Freeze the request once and preserve its identity and revision across subsequent attempts.

**Goal:** Make retries deterministic and prevent an ambiguous network outcome from producing a different mutation.

**Trade-off:** A frozen request cannot be casually rebased onto a newer revision. If the underlying inventory changed, the correct response is conflict handling rather than silently modifying the pending request.

## 5.4 The ambiguous network outcome

Consider a common distributed-systems scenario.

An Owner updates a bed's vacancy status.

1. The browser prepares the mutation.
2. The server receives and processes it.
3. The database commits the business change.
4. The network fails before the acknowledgement reaches the browser.
5. The browser cannot determine whether the operation succeeded.

A naive retry might send the operation as a completely new request.

That could duplicate the business effect.

I designed stable mutation identities on the client and durable mutation receipts on the server to address this scenario.

The client replays the frozen request using the same mutation ID.

The server's receipt lookup can recognise an already accepted mutation and return its previously stored response instead of repeating the business operation.

This is the foundation of safe replay.

[VISUAL PLACEHOLDER: Timeline showing a server commit, acknowledgement loss, client retry with the same mutation ID and stored receipt recovery.]

Importantly, this describes the designed recovery path. The current test evidence does not establish a complete end-to-end production scenario involving a committed Cloudflare D1 mutation followed by deliberate loss of its response.

## 5.5 Server-side idempotency and durable receipts

Client-side replay is only one half of the solution.

The server must independently recognise repeated mutations.

I implemented mutation receipts with a composite identity:

**Owner account + PG + Mutation ID**

The server also calculates a SHA-256 fingerprint from canonical request details:

- Owner account ID.
- PG ID.
- HTTP method.
- Request path.
- Request body.
- Expected revision.

The resulting behaviour is deliberate.

### Same mutation identity, same request

The server returns the previously stored response.

### Same mutation identity, different request

The server rejects the operation with `IDEMPOTENCY_KEY_REUSED`.

This prevents an old mutation identity from being used to represent a different business change.

A useful distinction is that a request ID identifies an individual HTTP attempt, whereas the mutation ID identifies the logical business operation.

A retry can have a different request ID while retaining the same mutation identity.

**Decision:** Maintain durable server-side mutation receipts rather than trusting clients to avoid duplicate requests.

**Goal:** Make replay safe when network outcomes are ambiguous.

**Trade-off:** Receipts consume database storage. Ziflet retains them without a time-based deletion policy because an old frozen mutation may still be replayed. This protects replay correctness but requires attention to long-term storage growth.

## 5.6 Atomic database writes

A mutation receipt must not become disconnected from its underlying business change.

I designed the server mutation path to execute the following operations within one atomic D1 batch:

1. Validate the current Owner session through the database guard.
2. Insert the mutation receipt.
3. Execute the planned business database operations.
4. Record the audit event.

The database schema adds further protections:

- Receipt uniqueness per account, PG and mutation ID.
- Foreign-key relationships to the Owner account and PG.
- Expected revision constraints.
- Ownership, active-account and revision validation through database triggers.
- Revision advancement when a new receipt is inserted.
- Immutable receipt records.
- No deletion of retained receipts.

If a business operation fails, the atomic batch is intended to roll back rather than leaving a successful receipt alongside a partially applied inventory change.

The implementation also performs receipt recovery after an ambiguous database or preflight failure. It checks the primary database for an existing receipt before deciding whether the operation failed or was already committed.

**Decision:** Keep the mutation receipt, business operations and audit recording within one atomic database batch.

**Goal:** Maintain consistency between the recorded mutation outcome and the actual inventory change.

**Trade-off:** Atomic writes require careful planning of every database operation. Mutation plans must remain bounded to avoid unnecessary database contention.

## 5.7 Coordination across browser tabs

Offline queues introduce another concurrency problem.

An owner may open the PWA in two browser tabs. Both tabs could attempt to synchronise the same PG's queue.

I implemented browser-level and persistent coordination mechanisms.

### Browser Web Locks API

When available, the browser lock is requested for the account and PG combination using non-waiting acquisition.

A competing processing attempt does not wait unnecessarily or start another processor for the same lock.

### IndexedDB lease coordination

The implementation also provides an IndexedDB lease mechanism for coordination.

The lease contains:
- Account and PG-scoped key.
- Unique holder identity.
- Expiry timestamp.

The lease is initially set to expire after 60 seconds and is renewed periodically through a heartbeat every 20 seconds.

Before protected queue operations, the repository verifies that the current processor still owns a valid lease.

If lease ownership is lost, an AbortController is used to cancel the active processing operation.

**Decision:** Use Web Locks where supported and an IndexedDB lease coordination path rather than relying on an in-memory flag.

**Goal:** Coordinate local synchronisation attempts and protect queue state across browser tabs.

**Trade-off:** Browser lifecycle and storage coordination become more complex. Lease expiry, heartbeat failures and abrupt tab termination must be handled safely.

The implementation is inspected, but comprehensive multi-tab browser lifecycle testing has not been established.

## 5.8 Retry, recovery and conflict handling

Not every failed request should be treated the same way.

I separated transient failures from business conflicts and blocked operations.

| Failure category | Behaviour |
|---|---|
| Network errors | Retry |
| HTTP 408 | Retry |
| HTTP 429 | Retry |
| HTTP 5xx | Retry |
| HTTP 401, 403 or 404 | Block |
| HTTP 409 | Conflict |
| Other non-retryable HTTP 4xx | Conflict |

The Owner retry coordinator uses bounded delays:

**2 seconds → 5 seconds → 15 seconds → 30 seconds**

After reaching the maximum delay, subsequent retries use the final 30-second interval while the retry conditions remain satisfied.

The coordinator responds to:
- New queue entries.
- Browser reconnection.
- Application foreground visibility.
- Manual retry actions.

Synchronisation is eligible to run when the Owner session is active, the browser is online and the document is visible.

I deliberately did not rely on continuous background processing while the application is closed.

This keeps the architecture simpler while preserving foreground and reconnection-driven recovery.

**Decision:** Use bounded retry and explicit conflict states rather than retrying every error indefinitely.

**Goal:** Recover from temporary network failures without repeatedly submitting operations that require user intervention.

**Trade-off:** Some pending changes remain blocked until their cause is resolved. This is preferable to silently discarding them or applying them against the wrong inventory state.

## 5.9 Validating acknowledgements

A successful network response should not automatically mean the queued mutation has completed.

I added acknowledgement validation.

The client verifies that:
- The returned mutation ID matches the original queued mutation.
- The returned PG ID matches the intended PG.
- The new revision equals the expected revision plus one.

Only after validation does the queue mark the mutation as acknowledged.

The repository records the acknowledged revision and returned entity IDs.

Once the relevant queue entries are fully acknowledged, completed records can be removed.

This closes the loop between the original local action and its confirmed server-side result.

**Decision:** Treat acknowledgement as a validated protocol response, not merely an HTTP success.

**Goal:** Prevent an unexpected or mismatched response from causing the client to believe an inventory change completed successfully.

## 5.10 Testing the reliability model

I validated important parts of the queue and mutation protocol through unit, integration and component tests.

The current checkout's test execution passed:

| Test suite | Passed |
|---|---:|
| Core unit and integration tests | 72 |
| API-client tests | 2 |
| Component tests | 30 |
| **Total across three separate suite runs** | **104** |

Specific scenarios covered include:

- Sequential queue drafts advancing through acknowledged revisions.
- A simulated transport failure followed by replay of the exact frozen request.
- A revision conflict stopping a mutation before it is sent and blocking dependent drafts.
- Account mismatch preventing queued commands from being sent.
- Invalid acknowledgements leaving mutations frozen.
- Concurrent server requests sharing the same mutation identity.
- Duplicate requests producing the same response and only one resident and mutation receipt.
- Reusing the same mutation identity with a changed payload being rejected.
- Selected Owner queue and vacancy-attention component and read-model cases.

The lost-response unit test simulates a transport failure and verifies client-side frozen-request replay. The server integration test separately verifies concurrent duplicate-request handling and mutation receipt uniqueness.

Neither test establishes a complete end-to-end scenario in which a production database commits a mutation, its response is deliberately dropped, and the real browser subsequently recovers the stored response.

The tests use the current local SQLite-compatible test environment. They do not establish complete production certification, Cloudflare D1 concurrency behaviour or comprehensive multi-tab browser lifecycle correctness.

## 5.11 The engineering trade-offs

The offline design added real complexity.

| Engineering choice | Benefit | Trade-off |
|---|---|---|
| IndexedDB queue | Durable local mutations | Browser storage lifecycle complexity |
| Ordered dependencies | Correct operation ordering | Earlier conflicts block later mutations |
| Frozen requests | Stable retry semantics | Cannot silently rebase stale work |
| Mutation receipts | Safe duplicate replay | Permanent storage growth |
| Web Locks and lease coordination | Multi-tab coordination | Coordination and lease recovery logic |
| Bounded retry | Controlled recovery | Foreground-driven progress |
| Atomic batch writes | Consistent mutations and audit | Requires bounded, carefully planned transactions |

I deliberately accepted this complexity because Owner inventory is operational data.

Losing or duplicating an owner action is not just a technical inconvenience; it can result in incorrect vacancy information.

## The engineering decision

The Owner application was designed around a simple requirement:

**A network failure must not automatically become a lost or duplicated inventory operation.**

That requirement influenced the PWA architecture, local data persistence, queue protocol, mutation identity, database transaction design and recovery workflow.

Rather than solving offline support through retries alone, I treated it as a distributed-state and consistency problem.

The result is an offline-tolerant Owner workflow designed around durable mutations, controlled sequencing, server-side idempotency and validated acknowledgement.

**Engineering principle: assume network outcomes can be ambiguous, preserve the identity of every logical mutation and make recovery safe by design.**