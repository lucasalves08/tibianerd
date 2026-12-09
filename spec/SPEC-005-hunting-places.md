# Spec Delta: Hunting Places

Status: implemented · Created: 2026-11-04 · Page: `/tools/hunting-places`
Migrated from Spec Kit on 2026-12-08; the original is in git history at commit `975892c`, folder `specs/005-hunting-places/`.

## Objective

A player wants to know where to hunt at their level, and which damage type works best there.

## Current Behavior

Before this spec, the site had no hunting place list.

## New Behavior

1. **(P1) Find a spot.** The player enters vocation and level, and sees the hunting places open to them, strongest
   first.
2. **(P2) Narrow the list.** The player filters by city, name or the damage type that works best on the creatures of
   the spot.
   - Given a level 967 Paladin, when the list appears, then it shows spots with a minimum level up to 967, with the
     highest first.
   - Given a spot, when it appears, then it shows city, minimum level, creatures and the best damage type.
   - Given the player picks fire, when the list updates, then every spot has fire as a best damage type.

## Success Criteria

- **FR-001**: Users can choose a vocation and enter a level.
- **FR-002**: Users can filter by city, name and best damage type.
- **FR-003**: The tool calculates the best damage type from the average resistances of the spot's creatures.
- **FR-004**: Each spot links to its TibiaWiki page.
- **FR-005**: The tool states that data covers Tibia Global, with source and review date.
- **FR-006**: A spot with a Tibia Route guide links to it.
- **SC-001**: A player finds spots for their level in under 30 seconds on a phone.
- **SC-002**: The page works at 375 px with no horizontal scrolling.

Verified by `src/domain/huntFinder.test.ts` and `e2e/hunts.spec.ts`.

## Boundaries

- **Out:** experience and profit, until players feed them with their own hunts.
- **Later:** a hand-picked list from the maintainer, as a highlight.
- **Assumptions:**
  - Data comes from TibiaWiki under CC-BY-SA.
  - Tibia Route adds levels, creature lists and guide links, credited on the page and kept in their own file so
    they can be removed.
  - Knight levels also serve Monks, because TibiaWiki has no separate Monk field.
  - Sorcerers and Druids share the mage level.
  - The wiki level is a minimum recommendation, not a rule of the game.
