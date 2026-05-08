# Transport

Transport is the primary player-facing system. The simulation should make roads and buses change the economic shape of the city.

## Initial Transport Model

- Tile-based movement.
- Roads reduce travel time compared with rough terrain.
- Buses reduce travel time for humans near stops.
- Humans choose routes based on travel time.
- Transport congestion can be introduced later once basic demand works.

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

## Later Questions

- Should buses have capacity from the start?
- When should congestion be introduced?
- How should walking, roads, and buses combine in pathfinding?
- What map overlays best explain transport demand?
