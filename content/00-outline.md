# Ziflet Engineering Case Study — Master Outline and Evidence Register

## 1. Working title

# What If PG Discovery Started With Vacancy, Not Listings?

### The engineering decisions behind Ziflet

A product and engineering case study about connecting owner-maintained bed-level inventory with vacancy-aware accommodation discovery, offline reliability and cost-conscious architecture.

## 2. Purpose

Showcase engineering judgement to technical recruiters, engineering managers and senior engineers.

The case study must demonstrate:

- Understanding a real-world business problem.
- Challenging existing product assumptions through market research.
- Making deliberate product and architectural decisions.
- Optimising database operations and API read paths.
- Designing reliable offline workflows.
- Balancing performance, correctness, security and infrastructure cost.
- Understanding engineering trade-offs and limitations.
- Distinguishing implementation evidence from measured outcomes.

This is an engineering case study, not a technology-stack showcase or startup promotional page.

## 3. Product origin

The product hypothesis originated from a real interaction with a PG owner.

Core observation:

An unoccupied bed represents potential rental income that the owner is not earning while it remains vacant.

Problems identified:

- Owners need to maintain physical inventory.
- Vacancy information needs to remain accurate.
- Delayed discovery can extend unoccupied periods.
- Visitors need relevant information about current and upcoming availability.

Important qualification:

This is a qualitative problem observed through owner interaction. Do not invent financial losses or claim validated market-wide demand.

## 4. Market hypothesis

Central question:

Can PG discovery be organised around owner-maintained vacancy information instead of treating a PG primarily as a static property listing?

Market approaches reviewed:

- General property-listing marketplaces.
- PG discovery platforms with owner-side management.
- Bed-level listing and enquiry platforms.
- Discovery platforms connected to operational PG software.
- Booking-led accommodation marketplaces.

Product decision:

Focus on vacancy management and discovery rather than building a complete booking or accommodation ERP platform.

Do not claim Ziflet invented bed-level inventory or live vacancy management.

Competitor research uses vendor-published product descriptions reviewed on 20 December 2026. These are not independent technical audits. Do not claim that competitors lack capabilities unless supported by specific evidence.

## 5. Central product decision

**Make vacancy management the foundation and accommodation discovery the distribution channel.**

Initial scope:

- PG, floor, room and bed inventory.
- Occupancy and vacancy lifecycle.
- Current and upcoming availability.
- Owner-controlled vacancy management.
- Visitor location and category-based discovery.
- Direct contact with PG owners.

Out of initial scope:

- Visitor booking.
- Payment integration.
- Listing photos.
- Reviews and ratings.
- Full property-management ERP functionality.

## 6. Two core engineering problems

### Problem A — Visitor performance

Workload: read-heavy.

Objectives:

- Accurate availability.
- Relevant vacancy-first discovery.
- Bounded result selection and hydration.
- Efficient database and API operations.
- Fewer unnecessary network round trips.
- Fresh inventory information.
- Cost-conscious reads.

Verified implementation details:

- Bed-level availability drives public ranking.
- Four location/category query families with three availability tiers each.
- Twelve fixed SQL ranking variants.
- Availability ranking before pagination.
- Signed, validated keyset cursors.
- Listing limit of 20 by default, maximum 30.
- One hydration statement for at most 31 selected PGs, including the lookahead record.
- Revision, availability-tier and date comparisons.
- One bounded retry when listing data changes during assembly.
- Public detail visibility and revision rechecks.
- Room pagination defaults to 15 and is capped at 30.
- Explicit public DTO mapping.
- No N+1 HTTP request pattern in the inspected public read path.
- Mutable public inventory uses no-store caching.
- Visitor server-side execution uses public read logic directly rather than an additional private Owner API network hop.

Database evidence:

- Actual ranking and hydration SQL inspected.
- Relevant migration indexes and bed/stay constraints inspected.
- Inventory and vacancy mutation rules inspected.
- Public and private read-model boundaries inspected.

Limitations:

- Actual SQLite execution-plan selection has not been comprehensively verified.
- Index existence does not prove index utilisation.
- Production latency, throughput and query cost have not been measured.
- Bounded page selection does not mean fixed database work independent of inventory size.
- The lowest availability tier means no qualifying advertised availability, not proof that every physical bed is occupied.

### Problem B — Owner reliability

Workload: write-sensitive.

Objectives:

- Preserve owner changes during connectivity failures.
- Maintain mutation ordering.
- Prevent duplicate business effects.
- Detect stale revisions.
- Coordinate browser-local queue processing.
- Recover safely from ambiguous network outcomes.

Verified implementation details:

- React/Vite Owner PWA.
- Durable IndexedDB mutation queue.
- Account- and PG-scoped pending operations.
- Maximum 1,000 pending mutations per account and PG.
- Ordered mutations with predecessor dependencies.
- Frozen request bodies and stable mutation identities.
- Expected revision checks.
- Web Locks where supported, with IndexedDB lease coordination.
- Lease expiry and heartbeat.
- Retry delays of 2, 5, 15 and 30 seconds, continuing at 30-second intervals while eligible.
- Foreground, reconnection and manual retry triggers.
- Retry classification and conflict handling.
- Server-side SHA-256 request fingerprint.
- Mutation receipts identified by Owner account, PG and mutation ID.
- Same identity and same request returns the stored result.
- Same identity with a different request is rejected.
- Atomic receipt, business-operation and audit batch.
- Receipt immutability and deliberate retention.
- Acknowledgement validation against mutation identity, PG identity and expected revision.

Testing qualifications:

- A client unit test simulates a transport failure and verifies replay of the exact frozen request.
- A server integration test verifies concurrent duplicate requests return the same result with only one resident and one receipt.
- These are separate tests.
- A complete end-to-end production post-commit response-loss scenario has not been established.
- Comprehensive multi-tab browser lifecycle validation has not been established.
- The application does not promise continuous background synchronisation when closed.

## 7. Overall architecture

Production application architecture:

| Component | Technology | Responsibility |
|---|---|---|
| Visitor | Next.js / OpenNext | Public discovery |
| Owner | React / Vite PWA | Inventory and vacancy operations |
| Super Admin | React / Vite | Platform administration |
| Public execution | Cloudflare Worker | Visitor server-side application |
| Private backend | Hono / Cloudflare Worker | Owner and Super Admin operations |
| Database | Cloudflare D1 | Shared relational data |

Architecture principles:

- Two production Workers sharing one D1 database.
- Modular monolith rather than premature microservices.
- Shared domain, contracts, core and database packages.
- Explicit application and dependency boundaries.
- Prepared SQL and versioned migrations.
- Atomic mutation operations.
- Separate public and private security boundaries.
- Cloudflare Access for Super Admin access.
- No unnecessary separate cache database for mutable inventory.

Important trade-offs:

- Shared database capacity creates a possible contention point.
- Infrastructure simplicity does not establish lower measured cost.
- Additional services should be justified by observed workload or organisational needs.

## 8. Test execution evidence

Three separate test suites were executed against the local repository checkout.

| Suite | Passed | Failed |
|---|---:|---:|
| Core unit and integration | 72 | 0 |
| API-client | 2 | 0 |
| Component | 30 | 0 |
| **Combined across three runs** | **104** | **0** |

Commands:

- `npm run test:core`
- `npm run test:api-client`
- `npm run test:components`

Testing qualifications:

- These are three separate executions, not one combined test invocation.
- The core suite uses local SQLite-compatible test infrastructure.
- Node experimental SQLite warnings were observed.
- These results do not constitute complete production certification or remote load testing.

## 9. Production and product maturity

Ziflet is an early-stage live MVP.

Production Visitor URL:

https://ziflet.com

The established deployment architecture uses two Workers and one shared D1 database.

At the last confirmed traction checkpoint used for this case study, one PG owner was listed. Reconfirm this figure before publication or omit it.

Do not imply scaled marketplace adoption or proven market demand.

Unvalidated outcomes:

- Whether independent owners consistently maintain bed-level inventory.
- Whether visitors find vacancy-aware discovery useful.
- Whether accurate availability improves enquiries.
- Whether the product reduces vacancy duration.
- How the system performs under sustained concurrent workloads.
- Actual monthly operating cost at meaningful usage levels.

## 10. Evidence and publication rules

Every technical claim must be classified as:

- **Implemented:** Present in the application or architecture.
- **Tested:** Supported by an executed automated test.
- **Production verified:** Confirmed in an actual deployed environment.
- **Measured:** Supported by recorded quantitative observations.
- **Planned / not validated:** Intended future work or an unverified hypothesis.

Never:

- Invent latency or cost improvements.
- Claim unverified customer outcomes.
- Claim first-mover or unique capabilities without evidence.
- Treat a test plan as a passing test.
- Present design targets as achieved results.
- Treat a local test as proof of production workload behaviour.
- Claim exactly-once network delivery.
- Claim continuous offline synchronisation while the application is closed.
- Expose private application source or operational secrets.

## 11. Visual assets required

1. Product problem illustration showing physical vacancy and its discovery workflow.
2. Neutral market approach comparison, supported by dated public sources.
3. Bed-level inventory hierarchy.
4. Vacancy lifecycle diagram.
5. Overall system architecture.
6. Visitor read-path architecture.
7. Owner offline mutation lifecycle.
8. Genuine Visitor application screenshots.
9. Genuine Owner application screenshots.

Visual rules:

- Use accurate diagrams rather than decorative technology illustrations.
- Use genuine, current application screenshots.
- Never present mock screenshots as actual product screens.
- Sanitise personal information and operational details.
- Do not expose credentials, secrets, resident identities or private records.
- Avoid unsupported competitor feature comparisons.

## 12. Publishing architecture

Private application repository:

`20nanduc/ziflet`

Public showcase repository:

`20nanduc/ziflet-case-study`

Local content workspace:

`linkedin-features`

Expected public page:

https://20nanduc.github.io/ziflet-case-study/

The public repository will contain only approved narrative, static website assets, sanitised diagrams and screenshots.

The application repository must remain private.

Do not create, publish or deploy the public repository without explicit approval.

## 13. Development workflow

1. Complete and approve each content chapter.
2. Preserve approved narrative and correct factual discrepancies.
3. Consolidate the chapters into one recruiter-friendly narrative.
4. Create accurate diagrams and collect genuine product screenshots.
5. Assemble the material into one responsive static HTML/CSS page.
6. Review the rendered page on desktop and mobile.
7. Check accessibility, links, metadata and asset loading.
8. Red-team all public files for factual accuracy and privacy.
9. Obtain explicit publication approval.
10. Publish the showcase and add its link to LinkedIn Featured.

## 14. Definition of success

A recruiter should understand the product and engineering direction within 90 seconds.

A senior engineer should be able to spend 5–7 minutes examining:

- The original problem.
- Product hypothesis and market awareness.
- Architecture choices.
- Database and API optimisation.
- Offline reliability.
- Security and cost trade-offs.
- Actual validation evidence.
- Remaining engineering and product questions.

The objective is to demonstrate sound engineering judgement, not just familiarity with technologies.

## 15. Current project execution status

Content workspace:

- All nine expected Markdown files exist.
- Chapters 03, 04, 05, 06, 07 and 08 have been revised and approved.
- Chapters 01 and 02 are accepted working drafts and need final publication-level proofing.
- Chapter 00 is being updated to reflect the final evidence register.

Next milestones:

1. Freeze and consolidate all content.
2. Produce the visual assets.
3. Build the responsive static case-study page.
4. Perform final publication red-team.
5. Obtain explicit approval before creating or publishing the public repository.

The private Ziflet application remains outside the scope of this showcase development.