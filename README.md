# NCR

Current Status: Early Concept / Prototype Planning

NCR is a long-term societal simulation project focused first on Philippine-style urban and regional systems. The initial executable milestone is small, but the vision is much broader than transport alone: a living cityscape where humans, businesses, transport networks, infrastructure, economics, logistics, migration, governance, disasters, utilities, and social behavior interact over time.

<img width="1402" height="1122" alt="image" src="https://github.com/user-attachments/assets/e238e840-aa3c-4b6c-b3e9-095c24cf1563" />


The project explores how infrastructure shapes economic geography and social outcomes. Roads, buses, jeepney-like routes, tricycles, private cars, trucks, and other vehicles should reduce or constrain access depending on capacity, congestion, fuel availability, and cost. Transport should eventually interact with wider systems such as housing pressure, fuel shortages, port logistics, flooding, brownouts, strikes, inflation, migration, public policy, and regional interconnectivity.

The player should eventually be able to buy land, build shops, businesses, farms, and infrastructure on owned or permitted land, and manage those operations through prices, wages, inventory, staffing, logistics, utilities, and expansion decisions.

## Long-Term Vision

The long-term goal is to simulate a living Philippine cityscape, and potentially eventually larger regions of the Philippines. The simulation should be able to represent dense neighborhoods, informal and formal economies, constrained infrastructure, road congestion, public transit demand, inter-island logistics, weather and disaster pressure, public policy, and the social consequences of scarcity.

The game should aim for emergent behavior arising from interconnected systems rather than scripted scenario events. A flood should matter because it damages infrastructure, blocks commutes, disrupts food deliveries, reduces business revenue, strains household budgets, and changes migration pressure. A fuel shortage should matter because transport costs rise, buses run less often, goods arrive late, workers miss shifts, prices increase, and public dissatisfaction grows.

The intended destination is a broader city and society simulation.

## Simulation Layers

The simulation should be designed as layered systems:

Humans -> Businesses -> Infrastructure -> Economy -> Society -> Governance -> Environment

Lower layers provide concrete constraints and events. Higher layers summarize and react to those constraints. For example:

- Humans create trips, labor supply, household spending, hunger, migration pressure, and social stress.
- Businesses, shops, and farms convert labor, utilities, goods, land, and customer access into wages, prices, output, demand, and trackable financial results.
- Infrastructure determines travel time, service reliability, logistics capacity, power access, flood exposure, and repair needs.
- The economy aggregates wages, prices, shortages, productivity, unemployment, inflation, and household affordability.
- Society emerges from welfare, inequality, access, disruption, trust, unrest, strikes, and informal adaptation.
- Governance changes rules, budgets, public services, taxation, subsidies, emergency response, and enforcement.
- Environment applies weather, flooding, heat, geography, pollution, resource constraints, and disaster risk.

See `docs/simulation-layers.md` for a fuller design sketch.

## Philippine Context

The initial setting should be inspired by Philippine urban and regional realities rather than a generic grid city. Important context includes:

- Jeepneys, buses, tricycles, walking, private vehicles, terminals, and transfer friction.
- Mixed-use neighborhoods where homes, sari-sari stores, markets, schools, terminals, and small workplaces sit close together.
- Metro-style congestion, constrained road space, and uneven public transit coverage.
- Brownouts, water interruptions, flood-prone streets, typhoons, and infrastructure fragility.
- Ports, ferries, island geography, regional trade, and inter-city logistics.
- Imported fuel arriving through tankers, ports, depots, and local distribution networks.
- Informal work, remittances, household pressure, rent stress, and migration from provinces into cities.
- Governance through barangays, cities, national agencies, public works, transport regulation, and emergency response.

The simulation should treat this context as design input, not decoration. Systems should be built so Philippine-style constraints change behavior and outcomes.

## Emergent Systems

The project should prefer systems that combine into larger consequences:

- Power outages and brownouts affecting businesses, households, traffic control, refrigeration, productivity, and public trust.
- Flooding affecting roads, homes, health, commutes, logistics, emergency response, and migration.
- Civil unrest, strikes, and protests emerging from wages, prices, commute burden, shortages, and policy decisions.
- Fuel shortages affecting bus frequency, logistics costs, food prices, workplace attendance, and inflation.
- Gasoline and diesel supply chains where imported tanker deliveries, port delays, depot capacity, and distribution disruptions affect public transport, private cars, tricycles, freight, farm inputs, and prices.
- Housing pressure affecting rent, household budgets, informal settlements, commute length, and access to services.
- Public transit congestion affecting productivity, safety, satisfaction, route choice, and demand for alternative modes.
- Port logistics affecting food availability, construction materials, prices, employment, and regional resilience.
- Environmental systems affecting flood risk, heat stress, pollution, disease pressure, agriculture, and utility demand.
- Governance and policy affecting budgets, fares, subsidies, land use, public works, disaster response, and social stability.
- Individual shops, businesses, and farms with their own revenue, expenses, inventory, wages, cash reserves, profit or loss, and closure or expansion pressure.
- Player-owned land and enterprises competing within the same simulation rules as other economic entities.

## Design Pillars

- Macro believable, micro abstracted.
- Systems and scalability first.
- Simulation architecture before graphics.
- Humans are real agents in the model, but their detail should scale with what creates meaningful system behavior.
- Transport networks should visibly affect productivity, land use, logistics, service access, and social outcomes.
- Early prototypes should stay small enough to debug, tune, and understand.
- Long-term features should be added only when they strengthen the interconnected simulation.

## Prototype Scope

The first prototype remains intentionally small and manageable:

- Simple tile-based map.
- 100 humans.
- One workplace.
- One food store initially.
- Roads and buses.
- Commute simulation.
- Basic economy loop with work, wages, hunger, spending, and productivity.

This is only the first executable milestone, not the limit of the vision. It should prove that homes, jobs, food access, wages, transport friction, and business output can create readable emergent behavior on a small tile map.

Player land purchasing, business construction, farm operation, and deep management are later systems. The first prototype can use fixed buildings so the economy and commute loop are easy to validate.

Vehicle-specific fuel consumption, gasoline imports, tanker arrivals, fuel depots, and fuel retail are also later systems. The first prototype can treat buses as simple travel-time reducers until the commute loop works.

## Architectural Philosophy

The project intends to build a custom Rust simulation core with an Unreal Engine frontend. Unreal should provide rendering, camera, UI, input, lighting, asset pipelines, animation, and visualization. Rust should remain the simulation authority for agents, ticks, data storage, pathing, schedules, event queues, economic summaries, infrastructure state, and system interactions.

Architecture matters more than graphics initially. Even though the long-term visual target is high-detail isometric 3D, graphics can remain primitive for a long time if the simulation is explainable, scalable, and inspectable. The project should invest early in:

- Clear separation between simulation, rendering, UI, and tooling.
- A narrow bridge between Rust and Unreal so Unreal renders snapshots and sends player commands without owning simulation truth.
- Data-oriented structures for large populations, trips, buildings, routes, businesses, and infrastructure.
- Individual financial ledgers for economic entities where the detail affects gameplay: shops, employers, farms, logistics firms, utilities, and later landlords or ports.
- Deterministic or reproducible simulation ticks where practical.
- Aggregation and level-of-detail for systems that do not need individual updates every tick.
- Metrics, overlays, logs, and debugging tools that explain why outcomes happened.
- Custom systems that can grow from 100 humans to thousands and eventually much larger populations.

Future hardware, quantum computing, or new programming languages may open opportunities later, but the project should not depend on future technology to rescue inefficient design. The simulation should use the right resolution and time scale for each system: vehicles, trips, shops, households, farms, land markets, migration, and governance do not all need to update at the same frequency.

## Visual Direction

The long-term visual target is a high-detail isometric or high-angle 3D management view: dense city blocks, roads, rail, ports, terminals, markets, farms, fuel depots, visible people and vehicles, agent status bubbles, bottom toolbars, minimaps, and rich inspection panels.

HumanitZ is useful as a reference for high-angle 3D mood and grounded asset detail, but NCR should stay a systems management game. A better target is an isometric city/transport simulation with modern 3D detail, strong overlays, and readable UI.

See `docs/visual-direction.md` for more detail.

## Inspirations

- OpenTTD
- SimCity 4
- Cities: Skylines
- Dwarf Fortress
- Workers & Resources: Soviet Republic
- Factorio
- RimWorld

## Repository Layout

- `docs/` contains design notes for the core simulation systems.
- `prototypes/` contains experiments and throwaway playable tests.
- `crates/` will contain Rust simulation and bridge crates once implementation begins.
- `unreal/` will contain the Unreal project once implementation begins.
- `screenshots/` stores images from prototypes and development builds.
- `references/` captures influences, comparisons, and research notes.
