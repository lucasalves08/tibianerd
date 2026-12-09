# Spec Delta: Monster Lookup

Status: implemented · Created: 2026-11-04 · Page: `/tools/monsters`
Migrated from Spec Kit on 2026-12-08; the original is in git history at commit `975892c`, folder `specs/002-monster-lookup/`.

## Objective

A player hunting a creature wants its hit points, resistances and the elemental charm that hurts it most, without
reading a whole wiki page.

## Current Behavior

Before this spec, the site had no creature lookup.

## New Behavior

1. **(P1) Look up a creature.** The player searches a creature and sees its hit points, resistances and the best
   elemental charm.
   - Given the page is open, when the player searches "dragon lord", then the creature appears in the results.
   - Given a selected creature, when the details appear, then the tool shows hit points, 7 resistances and the
     elemental charm with the highest damage.
   - Given a selected creature, when the player copies the page link, then the link opens the same creature.

**Edge cases:** no creature matches → say so. Several elements tie → show every charm that ties. A creature immune
to every element → say no elemental charm works.

## Success Criteria

- **FR-001**: Users can search creatures by name, ignoring accents and case.
- **FR-002**: The tool shows hit points and the 7 damage modifiers.
- **FR-003**: The tool shows the best elemental charms and links to the charm optimizer.
- **FR-004**: The selected creature is in the page link.
- **FR-005**: The tool states that data covers Tibia Global, with source and review date.
- **SC-001**: A player finds a creature in under 15 seconds on a phone.
- **SC-002**: The page works at 375 px with no horizontal scrolling.

Verified by `src/domain/bestiaryInfo.test.ts`, `src/domain/charmOptimizer.test.ts` and `e2e/monsters.spec.ts`.

## Boundaries

- **In:** creatures with a Bestiary entry only, because charms need one.
- **Out:** bosses, in this version.
- **Assumptions:** Overpower and Overflux depend on the character, so they appear only as a note.
