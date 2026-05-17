# CLAUDE.md

This project should start as a Rust + Godot game with a custom simulation core.

The user wants performance, offline play, long-term expandability, and a simulation architecture that can eventually support a large Philippine-inspired societal simulation. Do not steer the project back toward TypeScript, Python, browser-first prototypes, or a purely engine-driven architecture.

Individual shops, businesses, and farms should eventually be trackable economic entities with their own financials. Model revenue, expenses, wages, inventory, cash reserves, profit or loss, and viability pressure when those details affect simulation behavior.

The player should eventually be able to buy land, build shops, businesses, and farms, and manage those enterprises. Player-owned operations should use the same simulation rules as non-player entities.

Vehicles should eventually include public transport, private cars, tricycles, motorcycles, freight trucks, and service fleets. Motorized vehicles should depend on fuel. Gasoline and diesel should eventually enter the simulation through imported tanker deliveries, ports, fuel terminals, depots, distributors, and fuel stations.

## Core Direction

Use this architecture:

```text
Rust simulation core
        |
Rust GDExtension bridge
        |
Godot frontend
```

Rust owns the simulation. Godot owns rendering, input, scenes, debug UI, and player-facing interaction.

The simulation must not be built around Godot nodes. Godot should send commands to Rust, ask Rust to advance time, and render state returned by Rust.

## What To Do First

Start by creating a minimal Rust workspace and a minimal Godot project shell.

Recommended structure:

```text
crates/
  sim_core/      # pure Rust simulation logic, no Godot dependency
  sim_godot/     # GDExtension bridge between Godot and sim_core

godot/
  project.godot
  scenes/
  scripts/

docs/
```

The first real milestone is not a polished game. It is a working executable prototype where Godot can show a primitive map and Rust can run the commute/economy simulation.

## First Prototype Scope

Keep the first prototype intentionally small:

- Tile map.
- 100 humans.
- One workplace.
- One food store.
- Roads.
- Buses or a placeholder bus route.
- Commute simulation.
- Basic money, hunger, wage, spending, and productivity loop.
- Simple trackable financials for the first workplace and food store.
- Simple metrics panel or debug output.

Do not add player land buying or business construction to this first milestone. Use fixed buildings first so the simulation loop can be validated.

Do not add detailed vehicle fuel consumption or imported fuel logistics to this first milestone. Treat buses as simple travel-time reducers until the basic commute and economy loop works.

This is only the first executable milestone, not the limit of the project vision.

## Step-By-Step Start

1. Create the Rust workspace.
2. Create `sim_core` as a pure Rust library crate.
3. Define basic data types:
   - `Simulation`
   - `TileMap`
   - `Human`
   - `Building`
   - `Road`
   - `Route`
   - `Trip`
   - `DailyMetrics`
   - `BusinessFinancials`
4. Implement a deterministic daily tick in `sim_core`.
5. Add tests for one simulated day before connecting Godot.
6. Create `sim_godot` as the GDExtension bridge.
7. Expose only a small API to Godot at first:
   - create simulation
   - advance one tick
   - advance one day
   - get map state
   - get human positions
   - get daily metrics
8. Create a primitive Godot scene:
   - tile map view
   - humans as simple dots
   - play/pause/step controls
   - metrics display
9. Keep graphics simple until the simulation loop is readable and debuggable.

## Simulation Core Rules

The Rust simulation core should:

- Have no dependency on Godot.
- Be deterministic where practical.
- Store data in scalable structures.
- Prefer IDs, arrays, indexes, summaries, and event queues over deeply nested object graphs.
- Track metrics from the beginning.
- Be testable from Rust without opening Godot.
- Treat rendering as an output concern, not a simulation concern.

## Godot Rules

Godot should:

- Render primitive views of Rust state.
- Provide player input and debug controls.
- Avoid owning simulation truth.
- Avoid putting core economic, transport, or agent behavior in GDScript.
- Be allowed to stay visually simple for a long time.

Use GDScript for UI glue if useful, but keep important simulation behavior in Rust.

## Performance And Expandability

Design for the possibility of scaling from 100 humans to thousands and later much larger populations.

Early code should make this path possible:

- Batch simulation updates.
- Cache pathing and accessibility results.
- Use spatial indexes when needed.
- Separate per-agent state from aggregate district or system summaries.
- Avoid per-frame expensive decisions for every human.
- Add level-of-detail simulation when larger populations require it.

Do not over-engineer the first prototype, but do not build it in a way that blocks scale.

Future-proofing does not mean simulating every human, business, peso, item, vehicle, crop, and land parcel at maximum detail every frame. Use the right resolution and natural update rhythm for each system: trips, shops, households, farms, land values, migration, and governance should not all update at the same frequency.

Treat future hardware, quantum computing, and new programming languages as possible opportunities, not assumptions. Keep the architecture modular with clear APIs, reproducible ticks, benchmarks, tests, and replaceable subsystems so better technology can accelerate parts of the simulation later.

## Feature Discipline

Do not add disasters, governance, migration, brownouts, inflation, civil unrest, housing markets, port logistics, or regional interconnectivity in the first playable milestone.

Do not add player land purchasing, business construction, or deep enterprise management in the first playable milestone.

Do not add fuel imports, tanker schedules, depots, fuel stations, or per-vehicle gasoline consumption in the first playable milestone.

Document those systems, but implement only the small loop first:

```text
humans -> commute -> work -> earn -> eat -> spend -> metrics
```

Once that loop works, expand one system at a time.

## Success Criteria For The First Build

The first build succeeds when:

- The project runs offline.
- Godot can load a primitive scene.
- Rust can simulate at least 100 humans.
- Humans commute to work and food.
- Roads or bus access change travel time.
- Travel time affects productivity, wages, hunger, or spending.
- The workplace and food store expose basic financial metrics.
- Metrics make the result inspectable.
- The simulation can be run or tested without Godot.

If those are not true yet, focus there before adding visual polish or larger systems.
