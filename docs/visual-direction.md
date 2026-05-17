# Visual Direction

NCR should eventually use a high-detail isometric or high-angle 3D management view.

The visual target is not a first-person open world. It is a readable systems map with enough visual detail to feel like a living Philippine cityscape.

## Target Feel

The long-term screen should communicate:

- Dense city blocks.
- Roads, rail, bus routes, jeepney-like routes, tricycles, cars, trucks, trains, ports, ferries, and tankers.
- Homes, shops, workplaces, markets, farms, terminals, fuel depots, utilities, and public buildings.
- Pedestrians and crowds where zoom level makes them useful.
- Agent status bubbles for hunger, work, groceries, commute problems, illness, unrest, or evacuation.
- Inspection panels for humans, households, businesses, farms, transport firms, land parcels, ports, fuel depots, and government services.
- Overlays for commute time, congestion, fuel supply, flooding, power outages, business profit/loss, land ownership, rent pressure, hunger, migration, and social stress.
- A bottom toolbar, time controls, minimap, and clear management UI.

## Engine Direction

Use Unreal Engine as the primary frontend target for this visual ambition.

Unreal should handle:

- Isometric or high-angle 3D camera.
- Rendering, lighting, post-processing, animation, and asset presentation.
- UI, input, selection, overlays, and debug visualization.
- Instancing, level-of-detail, culling, and dense-scene rendering.

Rust should remain the simulation authority. Unreal should render snapshots from Rust and send player commands back to Rust.

## Reference Positioning

HumanitZ is useful as a reference for high-angle 3D mood, grounded materials, vehicles, lighting, and dense environmental detail. NCR should not become a survival-action game. The intended result is closer to a modern isometric transport/city-management simulation with HumanitZ-like environmental richness.

The generated mockup discussed in planning is a stronger north star than any single existing game:

- isometric city density
- visible transit and rail
- visible agents and vehicles
- status bubbles
- financial and city panels
- minimap and bottom controls
- management-game readability

## Early Visual Scope

The first executable build should not chase final art quality.

Start with:

- Simple tile or grid terrain.
- Simple building blocks.
- Simple road and bus-route visualization.
- Simple human and vehicle markers.
- Basic metrics panels.
- Basic camera and selection.

Only improve art fidelity after the Rust simulation loop is inspectable and stable.

## Long-Term Art Requirements

The eventual art direction will need:

- Modular buildings.
- Modular road and sidewalk pieces.
- Philippine-inspired residential, commercial, market, terminal, port, farm, and utility assets.
- Vehicle sets for buses, jeepney-like public transport, tricycles, motorcycles, private cars, freight trucks, fuel trucks, trains, ferries, and tankers.
- Crowd and pedestrian representation that scales by zoom level.
- Weather, floodwater, brownout, smoke, fire, and disaster-state visuals.
- Icons and bubbles that communicate simulation state without covering the map excessively.

Visual quality should serve simulation readability first.
