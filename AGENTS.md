# Agent Guidance

This repository is for a long-term societal simulation that begins with transport and economy systems in a Philippine-inspired cityscape. The first playable milestone is intentionally small, but the architecture should leave room for humans, businesses, infrastructure, economics, logistics, migration, governance, disasters, social behavior, utilities, power systems, and regional interconnectivity.

## Long-Term Simulation Goals

- Simulate a living Philippine cityscape, and eventually possibly larger connected regions.
- Let behavior emerge from interactions between agents, businesses, infrastructure, economy, society, governance, and environment.
- Make transport, utilities, logistics, disasters, prices, migration, and policy decisions interact through measurable systems.
- Treat individual shops, businesses, and farms as trackable economic entities where revenue, costs, inventory, wages, cash, profit or loss, and viability affect the simulation.
- Treat vehicles and fuel as connected systems over the long term: public transport, private cars, tricycles, freight, and service fleets should eventually depend on imported fuel, ports, depots, stations, and distribution.
- Support a long-term path where the player can buy land, build businesses or farms, and manage those enterprises under the same simulation rules as other entities.
- Keep outcomes inspectable so designers and players can understand why they happened.

## Architectural Principles

- Build a custom Rust simulation core with an Unreal Engine frontend; treat graphics and presentation as secondary until the simulation is solid.
- Keep simulation logic separate from rendering, UI, persistence, and tooling.
- Keep Unreal as the renderer, UI shell, camera/input layer, asset pipeline, and visualization layer. Do not make Unreal Actors, Blueprints, or level objects the source of simulation truth.
- Prefer data-oriented structures for populations, trips, routes, buildings, businesses, infrastructure, and events.
- Use simulation ticks, event queues, cached summaries, and level-of-detail where they improve scale.
- Make systems deterministic or reproducible where practical.
- Add metrics and debug views early, especially for commute time, missed work, hunger, wages, productivity, shortages, business financials, service access, and social stress.

## Early Prototype Discipline

The first executable milestone should stay small:

- Tile map.
- 100 humans.
- One workplace.
- One food store.
- Roads and buses.
- Commute simulation.
- Basic economy loop.

Do not expand the prototype just because a later system is interesting. Add only the behavior needed to prove the first loop: humans travel, work, earn, eat, spend, and respond to transport friction.

Player land ownership and business management are long-term goals. Do not implement them before the fixed-building commute and economy loop works.

Detailed vehicle classes, fuel consumption, fuel imports, tanker logistics, depots, and fuel stations are also long-term goals. Do not implement them before the fixed-building commute and economy loop works.

## Anti-Feature-Creep Philosophy

Large-scale ambition does not mean every system belongs in the first build. Park future systems in documentation until the simulation has a working foundation. New features should earn their place by strengthening emergence, scalability, or debuggability.

When a future feature is proposed, ask:

- What lower-level system produces it?
- What higher-level behavior does it affect?
- What metrics would prove it works?
- Can it be represented with aggregation before individual detail?
- Does it make the first prototype harder to understand?

## Emergent Systems

Prefer interactions over scripts. A brownout, flood, strike, fuel shortage, or inflation spike should matter because it changes infrastructure reliability, business output, household welfare, transport access, prices, and public trust.

Avoid isolated modifiers that do not connect to the rest of the model.

## Scalability And Data-Oriented Thinking

Assume the project may need to scale from 100 humans to thousands and eventually much larger populations. Avoid architecture that requires every agent to perform expensive decisions every frame. Use batching, summaries, route caching, spatial indexing, event queues, and district-level aggregation where appropriate.

Do not interpret future ambition as a requirement to simulate every entity at maximum detail every rendered frame. Use the right resolution and time scale for each system, and keep modules replaceable so future hardware, accelerators, or languages can improve specific subsystems without rewriting the whole project.

Primitive graphics are acceptable for a long time. A readable, scalable, explainable simulation is the priority.

Long-term visuals may target a high-detail isometric or high-angle 3D city-management presentation. Use `docs/visual-direction.md` as the visual reference direction, but do not let visual ambition derail the first fixed-building commute and economy loop.
