# 02 — Challenging the Market Hypothesis: What Should a PG Platform Optimise For?

## Understanding the existing market

Before deciding what Ziflet should become, I considered how existing products approached PG accommodation.

I found several different product strategies. They solve overlapping problems, but their scope and operating models differ.

### 1. General property-discovery marketplaces

Platforms such as Magicbricks provide PG discovery through property listings, rent and sharing information, amenities, verification indicators and owner contact options.

This is a valuable discovery model: bring together accommodation supply and help visitors compare properties.

However, I wanted to examine a more focused question:

**How closely should a discovery platform connect its public availability information to the actual physical inventory maintained by the owner?**

I did not assume that general marketplaces lacked internal inventory-management capabilities. My interest was in making operational vacancy information a central part of the product experience.

Reference: https://www.magicbricks.com/pg-in-bangalore-pppfr

### 2. PG platforms combining discovery and owner management

HiPG is an example of a broader PG operating platform.

Its publicly described capabilities include:
- Property, room and bed inventory.
- Live occupancy and availability.
- Tenant lifecycle management.
- Rent and billing.
- KYC and document management.
- Maintenance requests.
- Food and mess management.
- Public PG storefronts and enquiry capture.

This approach connects property operations with tenant management and public discovery.

It also demonstrates that bed-level inventory and vacancy management are established product capabilities in this market.

References:
- https://www.hipg.in/product/property-room-management
- https://www.hipg.in/features
- https://www.hipg.in/software

### 3. Bed-level listing and owner enquiry platforms

Speedrooms publicly describes an owner-facing platform for PGs, co-living spaces and landlords.

Its published capabilities include:
- Floors, rooms and individual bed inventory.
- Free-from dates.
- Rent per bed.
- An enquiry inbox.
- Property verification.
- Availability reconfirmation.

This is particularly close to the vacancy-focused problem I wanted to solve.

It demonstrates that a listing platform can also expose a more detailed inventory and enquiry-management workflow.

Reference:
https://speedrooms.in/list-your-property

### 4. Discovery powered by operational software

roomXplore takes another approach: its marketplace can use occupancy information from TrackMyPG, an operational PG management product.

Its public documentation describes:
- Bed-level availability.
- Upcoming move-outs.
- Availability synchronisation from operational records.
- Rent and deposit information.
- Direct owner enquiries.
- Availability freshness indicators.

An important distinction is that listings connected to TrackMyPG can use operational synchronisation, while other listings may rely on owner-declared and updated counts.

This illustrates an interesting architecture: a discovery marketplace can consume operational inventory from a separate property-management system.

Reference:
- https://www.roomxplore.com/
- https://www.roomxplore.com/how-it-works

## What the market comparison taught me

The comparison changed my original assumption.

I could not reasonably claim that PG vacancy management or live bed-level inventory was an unsolved category.

Existing products already offer overlapping capabilities.

The more useful question became:

**Does every independent PG owner need a complete operating system, a booking platform or a large property marketplace to solve the immediate problem of maintaining and communicating vacancies?**

This led me to consider the product scope differently.

Rather than competing on the number of features, I wanted to focus on the smallest coherent product that connected physical inventory management with accommodation discovery.

## The product hypothesis I chose

I formed a more focused hypothesis:

**An independent PG owner may value a simple, focused way to maintain physical bed inventory and publish current or upcoming availability without having to adopt a much broader accommodation-management or booking system.**

For visitors, the same inventory should provide a more useful discovery experience.

This hypothesis led to two connected product workflows.

### Owner: Maintain the source of truth

The Owner application manages:
- PGs and physical inventory.
- Floors, rooms and individual beds.
- Occupancy and resident movement.
- Confirmed future departures.
- Current and upcoming vacancy management.
- Public listing visibility and sharing.

The Owner application is the source of inventory changes within Ziflet. The Visitor application consumes the public read models derived from that information.

### Visitor: Discover relevant availability

The Visitor application provides:
- Location-based PG discovery.
- Main-area and local-area selection.
- Category-based filtering.
- Availability-first ordering.
- Individual PG details.
- Direct contact with the owner.

The visitor does not book or pay through Ziflet in the current product scope.

The product connects discovery to the owner rather than attempting to own the complete accommodation transaction.

## Why I deliberately limited the product scope

I considered several directions:

| Product direction | Engineering and business implications |
|---|---|
| Static PG directory | Simpler discovery, but vacancy management remains separate |
| Lead-generation marketplace | Focuses on enquiries, but accurate availability still needs an operational source |
| Full booking platform | Adds reservation states, payments, cancellations and reconciliation |
| Complete PG operating system | Adds billing, KYC, tenant services, maintenance and other operational modules |
| Focused vacancy management and discovery | Connects physical inventory to public availability with a narrower product scope |

I selected the final direction.

This was not because the other approaches were wrong. They solve different and often broader problems.

I wanted to validate a more focused workflow before introducing the complexity of bookings, payments and full property-management operations.

The deliberately excluded features in the initial Ziflet scope were:
- Visitor booking.
- Payment integration.
- Listing photos.
- Reviews and ratings.
- Full resident-facing services and property ERP functionality.

These exclusions kept the product centred on vacancy management and discovery.

## Where I believe Ziflet should differentiate

The competitive distinction is not an individual feature such as bed-level inventory. Other products already offer it.

I wanted Ziflet's approach to be defined by the combination of:

**1. Inventory as the foundation**

Represent actual physical beds and their occupancy lifecycle rather than relying on a manually maintained PG-level vacancy count.

**2. A focused owner workflow**

Prioritise the essential inventory and vacancy operations rather than introducing a large set of unrelated property-management features.

**3. Discovery driven by operational availability**

Connect the owner's inventory changes to public discovery, with current and upcoming availability receiving priority.

**4. Reliability under intermittent connectivity**

Support durable local owner mutations, ordered synchronisation and safe server-side replay.

**5. Cost-conscious architecture**

Use bounded database reads, controlled APIs and a proportionate cloud infrastructure footprint rather than introducing unnecessary services.

These are Ziflet's intended product and engineering strengths. They are not claims that competitors lack similar capabilities.

## The hypothesis still needs market validation

Ziflet is currently an early-stage live MVP with one listed PG owner.

The following questions remain open:

- Will independent owners consistently maintain bed-level inventory?
- Is a focused vacancy-management workflow easier to adopt than a broad PG operating system?
- Will visitors prefer location-based discovery backed by current availability?
- Can more accurate vacancy information help owners reduce the time beds remain unoccupied?
- Can the product sustain an economical operating model as its listing and visitor volume grows?

These need real owner and visitor usage, not architectural arguments.

The purpose of the initial MVP is to establish the product workflow and validate whether this focused approach is useful.

## The decision that shaped Ziflet

I did not choose to build another PG marketplace by simply adding more listings or features.

I chose to connect an owner's physical bed inventory with the visitor's ability to discover accommodation.

That product decision created two core engineering challenges:

1. How do I make visitor discovery efficient, vacancy-aware and cost-conscious?
2. How do I make owner inventory operations reliable when network connectivity is unreliable?

Those became the two main engineering problems that shaped Ziflet's architecture.