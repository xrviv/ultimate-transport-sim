# Infrastructure

Infrastructure is the physical and service layer that constrains the simulation. It includes roads, public transit, utilities, ports, depots, power systems, drainage, public facilities, and later regional connections between cities and islands.

Infrastructure should not be decorative. It should determine what people and goods can actually do.

## Initial Infrastructure

The first prototype needs only:

- Tile map.
- Homes.
- One workplace.
- One food store.
- Roads.
- Bus stops and a simple bus route.

These systems should be implemented in a way that can later support capacity, maintenance, reliability, ownership, cost, and disruption.

## Future Systems

Possible infrastructure layers include:

- Roads, bridges, terminals, ports, and ferries.
- Buses, jeepney-like routes, rail, walking links, and transfer points.
- Power generation, substations, distribution, brownouts, and repair.
- Water supply, drainage, pumping, and flood control.
- Food logistics, warehouses, cold storage, ports, and markets.
- Public facilities such as schools, clinics, evacuation centers, and government offices.
- Telecommunications and information systems if they become meaningful to governance or business behavior.

## Reliability And Disruption

Infrastructure should have reliability and capacity, not just existence. A road can be blocked by flooding. A bus route can be overcrowded. A port can be delayed. A power grid can brown out. A drainage system can fail under heavy rain.

Disruption should propagate through the simulation:

- Blocked roads increase commute time and delivery delays.
- Brownouts reduce business output and household welfare.
- Port delays affect prices, shortages, and production.
- Flooded districts increase emergency demand and migration pressure.

## Architecture Notes

Infrastructure data should be stored in forms that support fast queries: reachability, path cost, capacity, service coverage, outage area, and district summaries. Rendering can stay simple while these systems become accurate and debuggable.
