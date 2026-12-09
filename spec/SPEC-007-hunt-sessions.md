# Spec Delta: Hunt Sessions

Status: implemented · Created: 2026-11-06 · Page: `/tools/hunts/`
Migrated from Spec Kit on 2026-12-08; the original is in git history at commit `975892c`, folder `specs/007-hunt-sessions/`.

## Objective

A player wants to read a Hunt Analyser session per hour without losing the real values, and to compare the average
of each hunt over time.

## Current Behavior

Before this spec, the site could split a Party Hunt Analyser inside a group (SPEC-006, FR-013), but had no page for a
player's own sessions.

## New Behavior

1. **(P1) Read a session.** The player pastes a session from the Hunt Analyser and sees what they did per hour,
   without losing the real values of the session.
2. **(P2) Keep a history.** A signed-in player saves sessions with a character, a hunt name and a formation, and
   compares the average of each hunt.

- Given a session of 1 hour or more, when it is pasted, then the rates appear as a real average.
- Given a session from 10 to 59 minutes, when it is pasted, then the rates appear as a projection, next to the real
  values.
- Given a session under 10 minutes, when it is pasted, then only the real values appear.
- Given the same session twice, when it is saved again, then the player is told it is already there.

## Success Criteria

- **FR-001**: Reading a session needs no login.
- **FR-002**: Rates use the values given by the game when they exist.
- **FR-003**: Durations come from the start and end of the session, because the session length is cut to the minute.
- **FR-004**: Players can switch between Raw XP and XP, starting on Raw. Time per level always uses XP.
- **FR-004a**: A session belongs to a character: the only one the player has, or the one they choose. Estimates use
  the level of that character.
- **FR-004b**: Once a session is read, the paste box gives way to the result, with a way to paste another. Saving
  confirms that it worked and opens the saved session.
- **FR-004c**: Saved sessions start closed in a row with their rates, and open and close on a click. The Raw and XP
  choice applies to the whole page.
- **FR-004d**: Rare drops come from the loot rarity of TibiaWiki, counting an item only when no creature killed in
  the session drops it more often.
- **FR-005**: Saved sessions are private, and the pasted text is not kept.
- **FR-006**: The average of a hunt divides totals by total time, and appears only for a hunt with more than one
  session.

Verified by `src/domain/parseHuntLog.test.ts`, `huntSession.test.ts`, `rareDrops.test.ts` (all in `src/domain/`)
and `e2e/hunt-sessions.spec.ts`.

## Boundaries

- **Later — FR-007:** public sessions, by the player's choice for each session.
