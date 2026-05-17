# Development Calendar

This calendar assumes a solo developer using LLMs as planning, coding, review, debugging, documentation, and testing assistants. It is designed for steady progress without pretending that a large simulation game can be built in one pass.

The guiding rule is:

> Prototype small, architect big.

Start with a tiny playable simulation, but make technical decisions that can eventually support a long-running societal simulation: humans, businesses, farms, land ownership, transport, fuel imports, utilities, disasters, governance, and regional systems.

## Calendar Assumptions

- Current planning baseline: May 2026.
- Planning horizon: multi-year.
- Developer profile: solo developer, LLM-assisted.
- Project type: Philippine-inspired societal simulation.
- Technical direction: Rust simulation core plus Unreal Engine frontend.
- Initial target: a small tile-based prototype with 100 humans.
- First frontend target: a primitive Unreal isometric/high-angle visualization driven by Rust state.
- Long-term scale target: city and regional representation through a mix of individual agents, aggregation, batching, level-of-detail simulation, and system summaries.
- Long-term visual target: high-detail isometric or high-angle 3D management view.
- Weekly cadence: one primary outcome per week during active development.
- Monthly cadence: one playable, measurable, or documented milestone per month.

## Multi-Year Roadmap

This project should not be planned as a one-year build. Treat the first year as foundation work, not as the full game.

### Stage 0: Direction Lock

Goal: keep the project coherent before implementation expands.

- Confirm Rust as the simulation authority.
- Confirm Unreal as the frontend and visual target.
- Keep the simulation independent from Unreal Actors, Blueprints, and level objects.
- Use `CLAUDE.md`, `AGENTS.md`, and `docs/visual-direction.md` as current guidance.
- Keep first playable scope small.

Exit criteria:

- Docs describe the same architecture.
- The first milestone is still fixed-building commute and economy.
- Deferred systems are documented but not implemented.

### Stage 1: Rust Simulation Core

Goal: build a headless simulation that can be tested without Unreal.

- Create `crates/sim_core`.
- Add deterministic simulation ticks.
- Add tile map, humans, homes, one workplace, one food store, roads, and bus placeholder.
- Add money, hunger, wages, work output, food spending, and basic business financials.
- Add daily metrics.
- Add tests and scenario fixtures.

Exit criteria:

- Rust can simulate 100 humans for multiple days.
- Commute friction changes productivity, hunger, spending, or wages.
- The workplace and food store expose simple financial metrics.
- The simulation can run in CI or from the command line without opening Unreal.

### Stage 2: Unreal Frontend Shell

Goal: make the simulation visible without moving simulation truth into Unreal.

- Create `unreal/` project.
- Create a narrow Rust-to-Unreal bridge.
- Render a primitive isometric/high-angle map.
- Show buildings, roads, people markers, vehicle markers, metrics, and basic overlays.
- Add play, pause, step tick, and step day controls.

Exit criteria:

- Unreal loads a primitive scene.
- Unreal can ask Rust for state and render it.
- Player commands flow into Rust.
- Rust remains testable without Unreal.

### Stage 3: Readability And Debugging

Goal: make outcomes explainable before adding more realism.

- Add overlays for commute time, hunger, work attendance, store demand, and business profit/loss.
- Add inspection panels for humans, buildings, businesses, and routes.
- Add logs or event traces for why a human missed work or failed to buy food.
- Add benchmark scenarios.

Exit criteria:

- The developer can explain daily outcomes using metrics and overlays.
- Bottlenecks are visible.
- The prototype is debuggable enough to tune.

### Stage 4: Scale Path

Goal: move beyond 100 humans without breaking architecture.

- Scale to 1,000 represented humans.
- Add route caching and spatial indexing where needed.
- Separate individual agents from district or population summaries.
- Add performance benchmarks before adding larger systems.
- Test 10,000 represented humans when the 1,000-human version is stable.

Exit criteria:

- The project has honest benchmark data.
- There is a clear plan for individual detail versus aggregation.
- Rendering only receives state needed for the current view and overlays.

### Stage 5: Player Land And Enterprise Systems

Goal: make the player an economic actor without turning the game into a detached tycoon minigame.

- Add land parcels and ownership.
- Let the player buy or lease land.
- Let the player build or operate simple shops, workplaces, or farms.
- Track revenue, expenses, wages, inventory, cash, profit/loss, and viability.
- Keep player-owned entities under the same rules as non-player entities.

Exit criteria:

- Player-owned businesses affect access, wages, prices, employment, and local pressure.
- Business financials are inspectable.
- Land ownership changes decisions without replacing the broader simulation.

### Stage 6: Vehicle And Fuel Economy

Goal: connect transport to energy and import logistics.

- Distinguish public transport, private cars, tricycles, motorcycles, freight trucks, and service fleets.
- Add fuel consumption at an appropriate resolution.
- Add imported fuel entering through tankers, ports, terminals, depots, distributors, and fuel stations.
- Connect fuel prices and shortages to fares, freight costs, farm inputs, food prices, and inflation.

Exit criteria:

- Fuel disruption changes transport and economic outcomes.
- Fuel businesses and depots have trackable inventory and financials.
- The system can be simplified or aggregated when detail is not needed.

### Stage 7: Disasters, Utilities, And Governance

Goal: add societal stressors only after the base economy and transport systems are inspectable.

- Add power outages and brownouts.
- Add flooding and road disruption.
- Add utility reliability.
- Add basic governance budgets, public works, policy, and emergency response.
- Add social stress, migration pressure, strikes, or unrest only when their causes are measurable.

Exit criteria:

- Disruptions propagate across transport, businesses, households, prices, and trust.
- Policy creates tradeoffs instead of simple bonuses.
- The player can inspect why instability emerged.

### Stage 8: Regional Interconnectivity

Goal: expand beyond one city without pretending every remote thing needs full detail.

- Add regional supply nodes.
- Add ports, ferries, and inter-island logistics.
- Add farms or production areas outside the city.
- Use summaries for distant systems and detail for local or player-relevant systems.

Exit criteria:

- Regional disruptions affect city prices, shortages, employment, and migration.
- The simulation uses the right resolution for each region and system.

### Stage 9: Visual Maturity

Goal: move toward the high-detail isometric visual target after the systems justify it.

- Replace primitive blocks with modular Unreal assets.
- Add Philippine-inspired neighborhoods, markets, terminals, ports, farms, and utility sites.
- Add vehicle sets, crowds by zoom level, status bubbles, weather, floodwater, smoke, and brownout visuals.
- Keep overlays readable.

Exit criteria:

- Visual detail improves understanding instead of hiding the simulation.
- Dense scenes remain performant.
- The game can present complex systems without overwhelming the player.

## Weekly Working Rhythm

Use this rhythm to avoid drifting between design, code, and research.

### Monday: Plan

- Pick one weekly outcome.
- Convert the outcome into 3 to 7 concrete tasks.
- Ask an LLM to identify missing assumptions, edge cases, and likely implementation risks.
- Update docs before coding if the design changed.

### Tuesday to Thursday: Build

- Implement the smallest useful version.
- Keep commits focused.
- Use LLMs for local code generation, refactoring suggestions, unit test ideas, and debugging.
- Do not let the LLM expand scope without explicit approval.

### Friday: Stabilize

- Run tests and manual checks.
- Record what works, what failed, and what changed.
- Add screenshots, metrics, or short prototype notes where useful.
- Cut features before adding emergency complexity.

### Saturday: Explore

- Optional research, experiments, UI mockups, performance tests, or reading.
- Good day for throwaway prototypes.
- Avoid merging speculative work unless it clearly supports the next milestone.

### Sunday: Rest / Review

- No required coding.
- Review the project direction.
- Write down one decision for next week.

## LLM Usage Rules

- Use LLMs to accelerate implementation, but keep design authority human.
- Ask for tradeoffs before accepting architecture changes.
- Prefer small prompts with concrete file scope.
- Ask for tests and failure cases, not just code.
- Use LLMs to summarize docs after each milestone.
- Require the LLM to preserve project philosophy: macro believable, micro abstracted, Rust owns simulation truth, Unreal owns presentation, systems and scalability first.
- Never accept generated complexity just because it sounds realistic.

## Archived Year-One Draft

The dated weekly schedule below is an older one-year draft. Keep it as a useful task backlog and pacing reference, but treat the multi-year roadmap above as the current source of truth. Some wording below predates the Rust + Unreal decision and the expanded societal-simulation scope.

## Phase 1: Foundation and First Simulation

Goal: create the minimum simulation where humans commute, earn, spend, and experience hunger.

### Week 1: May 11-17, 2026

Outcome: choose the first technical stack and create a runnable prototype shell.

- Decide prototype language and runtime.
- Create a minimal application loop.
- Add a simple tile map representation.
- Add a deterministic simulation tick.
- Add a basic test command.
- Document the stack decision and why it fits the project.

Acceptance check:

- The project can run a blank simulation loop.
- The simulation can advance ticks without rendering.
- The codebase has a clear place for simulation, rendering, and tests.

### Week 2: May 18-24, 2026

Outcome: implement core data models.

- Add humans.
- Add homes.
- Add workplaces.
- Add one food store.
- Give each human money and hunger.
- Generate 100 initial humans.

Acceptance check:

- A new simulation can spawn 100 humans.
- Each human has a home, workplace, money, and hunger.
- The simulation state can be inspected in logs or debug UI.

### Week 3: May 25-31, 2026

Outcome: implement simple daily routines.

- Add a day clock.
- Humans travel to work.
- Humans earn money at work.
- Hunger increases over time.
- Humans visit the food store when hungry.
- Humans return home.

Acceptance check:

- At least 100 humans complete a basic day.
- Money changes.
- Hunger changes.
- Food purchases happen.

### Week 4: June 1-7, 2026

Outcome: add basic travel time.

- Add tile distance travel cost.
- Add simple route selection.
- Track trip purpose: work, food, home.
- Track average travel time.
- Track failed or delayed trips.

Acceptance check:

- Humans no longer teleport.
- Commute distance affects arrival time.
- The prototype reports average commute time.

## Phase 2: Roads, Buses, and Economic Feedback

Goal: make transport infrastructure change human behavior and economic output.

### Week 5: June 8-14, 2026

Outcome: roads affect travel.

- Add road tiles.
- Make road travel faster than non-road travel.
- Add road placement in debug mode or config.
- Compare travel time before and after roads.

Acceptance check:

- Roads measurably reduce commute time.
- The same map can be tested with and without roads.

### Week 6: June 15-21, 2026

Outcome: workplace productivity depends on commuting.

- Add workplace output.
- Make late or missed workers reduce output.
- Add daily production reports.
- Add income for workplace owners as a placeholder concept.

Acceptance check:

- Better access increases productivity.
- Poor transport creates visible economic drag.

### Week 7: June 22-28, 2026

Outcome: food store economy works.

- Add store inventory.
- Add store revenue.
- Add simple food price.
- Add restock placeholder logic.
- Track unmet food demand.

Acceptance check:

- Humans spend money at the food store.
- Store revenue changes daily.
- Hunger reveals access problems.

### Week 8: June 29-July 5, 2026

Outcome: first bus prototype.

- Add bus stops.
- Add one fixed bus route.
- Add route travel time.
- Let nearby humans use the bus if it improves travel time.
- Track bus usage.

Acceptance check:

- Some humans choose the bus.
- Bus access reduces travel time for served areas.
- Bus demand can be measured.

## Phase 3: Debuggability and Playability

Goal: make the prototype understandable enough to tune.

### Week 9: July 6-12, 2026

Outcome: build simulation overlays or reports.

- Add commute time summary.
- Add hunger summary.
- Add employment/productivity summary.
- Add shop demand summary.
- Add transport usage summary.

Acceptance check:

- A player or developer can see what the simulation is doing without reading raw logs.

### Week 10: July 13-19, 2026

Outcome: add basic map interaction.

- Inspect tile contents.
- Inspect a human.
- Inspect workplace output.
- Inspect food store revenue and inventory.
- Inspect bus stop usage.

Acceptance check:

- The player can click or select core entities and understand their state.

### Week 11: July 20-26, 2026

Outcome: make roads placeable.

- Add road placement controls.
- Recalculate travel costs after road changes.
- Keep placement simple.
- Add undo only if easy; otherwise defer.

Acceptance check:

- The player can change road layout and see commute metrics respond.

### Week 12: July 27-August 2, 2026

Outcome: first playable milestone.

- Package the current prototype as Milestone 1.
- Write a short playtest script.
- Capture screenshots.
- Record baseline metrics for 100 humans.
- List the top 10 design problems.

Acceptance check:

- A fresh user can run the prototype and observe transport affecting the economy.

## Phase 4: Scale From 100 to 1,000

Goal: test whether the architecture survives the first scale jump.

### Week 13: August 3-9, 2026

Outcome: add deterministic scenario generation.

- Generate maps from a seed.
- Generate homes, workplaces, and store locations.
- Generate 100 humans from the same seed.
- Save scenario parameters.

Acceptance check:

- The same seed produces the same simulation setup.

### Week 14: August 10-16, 2026

Outcome: create performance benchmarks.

- Add benchmark for 100 humans.
- Add benchmark for 1,000 humans.
- Track tick time.
- Track route calculation cost.
- Track memory use if practical.

Acceptance check:

- Performance can be measured without guessing.

### Week 15: August 17-23, 2026

Outcome: scale to 1,000 humans.

- Increase generated population.
- Identify bottlenecks.
- Reduce unnecessary per-tick work.
- Batch repeated updates where obvious.

Acceptance check:

- 1,000 humans can simulate for multiple days at acceptable speed.

### Week 16: August 24-30, 2026

Outcome: route caching pass.

- Cache common home-to-work costs.
- Cache access to food store.
- Invalidate caches when roads or routes change.
- Compare before and after benchmark results.

Acceptance check:

- Route-related cost is lower or more predictable.

## Phase 5: Better Transport Decisions

Goal: make transport choices more believable without adding too much detail.

### Week 17: August 31-September 6, 2026

Outcome: improve bus route logic.

- Add multiple bus stops on a route.
- Calculate walking access to stops.
- Compare walking-only vs bus-assisted travel.
- Track stop-level boardings.

Acceptance check:

- Bus routes create clear served and underserved areas.

### Week 18: September 7-13, 2026

Outcome: add transport capacity placeholder.

- Add simple bus capacity.
- Add waiting when capacity is exceeded.
- Track denied boardings or wait time.
- Avoid detailed vehicle simulation unless required.

Acceptance check:

- Overloaded routes show measurable service problems.

### Week 19: September 14-20, 2026

Outcome: add commute choice rules.

- Humans choose route by travel time and affordability.
- Add a simple fare if useful.
- Track who cannot afford transport.
- Keep decision-making explainable.

Acceptance check:

- Route choice responds to travel time and money.

### Week 20: September 21-27, 2026

Outcome: transport milestone.

- Create a map with bad transport and good transport versions.
- Compare productivity, hunger, money, and commute time.
- Document what transport changes economically.

Acceptance check:

- The prototype proves that transport shapes economic outcomes.

## Phase 6: Economy Expansion Without Feature Creep

Goal: add enough economy to make transport matter more, without becoming a full life simulator.

### Week 21: September 28-October 4, 2026

Outcome: introduce workplace types.

- Add at least two workplace categories.
- Give each category different wages or output.
- Keep worker behavior unchanged unless necessary.

Acceptance check:

- Different jobs create different income and commute patterns.

### Week 22: October 5-11, 2026

Outcome: introduce shop operating costs.

- Add store expenses.
- Add simple profit.
- Add owner income placeholder.
- Track whether the store is viable.

Acceptance check:

- Shop revenue and costs produce a meaningful profit/loss signal.

### Week 23: October 12-18, 2026

Outcome: add industry placeholder.

- Add one industry type.
- Industry produces value when staffed.
- Industry pays wages.
- Industry owner receives profit.

Acceptance check:

- Industry creates jobs and owner income without adding supply-chain complexity.

### Week 24: October 19-25, 2026

Outcome: economic reports.

- Add daily city income.
- Add wage totals.
- Add shop spending.
- Add owner income.
- Add unmet demand.

Acceptance check:

- The player can understand the economy at a city level.

## Phase 7: City Growth Pressure

Goal: make access influence where the city wants to grow.

### Week 25: October 26-November 1, 2026

Outcome: define access scores.

- Calculate access to jobs.
- Calculate access to food.
- Calculate access to transport.
- Combine into a simple desirability score.

Acceptance check:

- Each tile or zone can report why it is attractive or unattractive.

### Week 26: November 2-8, 2026

Outcome: add housing growth pressure.

- Identify good areas for new homes.
- Add optional automatic home creation.
- Keep growth slow and inspectable.

Acceptance check:

- Homes tend to grow near useful access.

### Week 27: November 9-15, 2026

Outcome: add workplace growth pressure.

- Identify areas where jobs should appear.
- Use access and labor availability.
- Keep workplace spawning simple.

Acceptance check:

- Workplaces favor areas with reachable workers.

### Week 28: November 16-22, 2026

Outcome: city growth milestone.

- Run a 30-day simulation.
- Compare growth on weak and strong transport maps.
- Document emergent patterns.

Acceptance check:

- Transport affects where homes or jobs want to appear.

## Phase 8: Scale From 1,000 to 10,000

Goal: expose architecture problems before the game is too large to change.

### Week 29: November 23-29, 2026

Outcome: benchmark 10,000 humans.

- Run the simulation at 10,000 humans.
- Identify memory and CPU bottlenecks.
- Document the top bottleneck.

Acceptance check:

- There is a clear performance profile for 10,000 humans.

### Week 30: November 30-December 6, 2026

Outcome: data layout review.

- Review human storage.
- Review route storage.
- Review economy event storage.
- Replace obviously expensive structures.

Acceptance check:

- Core simulation data is organized for batch updates.

### Week 31: December 7-13, 2026

Outcome: event queue pass.

- Move low-frequency decisions to scheduled events.
- Avoid evaluating every human every tick.
- Separate daily, hourly, and immediate work.

Acceptance check:

- The simulation does less unnecessary work per tick.

### Week 32: December 14-20, 2026

Outcome: 10,000-human milestone.

- Run a multi-day 10,000-human simulation.
- Record performance.
- Record economic and transport metrics.
- Document remaining scale risks.

Acceptance check:

- 10,000 humans is measurable, stable, and not mysterious.

## Phase 9: User Experience and Game Feel

Goal: make the simulation readable and satisfying.

### Week 33: December 21-27, 2026

Outcome: improve visual feedback.

- Make roads, homes, workplaces, stores, and stops visually distinct.
- Show movement or activity in a simple way.
- Avoid decorative UI that hides the simulation.

Acceptance check:

- The player can understand the map at a glance.

### Week 34: December 28, 2026-January 3, 2027

Outcome: add charts or trend panels.

- Commute time over time.
- Productivity over time.
- Hunger over time.
- Shop revenue over time.
- Bus usage over time.

Acceptance check:

- The player can see whether interventions improved the city.

### Week 35: January 4-10, 2027

Outcome: improve inspection tools.

- Add entity search or cycling if useful.
- Improve human trip display.
- Improve workplace and shop panels.
- Add clear labels for bottlenecks.

Acceptance check:

- Debugging the city feels like playing the game, not reading logs.

### Week 36: January 11-17, 2027

Outcome: second playable milestone.

- Package a build.
- Run a structured playtest.
- Capture screenshots.
- Record usability problems.
- Cut confusing features.

Acceptance check:

- Someone else can understand the goal and improve a small city.

## Phase 10: Cars and Road Pressure

Goal: introduce personal transport carefully, without simulating traffic too early.

### Week 37: January 18-24, 2027

Outcome: car ownership placeholder.

- Give some humans access to cars.
- Cars reduce travel time on road networks.
- Add operating cost or affordability if simple.
- Track car commute share.

Acceptance check:

- Cars change transport choices and money outcomes.

### Week 38: January 25-31, 2027

Outcome: road load model.

- Add road usage counts.
- Add simple congestion penalty from load.
- Avoid detailed lane simulation.
- Show overloaded roads.

Acceptance check:

- Too many car trips can reduce road performance.

### Week 39: February 1-7, 2027

Outcome: bus vs car tradeoff.

- Compare cost, time, and capacity.
- Make bus useful in dense areas.
- Make cars useful in sparse areas.

Acceptance check:

- Transport modes have distinct roles.

### Week 40: February 8-14, 2027

Outcome: road pressure milestone.

- Run scenarios with mostly walking, bus-focused, and car-heavy cities.
- Compare productivity and congestion.
- Document mode tradeoffs.

Acceptance check:

- Transport policy produces different economic geography.

## Phase 11: Toward 100,000

Goal: design the final scale strategy before trying to brute-force it.

### Week 41: February 15-21, 2027

Outcome: level-of-detail simulation design.

- Define fully simulated humans.
- Define simplified humans.
- Define aggregated population groups.
- Define when agents move between detail levels.

Acceptance check:

- There is a written plan for representing 100,000 people without updating each one expensively every tick.

### Week 42: February 22-28, 2027

Outcome: population grouping prototype.

- Group similar humans by home area, workplace area, and need state.
- Simulate group-level commuting demand.
- Compare group output with individual output.

Acceptance check:

- Aggregated demand produces believable results.

### Week 43: March 1-7, 2027

Outcome: 50,000-human stress test.

- Generate a large scenario.
- Use batching and aggregation where available.
- Measure performance and memory.
- Identify unacceptable systems.

Acceptance check:

- The project has honest data about whether the current architecture can move toward 100,000.

### Week 44: March 8-14, 2027

Outcome: 100,000 representation test.

- Represent 100,000 humans or population units.
- Run a short simulation.
- Record what is individual, grouped, cached, or approximated.
- Document compromises.

Acceptance check:

- The project can either represent 100,000 people, or clearly explains what must change before it can.

## Phase 12: Consolidation and Direction

Goal: turn prototypes into a coherent next development plan.

### Week 45: March 15-21, 2027

Outcome: architecture cleanup.

- Remove dead experiments.
- Clarify module boundaries.
- Improve naming.
- Update docs to match reality.

Acceptance check:

- The codebase is understandable enough to continue for another year.

### Week 46: March 22-28, 2027

Outcome: save/load plan or prototype.

- Decide save format.
- Save core simulation state.
- Load and continue a scenario.
- Keep compatibility simple.

Acceptance check:

- A prototype city can be saved and restored.

### Week 47: March 29-April 4, 2027

Outcome: scenario goals.

- Add one or two measurable objectives.
- Examples: reduce average commute, raise productivity, reduce hunger, increase store viability.
- Avoid campaign complexity.

Acceptance check:

- The prototype has a reason to play beyond observing the simulation.

### Week 48: April 5-11, 2027

Outcome: balancing pass.

- Tune wages.
- Tune hunger rate.
- Tune travel speeds.
- Tune productivity penalties.
- Tune bus and car tradeoffs.

Acceptance check:

- The small city produces understandable cause and effect.

### Week 49: April 12-18, 2027

Outcome: public demo preparation.

- Improve README.
- Add screenshots.
- Add run instructions.
- Add known limitations.
- Create a short demo scenario.

Acceptance check:

- A curious developer can clone the repo and run the prototype.

### Week 50: April 19-25, 2027

Outcome: final playtest for this cycle.

- Run fresh playthroughs.
- Record friction.
- Fix only high-impact issues.
- Avoid new systems.

Acceptance check:

- The demo works without hand-holding.

### Week 51: April 26-May 2, 2027

Outcome: write year-one review.

- Summarize what was built.
- Summarize what was cut.
- Summarize scale results.
- Identify the strongest gameplay loop.
- Identify the biggest technical risk.

Acceptance check:

- The next direction is based on evidence, not only ambition.

### Week 52: May 3-9, 2027

Outcome: choose year-two direction.

- Decide whether to deepen economy, transport, city growth, performance, or presentation.
- Create a new roadmap.
- Archive outdated assumptions.
- Tag or release the year-one prototype if appropriate.

Acceptance check:

- The project has a clear next phase.

## Current Milestone Targets

These are not strict dates. They are sequencing targets for a long project.

- Milestone A: docs and architecture agree on Rust core plus Unreal frontend.
- Milestone B: headless Rust simulation runs 100 humans through work, food, wages, hunger, and daily metrics.
- Milestone C: primitive Unreal scene renders Rust state with play, pause, step, and metrics.
- Milestone D: roads and bus access visibly change commute time and business productivity.
- Milestone E: first business financials exist for workplace and food store.
- Milestone F: 1,000 represented humans benchmarked with route caching and summaries.
- Milestone G: player land ownership and a simple player-owned shop or farm prototype.
- Milestone H: vehicle classes and simplified fuel consumption prototype.
- Milestone I: imported fuel chain prototype with tanker, port, depot, station, and transport effects.
- Milestone J: flooding or brownout prototype that disrupts transport, business output, and household welfare.
- Milestone K: governance/policy prototype with costs, tradeoffs, and measurable social effects.
- Milestone L: regional interconnectivity prototype with ports, farms, and inter-city/island logistics.

## Archived Monthly Milestones

- June 2026: humans commute, work, eat, earn, and spend.
- July 2026: roads and buses affect productivity and hunger.
- August 2026: first playable prototype with readable reports.
- September 2026: 1,000-human scale is tested and optimized.
- October 2026: basic industries, shops, wages, and owners exist.
- November 2026: city growth pressure responds to transport access.
- December 2026: 10,000-human scale is measured.
- January 2027: prototype becomes easier to inspect and play.
- February 2027: cars and road pressure are introduced carefully.
- March 2027: 50,000 to 100,000 representation strategy is tested.
- April 2027: prototype is consolidated into a public demo.
- May 2027: year-one review and next roadmap.

## Backlog Rules

Use these rules when deciding what to build.

- If it does not affect simulation behavior, inspectability, scalability, or visual readability, delay it.
- If it does not affect transport demand, money, productivity, hunger, access, prices, business financials, land use, fuel, utilities, governance, or social pressure, delay it.
- If it cannot be measured, define the metric first.
- If it slows the simulation dramatically, prototype it separately.
- If it creates UI confusion, simplify the system before adding more controls.
- If an LLM proposes a large system, ask for the smallest testable version.
- If a feature belongs to a later stage, document it and return to the current milestone.

## Definition of Done

A feature is done only when:

- It runs in the prototype.
- It has at least one visible or measurable effect.
- It can be inspected through logs, UI, charts, or reports.
- It does not break deterministic scenarios.
- It is documented if it changes the design.
- It has a known scaling risk or a benchmark if it touches core simulation work.

## LLM Prompt Patterns

Useful prompts for this project:

- "Given this simulation design, what is the smallest implementation that proves the idea?"
- "Find performance risks if this system scales from 100 to 100,000 agents."
- "Write tests for this simulation behavior, including edge cases."
- "Review this code for hidden per-tick work."
- "Suggest a data-oriented representation for these entities."
- "Summarize this prototype result into a design note."
- "What feature creep does this proposed system introduce?"
- "What metrics would prove this system is working?"

## Stop Doing List

Avoid these until the core loop is strong:

- Detailed family simulation.
- Individual personalities.
- Complex politics.
- Deep real estate markets.
- Many goods types.
- Detailed vehicle physics.
- Full traffic lane simulation.
- Full fuel import logistics.
- Player enterprise management beyond fixed test entities.
- Detailed disasters before commute, economy, and business financials are inspectable.
- Multiplayer.
- Modding tools.
- Decorative visual polish that does not improve readability, even in Unreal.

The project is ambitious enough. The first executable phase should prove that transport, work, spending, hunger, productivity, and business financials can create an interesting simulation at small scale while preserving a path to land ownership, fuel logistics, disasters, governance, regional systems, and high-detail Unreal visualization.
