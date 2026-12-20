# 08 — Engineering Reflections: Building for Correctness, Performance and Cost

## What building Ziflet taught me

Ziflet started with a real-world accommodation problem: vacant beds represent potential rental income that PG owners are not earning.

Turning that observation into a working product required more than building a listing interface. It required making decisions about the physical inventory model, operational correctness, visitor discovery, offline reliability and infrastructure.

The most valuable lessons came from understanding how one product decision affects several layers of a software system.

## 1. Understand the problem before choosing the technology

The initial interaction with a PG owner helped me recognise that vacancy was an operational and economic concern, not simply a property-discovery problem.

My first product direction was therefore deliberately narrow: connect owner-maintained physical inventory with public accommodation discovery.

Market research also changed my initial assumptions. Existing products already offered bed-level inventory and vacancy management. I could not credibly position those individual capabilities as unique.

Instead, I focused on the combination of a simpler owner workflow, physical inventory management and vacancy-driven discovery.

**What I learned:** Product differentiation should come from a clear understanding of the problem and the choices made to solve it, not from claiming ownership of features that already exist.

## 2. Model the real-world problem at the right level

Choosing bed-level inventory increased domain complexity.

I had to represent PGs, floors, rooms, individual beds, active stays, confirmed departures and advertised availability as related but distinct concepts.

The important insight was that a confirmed departure does not mean checkout has happened, and an advertised availability date does not prove that a bed is physically vacant.

This separation influenced database constraints, mutation rules, public read models and the Owner interface.

**What I learned:** A precise domain model prevents entire categories of downstream correctness problems. Optimisation should build on a trustworthy model, not compensate for an ambiguous one.

## 3. Treat performance as an end-to-end property

The Visitor application taught me to look beyond individual SQL queries.

A discovery request involves filtering, availability ranking, pagination, hydration, response mapping, network communication and freshness.

Optimising one stage while ignoring the others can simply move unnecessary work elsewhere.

I therefore designed bounded public read models, ranking before pagination, signed cursors and controlled hydration.

The key trade-off was to reduce unnecessary reads and network communication without pretending that bounded page selection guarantees fixed database work.

**What I learned:** Performance is an end-to-end property. Database execution, network round trips, response size and data freshness must be designed together and eventually validated with real workload measurements.

## 4. Treat offline operations as a consistency problem

The Owner application taught me that offline support is not simply storing form values and retrying failed HTTP requests.

A request can commit successfully even when its response never reaches the browser.

The client cannot safely assume that a failed network attempt means the business operation failed.

I addressed this with durable local mutations, ordered dependencies, frozen requests, stable mutation identities, server-side receipts and atomic database writes.

However, I also learned to distinguish a designed recovery mechanism from complete validation of every possible failure scenario. The current tests cover client-side frozen-request replay and server-side concurrent duplicate protection separately; a full production response-loss recovery scenario remains to be validated.

**What I learned:** Reliable distributed systems must account for ambiguous outcomes, not just obvious failures.

## 5. Introduce infrastructure only when the problem justifies it

I chose a modular architecture with two production Workers and one shared D1 database.

I avoided distributing every capability into its own microservice or introducing additional infrastructure without a demonstrated need.

This kept the deployment footprint relatively small while allowing distinct public and private application boundaries.

The shared database remains an intentional trade-off. As concurrent public reads and Owner writes increase, contention and workload distribution need to be measured.

**What I learned:** Good architecture is not about adding more components. It is about introducing complexity when a real requirement justifies it.

## 6. Treat cost as a product constraint

Cost influenced several engineering decisions from the beginning.

I looked for opportunities to avoid:
- Unnecessary database reads.
- Repeated HTTP requests.
- Full-history data loading.
- Unbounded response sizes.
- Additional infrastructure dependencies.
- Unnecessary background processing services.

These decisions are intended to make the product economically sustainable as it develops.

But a smaller infrastructure footprint does not automatically prove lower operating costs. Actual database consumption, traffic patterns and operational expenses still need to be measured.

**What I learned:** Cost optimisation should happen at the design stage, but its benefits must eventually be measured rather than assumed.

## 7. Make claims that evidence can support

One of the most important lessons was learning to distinguish:

- What has been implemented.
- What has been tested.
- What has been verified in production.
- What has actually been measured.
- What remains a hypothesis.

The current executed test suites passed 104 tests across three separate runs. Those tests establish specific behaviours, not complete production certification.

Similarly, a live deployment does not prove scalability, and an architectural performance target is not an achieved benchmark.

I deliberately kept production latency, infrastructure savings, scaled workload capacity and market outcomes outside the list of demonstrated results.

**What I learned:** Engineering credibility comes from being able to explain exactly what was implemented, tested, measured and what remains unknown.

## What I would validate next

Ziflet is an early-stage live MVP. There are important engineering and product questions still open.

My next priorities are:

1. Measure remote D1 query cost, latency and contention under representative workloads.
2. Expand browser-level testing for offline persistence, multi-tab coordination and recovery.
3. Validate whether independent PG owners consistently maintain bed-level inventory.
4. Measure whether more accurate vacancy information improves visitor enquiries and reduces vacancy duration.
5. Introduce additional infrastructure only when actual workload evidence justifies it.

These are future validation priorities, not completed capabilities.

## The engineering philosophy behind Ziflet

Building Ziflet reinforced three principles I want to carry into future engineering work.

### Performance is a product feature.

Users should not pay the cost of unnecessary database work, excessive network requests or inefficient data retrieval.

### Cost optimisation is an architectural decision.

Infrastructure choices should be proportionate to actual product needs without compromising correctness or security.

### Reliability is a correctness requirement.

A business operation should not be silently lost, duplicated or applied against an invalid state simply because connectivity failed.

## Closing

Ziflet gave me an opportunity to work through a real product problem, from its initial hypothesis to a deployed software system.

The most valuable engineering work was not choosing a particular framework or cloud provider. It was translating product requirements into domain models, database constraints, API boundaries, efficient read strategies and reliable mutation workflows.

The product is still early in its market journey. Its adoption and business impact remain to be validated.

But the engineering decisions have given me practical experience in product architecture, backend consistency, database and API optimisation, offline reliability and cost-conscious cloud design.

**My takeaway: Build the smallest practical system that solves the real problem, but never compromise correctness just to make the system appear simpler.**