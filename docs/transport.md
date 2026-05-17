# Transport

Transport is the primary player-facing system. The simulation should make roads, public transport, private vehicles, tricycles, freight, and fuel availability change the economic shape of the city.

## Initial Transport Model

- Tile-based movement.
- Roads reduce travel time compared with rough terrain.
- Buses reduce travel time for humans near stops.
- Humans choose routes based on travel time.
- Transport congestion can be introduced later once basic demand works.

Vehicle-specific fuel consumption is out of scope for the first prototype. Buses can initially behave as simple travel-time reducers so the commute and economy loop can be validated.

## Vehicle Types

Later transport systems should distinguish:

- Public transport such as buses, jeepney-like routes, rail, ferries, and terminals.
- Tricycles and short-distance feeder services.
- Private cars and motorcycles.
- Freight trucks and delivery vehicles.
- Service vehicles such as repair crews, emergency response, and utility fleets.

These vehicles should differ by capacity, route flexibility, cost, congestion impact, fuel use, maintenance, ownership, and policy exposure.

## Fuel Dependency

Most motorized vehicles should eventually require gasoline, diesel, electricity, or another energy source. For the Philippine-inspired setting, gasoline and diesel should matter because they depend on imported supply chains:

- Tankers arrive from abroad.
- Ports unload fuel.
- Depots store fuel.
- Trucks distribute fuel to stations, terminals, farms, and businesses.
- Vehicles consume fuel through trips and operations.

Fuel shortages should affect bus frequency, tricycle availability, private car use, freight costs, farm input costs, food prices, business margins, commute reliability, and inflation.

## Player Tools

The first prototype should keep tools minimal:

- Place roads.
- Place bus stops.
- Create or adjust a simple bus route.
- Inspect commute demand and travel time.

## Design Goals

- Transport improvements should be visible in commute metrics.
- Poor transport should create obvious economic drag.
- The player should be able to diagnose underserved areas.
- Infrastructure should create new viable locations for homes and jobs.
- Fuel availability and fuel prices should eventually be visible as transport and logistics constraints.

## Later Questions

- Should buses have capacity from the start?
- When should congestion be introduced?
- How should walking, roads, and buses combine in pathfinding?
- What map overlays best explain transport demand?
- When should vehicles begin consuming fuel individually?
- Should fuel stations be individual businesses with trackable financials?
- How should imported fuel shocks propagate into fares, delivery costs, and prices?
