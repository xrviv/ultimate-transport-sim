# Humans

Humans are the base agents of the simulation. In the first prototype they create transport demand, labor supply, food demand, wages, spending, hunger, and commute pressure. Over time they may also create household formation, migration pressure, service demand, political dissatisfaction, informal adaptation, and social behavior.

## Initial Human Model

Each human has:

- Home tile.
- Workplace tile.
- Money.
- Hunger.

## Daily Behavior

Humans should attempt to:

1. Travel from home to work.
2. Earn money if they can reach work.
3. Visit the food store when hunger is high enough.
4. Return home.

## Abstraction Rules

Humans should be detailed enough to create demand and economic pressure, but abstract enough for the current simulation scale. The first prototype should avoid expensive per-agent complexity that does not affect commuting, food access, wages, productivity, or system feedback. Later prototypes can add more human detail when it produces meaningful effects at city scale.

## Useful Metrics

- Average commute time.
- Missed work due to travel friction.
- Hunger distribution.
- Money distribution.
- Trips per day by purpose.
- Unserved transport demand.
- Household affordability.
- Service access.
- Migration pressure.
- Social stress.
