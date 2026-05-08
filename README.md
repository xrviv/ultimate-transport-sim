# Ultimate Transport Sim

Current Status: Early Concept / Prototype Planning

Ultimate Transport Sim is an OpenTTD-inspired transport and economy simulation where people are simulated agents instead of abstract passenger counts. The initial goal is not a full life simulator. It is a focused prototype where homes, jobs, food needs, wages, commuting time, and transport networks interact to create believable city growth and economic pressure.

<img width="1402" height="1122" alt="image" src="https://github.com/user-attachments/assets/e238e840-aa3c-4b6c-b3e9-095c24cf1563" />


The project explores how infrastructure shapes economic geography: roads and buses should reduce travel time, expand practical job access, improve productivity, and change where people want to live and work.

## Design Pillars

- Macro believable, micro abstracted.
- Infrastructure and economics first.
- Humans exist mainly to generate realistic transport demand.
- Transport networks should visibly affect productivity and land use.
- Avoid feature creep until the core commuting and economy loop works.

## Prototype Scope

- Simple tile-based map.
- 100 humans at startup.
- Each human has a home, workplace, money, and hunger.
- One food store initially.
- Roads and buses reduce travel time.
- Transport infrastructure affects economic productivity.
- Emergent commuting and city growth are the main focus.
- Life simulation remains intentionally abstract.

## Inspirations

- OpenTTD
- SimCity 4
- Cities: Skylines
- Workers & Resources: Soviet Republic
- Factorio

## Repository Layout

- `docs/` contains design notes for the core simulation systems.
- `prototypes/` contains experiments and throwaway playable tests.
- `screenshots/` stores images from prototypes and development builds.
- `references/` captures influences, comparisons, and research notes.
