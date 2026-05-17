# CLAUDE.md

This project should start as a Rust simulation core with an Unreal Engine frontend.

The user wants performance, offline play, long-term expandability, high-detail isometric city visuals, and a simulation architecture that can eventually support a large Philippine-inspired societal simulation. Do not steer the project back toward TypeScript, Python, browser-first prototypes, previous frontend choices, or a purely engine-driven architecture.

Individual shops, businesses, and farms should eventually be trackable economic entities with their own financials. Model revenue, expenses, wages, inventory, cash reserves, profit or loss, and viability pressure when those details affect simulation behavior.

The player should eventually be able to buy land, build shops, businesses, and farms, and manage those enterprises. Player-owned operations should use the same simulation rules as non-player entities.

Vehicles should eventually include public transport, private cars, tricycles, motorcycles, freight trucks, and service fleets. Motorized vehicles should depend on fuel. Gasoline and diesel should eventually enter the simulation through imported tanker deliveries, ports, fuel terminals, depots, distributors, and fuel stations.

## Core Direction

Use this architecture:

```text
Rust simulation core
        |
 C ABI / C++ bridge / Unreal plugin boundary
        |
Unreal Engine frontend
```

Rust owns the simulation. Unreal owns rendering, input, camera, UI, asset pipeline, lighting, animation, visualization, and player-facing interaction.

The simulation must not be built around Unreal Actors, Blueprints, or level objects. Unreal should send commands to Rust, ask Rust to advance time, and render state returned by Rust.

## What To Do First

Start by creating a minimal Rust workspace and a minimal Unreal project shell.

Recommended structure:

```text
crates/
  sim_core/      # pure Rust simulation logic, no Unreal dependency
  sim_bridge/    # C ABI or C++ bridge wrapper around sim_core

unreal/
  NCR.uproject
  Source/
  Content/
  Plugins/

docs/
```

The first real milestone is not a polished game. It is a working executable prototype where Unreal can show a primitive isometric map and Rust can run the commute/economy simulation.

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
5. Add tests for one simulated day before connecting Unreal.
6. Create `sim_bridge` as a narrow FFI/plugin boundary.
7. Expose only a small API to Unreal at first:
   - create simulation
   - destroy simulation
   - advance one tick
   - advance one day
   - get map state
   - get human positions
   - get building state
   - get daily metrics
8. Create a primitive Unreal scene:
   - fixed isometric or high-angle orthographic camera
   - tile map view
   - humans as simple markers
   - vehicles as simple meshes or markers
   - play/pause/step controls
   - metrics display
9. Keep graphics simple until the simulation loop is readable and debuggable.

## Simulation Core Rules

The Rust simulation core should:

- Have no dependency on Unreal.
- Be deterministic where practical.
- Store data in scalable structures.
- Prefer IDs, arrays, indexes, summaries, and event queues over deeply nested object graphs.
- Track metrics from the beginning.
- Be testable from Rust without opening Unreal.
- Treat rendering as an output concern, not a simulation concern.
- Return compact snapshots or query results to Unreal rather than exposing internal mutable state.

## Unreal Rules

Unreal should:

- Render primitive views of Rust state.
- Provide player input, camera, UI, debug controls, and asset presentation.
- Avoid owning simulation truth.
- Avoid putting core economic, transport, agent, disaster, or governance behavior in Blueprints.
- Use Blueprints for presentation and UI glue where useful.
- Use C++ for the Unreal-side bridge, data marshaling, and performance-sensitive visualization.
- Be allowed to stay visually simple at first even though the long-term target is high-detail isometric presentation.

## Visual Direction

The long-term visual target is a high-detail isometric or high-angle 3D management view, closer to a modern transport/city simulation mockup than to a first-person open world.

The target feel:

- Dense city blocks.
- Roads, rail, ports, terminals, markets, farms, fuel depots, and utilities.
- Visible humans, buses, tricycles, private cars, trucks, trains, ferries, and tankers.
- Agent status bubbles for needs such as hunger, work, groceries, commute trouble, and unrest.
- City, business, transport, land, fuel, and governance panels.
- Overlays for commute, congestion, flooding, fuel, profit/loss, land ownership, hunger, and social stress.
- Strong readability from an isometric camera.

HumanitZ is useful as a reference for high-angle 3D mood and grounded asset detail, but NCR is a systems management game. The stronger target is an isometric city/transport simulation view with modern 3D detail and rich UI overlays.

## Performance And Expandability

Design for the possibility of scaling from 100 humans to thousands and later much larger populations.

Early code should make this path possible:

- Batch simulation updates.
- Cache pathing and accessibility results.
- Use spatial indexes when needed.
- Separate per-agent state from aggregate district or system summaries.
- Avoid per-frame expensive decisions for every human.
- Add level-of-detail simulation when larger populations require it.
- Send Unreal only the state needed for the current view, zoom level, and active overlays.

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
- Unreal can load a primitive isometric scene.
- Rust can simulate at least 100 humans.
- Humans commute to work and food.
- Roads or bus access change travel time.
- Travel time affects productivity, wages, hunger, or spending.
- The workplace and food store expose basic financial metrics.
- Metrics make the result inspectable.
- The simulation can be run or tested without Unreal.

If those are not true yet, focus there before adding visual polish or larger systems.
