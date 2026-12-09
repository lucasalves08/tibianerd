# Spec Delta: Party Finder

Status: implemented · Created: 2026-11-04 · Pages: `/tools/party/`, `/tools/party/group/<id>/`, `/account/`,
`/privacidade`
Migrated from Spec Kit on 2026-12-08; the original is in git history at commit `975892c`, folder `specs/006-party-finder/`.

## Objective

A player wants people on the same world who can share experience with them, for a hunt or a boss, and a simple way
to talk to them once the party forms.

## Current Behavior

Before this spec, the site had no login and no way to find a party.

## New Behavior

1. **(P1) Register a character.** The player signs in with Discord and registers a character with world, vocation
   and level.
2. **(P1) Look for a party.** The player publishes an ad saying when they want to hunt, and sees the people on the
   same world who can share experience with them.
3. **(P2) Contact a player.** The player asks to join an ad. When the owner accepts, each side sees the other's
   Discord.
4. **(P2) Keep the list clean.** A player reports an abusive ad, and the maintainer can remove it.
5. **(P2) Find help for a boss.** A player publishes an ad for a boss, and anyone on the same world sees it at any
   level.

- Given a visitor without login, when they open the finder, then they can read the ads but not publish.
- Given a level 967 Paladin on Solarian in RubinOT, when the list appears, then it shows only ads from that server
  and world, from levels 645 to 1450.
- Given an ad past its time, when the list appears, then the ad is gone.
- Given a player deletes their account, when the deletion ends, then their characters and ads are gone.

## Success Criteria

- **FR-001**: Login uses Discord and no other tool needs it.
- **FR-002**: Users can add, edit and remove their characters.
- **FR-003**: Ads expire on their own.
- **FR-004**: The list shows only real ads and never implies activity that does not exist.
- **FR-005**: The list filters by world, level and vocation.
- **FR-006**: Users can report an ad. Each character has at most one ad of each kind, with at most 4 ads per account.
- **FR-007**: Users can delete their account and data.
- **FR-008**: The site publishes a privacy page before login goes live.
- **FR-009**: An ad says if it looks for a hunt or a boss, and a boss ad carries a message, since players name
  bosses and rotations in their own words.
- **FR-010**: Players ask to join an ad, and the Discord of each side stays hidden until the owner accepts.
- **FR-011**: Any group member can open a private Discord room for the group.
  - Members outside the TibiaNerd server stay out until the room is opened again.
  - Opening it takes the member to the Discord app, with a browser link as a fallback, and mentions the members who
    are not in the room, at most once every 5 minutes.
  - A member outside the server sees the option to join instead of the room, and the page looks again when they
    come back to it. Joining asks for the member's consent on Discord, uses it once and forgets it; the server
    invite stays as an alternative.
  - The room opens through an invite to its voice channel when Discord gives one. Discord has no way for a site to
    connect someone to voice, so a public lobby voice channel holds who is waiting, and opening the room moves the
    group's members from it. Members in any other voice channel stay where they are.
- **FR-011a**: Open party and group pages show changes made by other players within 15 seconds, without a reload.
- **FR-012**: The first accepted request creates a group with its own page, shared by all members, that outlives the
  ad and goes away 7 days after its last hunt.
- **FR-013**: Any group member can paste a Party Hunt Analyser and see who pays whom. Only the member who pasted a
  hunt or the leader can remove it.
- **FR-014**: Only group members see the Discord of each member and the hunts. Members can leave, and the leader can
  remove members or close the group.
- **SC-001**: A signed-in player publishes an ad in under a minute on a phone.
- **SC-002**: The page works at 375 px with no horizontal scrolling.

Verified by `src/domain/characters.test.ts`, `partyFinder.test.ts`, `partyShare.test.ts`, `partyHunt.test.ts`,
`partyRooms.test.ts` (all in `src/domain/`), `e2e/party.spec.ts` and `e2e/account.spec.ts`.

## Decisions

Product choices recorded in the original spec (2026-11-04 to 2026-11-05), kept with the reasons given there:

- **Ads last 12 hours.** A product choice that can change with real use.
- **Characters are verified.** The server fetches a character by name; the owner proves it with a code in the
  character comment. Only verified characters change a Discord nickname or roles. A verified character cannot be
  registered by another account, and unverified copies are removed.
- **Discord rooms.** Party rooms are private voice channels (which also have text chat) in the Parties category,
  deleted after 7 days without messages or voice. The server keeps at most 50 rooms; at the limit, the room unused
  for longest gives way, and a room with people in voice never does. Rooms are reviewed when a new room is created,
  since the site has no scheduled job yet.
- **Opening a room** sets each member's nickname to the character name, adds roles for server, vocation and world,
  and posts a first message that sums up the group: goal, note, vocations and world.
- **Hunt suggestions are not the core.** RubinOT has a free in-game Huntfinder with solo, duo and party filters.

## Boundaries

- **In:** every world of Tibia and RubinOT, with data from each kept apart. Vesperia (the maintainer's world) is
  seeded first. Verified players can apply their character to the Discord server without a party.
- **Assumptions:**
  - Character data comes from TibiaData for Tibia and from the public character search of RubinOT, only when a
    signed-in player asks.
  - The 2/3 level rule comes from Tibia Global, and the maintainer confirmed RubinOT uses the same rule.
