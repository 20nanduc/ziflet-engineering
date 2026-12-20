# 01 — The Product Origin: The Cost of an Empty Bed

## A problem I discovered through a real-world interaction

The idea behind Ziflet started with an interaction with a PG owner.

The concern was simple but economically important: when beds remain vacant, the owner loses the opportunity to earn rental income from that capacity.

A PG is a physical business with relatively fixed accommodation capacity. Rooms and beds already exist, operating expenses continue, and the owner needs to keep finding residents to maintain occupancy.

An unoccupied bed is therefore not just an empty space. It is potential rental inventory that is currently not generating revenue.

This conversation made me look beyond the conventional idea of building another website where PG owners could advertise their properties.

I started thinking about a more fundamental question:

**How can an independent PG owner manage vacant beds and make their availability discoverable to people actively searching for accommodation?**

## Why vacancy matters economically

Consider a PG owner with a fixed inventory of beds.

When a bed becomes vacant, the owner has an opportunity to generate rental income from it. Every additional day before that bed is occupied extends the vacancy period.

The economic exposure can be represented simply:

`Potential gross rental opportunity = vacant bed-days × daily bed rent`

For a monthly rental model, daily bed rent can be approximated as:

`Monthly bed rent ÷ 30`

This is an illustrative way to understand the economics, not a measurement of an actual owner's loss.

The actual financial impact depends on several factors:
- The advertised rent.
- Local accommodation demand.
- How quickly a suitable resident can be found.
- Seasonal demand and locality.
- Whether the bed is ready for occupancy.
- The time required between one resident leaving and another joining.

The important observation was that vacancy duration matters. Helping owners maintain and communicate accurate availability could be valuable because the underlying inventory is perishable: an unoccupied bed represents time-dependent earning potential.

## Why a property listing alone may not solve the problem

A property listing communicates that a PG exists.

But an owner managing physical accommodation needs to answer more operational questions:

- How many beds are there?
- Which beds are occupied?
- Which beds are currently vacant?
- Which occupied beds have confirmed upcoming departures?
- Which future vacancies have been advertised?
- Has the availability information changed since it was last communicated?

A listing can attract attention, but it does not automatically maintain an accurate representation of the owner's physical inventory.

Similarly, generating enquiries is not the same as managing vacancy. An enquiry is useful only when the accommodation information is relevant and sufficiently accurate for the visitor.

This distinction shaped the direction of Ziflet.

## The product hypothesis

I formed the following hypothesis:

**What if PG discovery started with owner-maintained vacancy information rather than treating each PG primarily as a property listing?**

The product would connect two workflows:

### For PG owners

A simple operational system to maintain physical inventory, occupancy and current or upcoming vacancies.

### For accommodation seekers

A discovery experience that helps people find relevant PGs based on location, category and actual vacancy information, with a direct way to contact the owner.

The central idea became:

**Make vacancy management the foundation and accommodation discovery the distribution channel.**

## The product decision

Instead of starting with a complete booking marketplace or a broad property-management ERP, I chose to focus on the relationship between physical inventory and vacancy discovery.

The initial scope included:
- PG and physical inventory management.
- Floor, room and bed-level representation.
- Occupancy and vacancy lifecycle.
- Current and upcoming availability.
- Location-based PG discovery.
- Direct communication between visitors and owners.

Booking, payment integration, listing photos and reviews were kept outside the initial product scope.

This narrowed the engineering problem and allowed the architecture to focus on the accuracy and reliability of vacancy information.

## What this observation changed in my engineering approach

The original business problem influenced the technical design.

If the objective was to maintain accurate vacancy information, a manually maintained PG-level vacancy count would not be sufficient.

The system needed to understand physical inventory at the bed level.

If visitors were expected to find available accommodation, the public read path needed to prioritise relevant vacancies efficiently.

If owners were expected to maintain inventory consistently, their operations needed to remain reliable even when network connectivity was interrupted.

These requirements eventually shaped the two central engineering challenges in Ziflet:

1. Optimising the visitor discovery and database read path.
2. Building reliable owner operations with durable offline synchronisation.

Those engineering decisions are explored in the following chapters.

## The validation boundary

This product direction originated from a real owner interaction and a practical business problem.

That observation established the initial product hypothesis, but it did not prove market-wide demand or quantify how much vacancy duration could be reduced.

Ziflet is currently an early-stage live MVP. Broader owner adoption, visitor usefulness and measurable reductions in vacancy duration remain areas for validation.

I wanted the product to address a real operational problem first, then use actual usage to determine how effectively the solution works.

---

**The question that started Ziflet:**

*Can we make every PG bed's availability easier for its owner to manage and easier for the right visitor to discover?*
