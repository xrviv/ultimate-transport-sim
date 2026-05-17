# Simulation Layers

Ultimate Transport Sim should be built as a layered simulation. Lower layers create concrete events and constraints. Higher layers aggregate, interpret, and react to those conditions.

The intended conceptual stack is:

Humans -> Businesses -> Infrastructure -> Economy -> Society -> Governance -> Environment

This is not a strict one-way dependency graph. Governance can change infrastructure, environment can damage infrastructure, society can pressure governance, and economy can reshape human decisions. The stack is a way to keep responsibilities clear while allowing feedback loops.

## Humans

Humans are the smallest social unit in the model. In the first prototype they need homes, workplaces, hunger, money, and trips. Later they may have households, skills, migration preferences, service needs, risk tolerance, and political dissatisfaction.

## Businesses

Businesses transform labor, customers, goods, utilities, land, and transport access into output, wages, prices, and demand. Early businesses can be only one workplace and one food store. Later businesses may include shops, farms, markets, ports, factories, informal work, landlords, logistics operators, utilities, and service providers.

Individual shops, businesses, and farms should have trackable financials when they matter to the simulation: revenue, expenses, wages, inventory, cash reserves, profit or loss, and viability pressure. Aggregated economic indicators should summarize these entities rather than replacing them completely.

Some businesses and land parcels may be player-owned. Player ownership should add commands and management choices, but it should not exempt those entities from normal simulation constraints such as labor access, logistics, utilities, disasters, policy, customer demand, and competition.

## Infrastructure

Infrastructure provides access and capacity. It includes roads, transit, utilities, logistics, drainage, ports, fuel terminals, depots, and public facilities. Infrastructure can be congested, damaged, unreliable, underfunded, or improved.

## Economy

The economy aggregates production, wages, spending, prices, shortages, unemployment, affordability, fuel costs, business financial health, and productivity. It should emerge from the activity of humans and businesses, then feed back into human decisions and business viability.

## Society

Society summarizes collective welfare and stress: household pressure, inequality, migration, unrest, strikes, informal adaptation, service access, and trust. It should emerge from repeated conditions rather than single events.

## Governance

Governance sets rules, budgets, infrastructure priorities, service levels, subsidies, emergency response, and enforcement. Governance actions should have costs, delays, tradeoffs, and distributional consequences.

## Environment

Environment includes geography, weather, flooding, heat, pollution, resource constraints, and disaster risk. It should shape where development is attractive, where infrastructure is fragile, and how disruptions propagate.

## Implementation Implications

- Keep simulation data separate from rendering.
- Prefer deterministic ticks and inspectable state transitions.
- Build metrics at every layer.
- Use aggregation and level-of-detail as scale increases.
- Avoid per-agent detail unless it affects system outcomes.
- Design each layer so future systems can subscribe to events and summaries without tight coupling.
