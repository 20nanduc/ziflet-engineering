# 04 — Engineering Problem One: Building an Efficient Visitor Read Path

## The engineering problem

The Visitor application has a fundamentally different workload from the Owner application.

Visitors primarily search, filter and read accommodation information. They expect relevant PGs and accurate availability without unnecessary database queries, network requests or oversized responses.

The challenge was not simply to make an API return data quickly.

The read path needed to ensure that:

- Results reflect actual bed availability.
- Currently available PGs appear before upcoming availability.
- PGs without qualifying advertised availability appear after those with vacancies.
- Pagination preserves availability priority.
- Related information is retrieved efficiently.
- Responses remain bounded.
- Concurrent inventory changes do not silently produce inconsistent availability results.

I treated visitor performance as an end-to-end problem involving database access, API design, response size, network communication and data freshness.

The objective was:

**Make every visitor read relevant, bounded and as inexpensive as practical without compromising availability correctness.**

## 4.1 Build public read models around visitor needs

The bed-level inventory model provides the operational source of availability information.

However, the public application should not retrieve the entire operational inventory and calculate everything in the browser.

The database read model needs to transform operational inventory into a bounded discovery response.

I separated public read operations from private Owner operations and designed purpose-specific read models for listings, PG details and location discovery.

The public response uses explicit DTO mappings. Resident information, stay records and private account data are excluded.

This avoids exposing internal database structures and prevents the frontend from making additional requests just to assemble basic listing information.

The Visitor application uses its public read logic directly from its server-side application flow rather than introducing an additional network hop through the private Owner API.

**Decision:** Build public read models around the information required by the Visitor application.

**Trade-off:** Public and private workflows need clear boundaries so that sharing appropriate domain logic does not accidentally expose private data or authorization assumptions.

## 4.2 Vacancy-first ranking before pagination

A central product requirement was to prioritise availability.

The intended order is:

1. Available now.
2. Upcoming availability.
3. No qualifying advertised availability.

The third tier is important to interpret correctly. It is the product's lowest-priority discovery tier. It does not prove that every physical bed in a PG is occupied. For example, an empty bed without a qualifying availability date does not qualify as available now.

A conventional listing approach might retrieve a page of PGs and then sort those results by availability.

That can produce an unsuitable first page because pagination has already excluded other PGs that may have more relevant availability.

I designed the listing read path to select results tier by tier before finalising the page.

The implementation uses four query families:

- Main area, all categories.
- Main area, selected category.
- Local area, all categories.
- Local area, selected category.

Each family has three fixed availability-tier variants.

This produces **12 fixed SQL query variants**.

The listing worker requests the available-now tier first, then upcoming and then the remaining tier, retrieving only the number of additional records needed to fill the page plus one lookahead record.

The default listing limit is 20, with a maximum of 30.

This keeps the visitor-facing ordering aligned with the product's discovery objective.

[VISUAL PLACEHOLDER: Visitor read flow — location and category → available-now ranking → upcoming ranking → remaining ranking → bounded page selection.]

**Decision:** Apply availability ranking before final pagination instead of sorting an already paginated result in application code.

**Goal:** Make the first page more useful to visitors actively looking for accommodation.

**Trade-off:** Availability ranking introduces database work across inventory relationships. Fixed query shapes, location/category filters and result limits help control the operation, but do not guarantee constant database work as inventory grows.

## 4.3 Bounded hydration instead of N+1 requests

After selecting the relevant PGs, the Visitor application still needs information to display them.

A naive implementation could retrieve a PG and then make separate requests for room information, vacancy details, amenities and other related data.

Repeated HTTP requests add communication overhead and can create unnecessary database work.

I designed a bounded hydration approach.

The listing read path selects up to the requested page size plus one lookahead record. It then passes the selected IDs and their expected revisions to a single prepared hydration statement.

The implementation accepts at most 31 selected PGs for this operation, including the lookahead record.

The hydration query derives the information needed for the public listing, including:

- Current and upcoming availability counts.
- The first available room.
- Eligible sharing types.
- Public amenities.
- Selected room and bed summaries.

This avoids requiring an additional HTTP request for each PG.

It also avoids loading complete resident and stay histories when the public listing only needs current operational availability.

There is an important limitation to this design: the number of selected PGs is bounded, but the hydration query aggregates the active rooms and beds belonging to those PGs. Its database work can therefore still grow with their inventory size.

**Decision:** Select a bounded set of PGs and hydrate them through one database statement.

**Goal:** Avoid repeated HTTP requests and unnecessary public data loading.

**Trade-off:** The hydration query is more sophisticated and its workload depends on the inventory within the selected properties.

## 4.4 Consistency during listing hydration

A multi-stage read introduces another problem.

Suppose the ranking query selects a PG because it has an available bed.

Before hydration completes, an Owner fills that bed or changes its advertised availability.

The selected result and hydrated data may now describe different inventory states.

I addressed this by comparing the original selection against the hydrated results.

The worker checks:

- Selected PG IDs.
- PG revisions.
- Availability tiers.
- Upcoming availability dates.
- The lookahead record used to determine whether another page exists.

If the selected and hydrated data do not agree, the operation retries the selection and hydration once.

If the data still changes, the read fails with a snapshot-change error rather than repeatedly retrying without a bound.

The PG detail read also rechecks public visibility and revision information within a database batch before returning the response.

**Decision:** Validate the coherence of selected and hydrated data rather than blindly combining potentially different inventory states.

**Goal:** Avoid presenting a listing based on availability information that changed while the response was being assembled.

**Trade-off:** A consistency retry introduces additional database work under concurrent updates. The retry is bounded to prevent an unpredictable read loop.

## 4.5 Signed keyset pagination

Visitors may browse several pages of PG listings.

Pagination needs to preserve the ordering and filter context across requests.

The architecture uses signed keyset cursors rather than relying on unrestricted offset pagination.

The listing cursor carries the continuation position, including the relevant ranking tier and sort values.

It is signed and validated against the expected discovery context, including:

- Location.
- Category.
- Page limit.
- Property-local date.
- Timezone.
- Cursor expiry.

This prevents an arbitrary or incompatible cursor from being accepted as a valid continuation.

The implementation also validates the cursor tuple and the date and tier values before using them in query selection.

The room-detail read path uses bounded pagination as well, with 15 rooms by default and a maximum of 30.

**Decision:** Use signed, validated keyset pagination with explicit limits.

**Goal:** Keep result navigation controlled and preserve the intended ordering across pages.

**Trade-off:** Cursor pagination introduces more implementation complexity than a simple page number. The client must retain and pass the continuation token correctly.

## 4.6 Database efficiency and controlled query work

The public read architecture follows a consistent principle: retrieve only the information required by the requested operation.

Important design decisions include:

- Prepared SQL for database operations.
- Explicit query and response limits.
- Fixed public ranking query shapes.
- Bounded JSON arrays for selected entity IDs.
- A maximum of 100 bind parameters per SQL statement.
- No full resident or historical stay preload for public discovery.
- No N+1 HTTP request pattern.
- Purpose-specific public read models.

The database migrations define the authoritative indexes, constraints and triggers.

The inspected schema includes indexes relevant to public PG selection, advertised bed lookup and active-stay lookup.

However, the existence of an index does not prove that the query planner selects it for every execution.

Actual SQLite execution plans have not been comprehensively inspected, so I do not claim that every ranking and sorting operation is index-optimised.

I also chose not to introduce a separate database or cache store solely for public discovery at the initial product stage.

The shared D1 architecture keeps the infrastructure footprint small, while making query discipline and workload monitoring more important.

**Decision:** Control query complexity through explicit bounds, prepared statements and purpose-specific read models before introducing additional infrastructure.

**Goal:** Keep database work and infrastructure complexity proportionate to actual usage.

**Trade-off:** A shared database introduces contention and workload-management considerations. Bounded reads improve predictability but do not eliminate database contention or guarantee unlimited scalability.

## 4.7 API design and network communication

Database efficiency is only one part of the performance problem.

The application architecture also affects how many network requests are required to deliver a page.

The Visitor application uses public read logic directly from its server-side application flow rather than making an additional network request to the private Owner API.

The public API is designed around explicit read operations.

The documented public boundary includes:

- GET and HEAD operations.
- Bounded input and cursor validation.
- Explicit public response mapping.
- No resident or private account data in public DTOs.
- Public visibility checks.
- No dependency on private Owner mutation endpoints for anonymous discovery.

This avoids unnecessary application-to-application communication and keeps private operational APIs outside the public visitor boundary.

**Decision:** Separate public read architecture from private Owner mutation architecture.

**Goal:** Reduce unnecessary communication and maintain clear data-exposure boundaries.

**Trade-off:** The public and private applications must preserve consistent domain rules without sharing authorization or data-exposure assumptions indiscriminately.

## 4.8 Freshness versus caching

Availability is mutable information.

A bed can become occupied, an Owner can change its advertised vacancy date, or a PG can become hidden.

Aggressive caching of mutable inventory could allow a visitor to see availability that is no longer accurate.

For that reason, mutable public inventory responses use `no-store` caching.

Hashed static assets use immutable caching because their content is versioned.

| Data type | Caching approach |
|---|---|
| Public mutable inventory | No-store |
| Hashed static assets | Immutable caching |

**Decision:** Prioritise the accuracy of mutable inventory over aggressive caching of vacancy responses.

**Goal:** Avoid presenting stale availability as current.

**Trade-off:** Public inventory reads cannot rely on browser or shared HTTP caching to absorb repeated traffic. Efficient SQL and database capacity therefore remain important.

## 4.9 Cost optimisation as an architectural decision

The visitor read architecture is designed to control several sources of unnecessary work:

1. Database rows and inventory history read.
2. Number of SQL statements.
3. Number of HTTP round trips.
4. Size of response payloads.
5. Unnecessary related-data loading.
6. Additional infrastructure and cache-invalidation complexity.

These decisions are interconnected.

A smaller response is not automatically efficient if it requires many repeated requests.

A single large query is not automatically efficient if it reads unnecessary data.

A cache is not automatically beneficial if its invalidation rules undermine availability correctness.

I therefore approached performance as an end-to-end read-path problem.

The objective was not to optimise one isolated query at the expense of data correctness or operational simplicity.

## 4.10 What the implementation establishes

The current implementation provides:

- Bed-level inventory as the source of availability.
- Purpose-specific public read models.
- Four location/category ranking query families across three availability tiers.
- Availability ranking before page selection.
- Bounded listing hydration for at most 31 selected PGs, including lookahead.
- Revision, availability-tier and date consistency checks.
- A single bounded retry when the listing changes during assembly.
- Signed keyset pagination.
- Bounded PG-detail room pagination.
- Explicit public response mapping.
- Separation between Visitor read logic and private Owner mutation APIs.

The core test suite includes tests for public listing ranking, pagination, visibility, cursor validation and read-model behaviour.

These results provide automated implementation evidence, but they do not establish production latency, throughput or cost savings.

I have not measured production p95 latency, database consumption, percentage performance improvements or capacity under sustained concurrent traffic.

Those require dedicated remote D1 benchmarks and real workload measurements.

## The engineering decision

I chose to optimise the Visitor application around the actual discovery decision.

The database does not simply return PG records. It selects, ranks and hydrates bounded results based on availability and the visitor's selected scope.

The API does not expose internal records or require unnecessary network calls to assemble a page.

Mutable availability data prioritises freshness, and consistency checks account for changes during response assembly.

The result is an architecture designed to make discovery relevant, predictable and economical while preserving data correctness.

**Engineering principle: optimise the complete read path, not just the individual SQL query.**