# Disasters

Disasters are stress tests for the simulation. They should reveal whether infrastructure, households, businesses, governance, and logistics are resilient.

For the Philippine setting, disasters and disruptions may include flooding, typhoons, storm surge, landslides, earthquakes, fires, heat, disease pressure, power outages, fuel shortages, and port disruption.

## Design Goals

- Disasters should interact with existing systems instead of bypassing them.
- Damage and disruption should be spatial.
- Recovery should depend on access, budgets, labor, materials, and governance.
- Human outcomes should depend on exposure, income, mobility, shelter, food, utilities, and response time.
- The player should be able to inspect causes, damage, response, and recovery.

## Flooding

Flooding is a strong early disaster candidate because it connects directly to tile maps and transport:

- Low-lying tiles can accumulate water.
- Roads can slow down or close.
- Buses can reroute or stop service.
- Homes and businesses can lose productivity or become temporarily unusable.
- Food access and emergency response can degrade.
- Repeated flooding can change migration, rent, and investment pressure.

## Brownouts And Utility Failure

Power outages should eventually affect:

- Business output.
- Traffic control.
- Refrigeration and food spoilage.
- Household comfort and welfare.
- Water pumping and drainage.
- Public trust and social stress.

Brownouts can be scheduled, random, demand-driven, or caused by infrastructure damage. The important part is that they create measurable consequences across systems.

## Recovery

Recovery should be simulated rather than instantly applied. Repair crews, road access, materials, budgets, and policy priorities can all affect how quickly districts return to normal.

Useful metrics include affected population, blocked trips, lost wages, business output loss, food shortage duration, utility downtime, evacuation demand, and recovery cost.
