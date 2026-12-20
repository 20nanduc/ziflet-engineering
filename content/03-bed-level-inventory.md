# 03 — Why Bed-Level Inventory? Modelling the Actual Unit of Vacancy

## The problem with treating a PG as a single listing

Once I decided to make vacancy management the foundation of Ziflet, the next question was how to represent accommodation inventory correctly.

A PG is usually advertised as one property. Operationally, however, it contains floors, rooms and individual beds, each with its own occupancy situation.

A single PG-level vacancy count cannot describe these differences accurately.

For example, consider a shared room with four beds:

| Bed | Occupancy |
|---|---|
| Bed 1 | Occupied |
| Bed 2 | Occupied |
| Bed 3 | Occupied |
| Bed 4 | Vacant |

The room is operationally active, but it has one available bed.

A room-level count can communicate that one vacancy exists, but it cannot independently represent each bed's occupancy, resident assignment and future availability.

This led to an important domain-modelling decision:

**The bed must be the fundamental unit of physical inventory and vacancy management.**

## The inventory hierarchy

I modelled physical inventory using the following hierarchy:

**PG → Floor → Room → Bed**

Each level has a separate responsibility.

### PG

The property being managed and discovered.

It contains the location, property information, category, owner relationship and public visibility configuration.

### Floor

Organises the physical rooms belonging to a PG.

### Room

Represents an individual accommodation space with its room number, sharing capacity and applicable room-level preferences.

### Bed

Represents an individual unit of accommodation capacity.

A bed can be occupied, become vacant, receive a confirmed future departure date and be advertised for upcoming availability.

This allows the system to distinguish actual physical inventory from summary counts.

[VISUAL PLACEHOLDER: Hierarchical inventory diagram showing one PG, multiple floors, rooms within each floor and individually represented beds.]

## Why not use PG-level or room-level vacancy counts?

I considered the simpler alternatives.

| Inventory model | Advantage | Limitation |
|---|---|---|
| PG-level vacancy count | Simple data model and fewer records | Cannot identify which physical beds are occupied or vacant |
| Room-level availability | Better physical organisation | Cannot represent individual occupancy inside a shared room accurately |
| Bed-level inventory | Represents each physical accommodation unit | Requires more domain rules, database relationships and state management |

I chose bed-level inventory because vacancy is ultimately a property of an individual accommodation unit.

Room-level and PG-level summaries can still be presented to users, but the underlying inventory model needs to preserve bed-level information.

The trade-off is greater database and application complexity.

Each bed needs valid ownership through the inventory hierarchy, and mutations must not accidentally affect beds belonging to another PG, room or floor.

I accepted that complexity because the accuracy of vacancy information is central to Ziflet's product purpose.

## Occupancy, confirmed departure and advertised availability are different concepts

This is one of the most important domain decisions in Ziflet.

A bed can be occupied today, have a confirmed departure date and be advertised for a later availability date.

These are not interchangeable states.

I separated confirmed departure information from the publicly advertised availability date.

### 1. Physical occupancy

The system records whether a bed currently has an active stay.

An active stay represents an occupied bed.

A date passing does not automatically mean that the resident has left or that the bed is available.

Actual occupancy remains authoritative until checkout is recorded.

### 2. Confirmed departure

An owner can maintain a confirmed departure date for a resident currently occupying a bed.

In the database, this is represented through `bed_stays.confirmed_vacate_on`.

This allows the system to recognise a potential upcoming vacancy without prematurely treating the occupied bed as vacant.

A confirmed departure date can also become overdue if the resident has not checked out. The system must not silently interpret that elapsed date as a completed checkout.

### 3. Advertised availability

The owner can maintain the date on which the bed is advertised as available.

In the database, `beds.available_from_on` represents this availability date.

This is a different business concept from the resident's confirmed departure date.

For example:

| Business information | Example |
|---|---|
| Current occupancy | Occupied |
| Confirmed departure | 25 December |
| Advertised availability | 26 December |

The advertised date communicates the owner's intended availability. It does not prove that the resident has checked out.

### Why this separation matters

Without this distinction, the system risks confusing an advertised opportunity with actual physical availability.

A resident can remain in an active stay beyond an expected departure date. A system that simply changes the bed to vacant when a date passes could expose incorrect availability to visitors.

Ziflet's occupancy rules prevent an elapsed advertisement or departure date from silently overriding an active occupancy record.

This is a correctness requirement, not just a presentation decision.

## How the vacancy lifecycle works

The inventory and occupancy workflows enforce a defined lifecycle.

### New physical inventory

When an owner creates a room, the default initial bed count is the room's sharing capacity.

Each bed created through this normal workflow receives the current property-local date as its availability date.

Additional beds are also initialized as available from the current property-local date.

If a room is deactivated, its advertisements are cleared. When it is reactivated, its unoccupied beds are made available from the current property-local date.

This makes an empty bed available inventory by default rather than requiring the owner to create a separate listing for every vacant bed.

### Occupied without an advertised future vacancy

When a resident moves into a bed, the availability date is cleared and an active stay is created.

The owner can maintain a confirmed departure date separately.

Recording a notice alone does not automatically publish an upcoming vacancy to visitors.

### Upcoming advertised vacancy

When an owner publishes an upcoming vacancy, the system requires an active resident and a future availability date.

The confirmed departure date and advertised availability date are recorded as separate fields.

The bed remains physically occupied until checkout is recorded.

### Actual checkout

When the owner records checkout, the active stay is closed.

The bed becomes available from the current property-local date.

The system does not assume that the resident has left simply because a previously recorded departure date has passed.

### Cancelling an advertisement

An owner can cancel an advertisement without checking out the resident.

This clears the advertised availability date while preserving the active stay and its confirmed departure information.

That allows an owner to stop publishing a vacancy without incorrectly changing the physical occupancy state.

[VISUAL PLACEHOLDER: Vacancy lifecycle showing new empty bed → available now → occupied → confirmed departure → optional upcoming advertisement → actual checkout → available now. Include cancellation as a separate branch.]

## Physical vacancy and advertised availability are different metrics

Another important distinction exists in the Owner application.

The system calculates physical vacancy and public availability separately.

| Metric | Meaning |
|---|---|
| Total beds | All persisted beds in active rooms |
| Occupied | Beds with an active stay |
| Vacant now | Beds without an active stay |
| On notice | Active stays with a confirmed departure date |
| Available now | Empty beds with an availability date today or earlier |
| Upcoming | Occupied beds with a qualifying future advertised availability date |

An empty physical bed and an advertised available bed are related concepts, but the system does not treat these counts as interchangeable.

This separation gives the Owner application more meaningful operational information while allowing the Visitor application to work with explicit public availability.

## Availability is not the same as public visibility

A PG can be hidden from public discovery even while its owner continues managing inventory.

Ziflet maintains public listing visibility separately from Owner access and operational inventory management.

The Visitor application consumes explicitly permitted public read models rather than exposing internal inventory and resident records.

This distinction is important because managing a property and publishing it for public discovery are separate responsibilities.

## How the data model protects correctness

Bed-level modelling introduces more relationships and more opportunities for invalid operations.

I addressed this through several layers of validation:

- Relational foreign keys protect the inventory hierarchy.
- Domain rules validate inventory and occupancy transitions.
- Room and floor constraints restrict invalid inventory changes.
- Backend mutations verify that nested entity identifiers belong to the correct PG.
- Database operations use scoped checks and atomic batches.
- Unique constraints prevent more than one active stay for a bed or resident.
- Public read models explicitly exclude resident, stay and private account information.

For example, a request attempting to update a bed belonging to another PG must not advance the intended PG's revision or partially modify inventory.

This behaviour is covered by cross-PG integrity tests.

The stay lifecycle also preserves closed stay records when a resident checks out. However, explicit deletion of a bed or room removes its associated closed stay history. Historical records are therefore not retained indefinitely regardless of inventory deletion.

## Why this model influenced the Visitor architecture

Once bed-level inventory became the source of truth, the Visitor application could not simply retrieve a PG and display a manually maintained vacancy count.

It needed an efficient read model that could derive and present availability from the underlying operational data.

That created the next engineering challenge.

I needed to answer:

- How can PGs be ranked by actual availability?
- How can upcoming vacancies be shown without representing occupied beds as available now?
- How can the required bed and room information be retrieved without loading complete stay histories?
- How can the listing response remain bounded as inventory grows?
- How can the public experience remain fresh without incorrectly caching mutable vacancy data?

These questions influenced the SQL query shapes, ranking logic, pagination and bounded hydration strategy explored in the next chapter.

## The engineering decision and trade-off

I deliberately chose a more granular inventory model because accurate vacancy management depends on individual beds, not just aggregate PG counts.

This increased the complexity of domain modelling, database relationships, mutation rules and public read models.

In return, it provided a foundation for representing physical occupancy, confirmed departures, upcoming availability and actual vacancy as separate concepts.

**The engineering principle: model the smallest meaningful unit of the real-world problem, then build efficient summaries and discovery experiences on top of it.**

This decision became the foundation for both of Ziflet's main engineering challenges: efficient visitor discovery and reliable owner inventory operations.