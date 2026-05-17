# Vision

NCR is a long-term societal simulation project that begins with transport and economy because those systems create strong, readable constraints. The long-term goal is a living Philippine cityscape, and eventually possibly larger connected regions, where humans, businesses, infrastructure, economics, logistics, migration, governance, disasters, utilities, and social behavior interact over time.

The first prototype should make transport infrastructure feel economically meaningful. A better road or bus network should reduce commute time, make jobs and food more reachable, improve workplace output, and influence how the settlement grows. Later prototypes should connect those same foundations to brownouts, flooding, fuel shortages, housing pressure, strikes, public transit congestion, inflation, port logistics, migration, and public policy.

## Guiding Philosophy

- Macro believable, micro abstracted.
- Build a custom Rust simulation core before investing heavily in presentation.
- Use Unreal as the long-term frontend for high-detail isometric or high-angle 3D visualization.
- Treat graphics as a support layer; primitive visuals are acceptable while systems mature.
- Let transport shape economic geography, logistics, access, and social outcomes.
- Use layered simulation: humans, businesses, infrastructure, economy, society, governance, and environment.
- Prefer emergent behavior from connected systems over scripted events.
- Keep early prototypes small enough to debug, but avoid architecture that blocks long-term scale.

## Initial Success Criteria

- Humans commute between homes, workplaces, and food access.
- Commute friction affects money, hunger, and productivity.
- Roads and buses change travel time in a visible way.
- City growth emerges from access to jobs and services.
- The simulation remains readable enough to debug and tune.

## Long-Term Success Criteria

- Local disruptions propagate through multiple systems in believable ways.
- Households, businesses, and public systems react differently to scarcity, access, and risk.
- Regional movement of people and goods can affect city prices, employment, shortages, and stability.
- Policy decisions create tradeoffs instead of simple bonuses.
- The player can inspect why outcomes emerged from the underlying systems.
