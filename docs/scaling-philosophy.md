# Scaling Philosophy

The project should start small, but it should not be architected as a toy.

The first playable prototype can have roughly 100 humans, a small tile map, a few homes, a few workplaces, one food store, simple roads, and maybe one bus route. That small scope is intentional. It makes the core commuting and economy loop easier to understand, debug, and tune.

At the same time, the long-term ambition is much larger: a city-scale simulation that could eventually represent up to 100,000 people with jobs, money, spending, shops, industries, owners, cars, roads, buses, and transport-driven economic geography.

## Core Principle

Prototype small, architect big.

The early game should prove the design with 100 people, then scale through 1,000, 10,000, and eventually 100,000. The prototype is small so the design can be tested. The architecture should still assume that scale will matter later.

Large ambition does not mean simulating every person, shop, peso, vehicle, crop, and item at maximum detail every rendered frame. It means simulating each system at the right resolution and time scale for the behavior it creates.

## What This Means

- Keep the initial gameplay scope narrow.
- Separate simulation logic from rendering and UI.
- Store large populations in simple data structures.
- Avoid making every human a heavy object with expensive per-frame behavior.
- Use simulation ticks, daily schedules, and event queues instead of constant decision-making.
- Cache expensive results such as routes, travel times, accessibility scores, and market summaries.
- Use aggregation when individual detail does not change gameplay.
- Track metrics early: average commute time, missed work, hunger, wages, shop demand, and unserved transport need.

## Resolution Over Raw Detail

The simulation should use the appropriate resolution for each system:

- Vehicles may update in seconds or minutes.
- Commutes may update through trip events.
- Shops may update sales continuously but summarize finances hourly or daily.
- Households may update budgets daily or weekly.
- Farms may update production over days, weeks, or seasons.
- Land values may update monthly or after major access and policy changes.
- Migration may update weekly, monthly, or after shocks.
- Governance may update through budget cycles, policies, and emergency events.

This is not a limitation of ambition. It is how a large reality-based simulation remains understandable, expandable, and performant. The goal is to spend detail where it changes outcomes and use summaries where individual detail would add cost without adding meaningful behavior.

## Hardware Assumption

Future computers will be faster, but the game should not depend on future hardware to rescue inefficient design. Extra performance will be needed for larger maps, richer UI, overlays, modding, faster simulation speeds, better pathfinding, and more complex economics.

Quantum computing, future CPUs, GPUs, and new programming languages should be treated as possible future opportunities, not as a reason to build inefficient systems today. This type of simulation still depends heavily on memory layout, batching, caching, scheduling, graph algorithms, pathfinding, parallelism, and good model design.

The best future-proofing is modular architecture: clear data formats, replaceable subsystems, reproducible ticks, benchmarks, tests, and clean APIs between simulation, rendering, persistence, and tools. If better technology appears later, a clean architecture makes it easier to replace or accelerate specific modules.

## Scaling Path

1. Start with 100 humans and prove that homes, workplaces, money, hunger, shops, and travel create interesting behavior.
2. Scale to 1,000 humans and look for obvious performance and design problems.
3. Scale to 10,000 humans and validate batching, route caching, and economic summaries.
4. Scale toward 100,000 humans with a mix of individual agents, grouped populations, and level-of-detail simulation.

## Design Warning

A boring small simulation will not become interesting just because it is larger. The first goal is to make a tiny city where transport clearly affects work, spending, hunger, productivity, and growth pressure.
