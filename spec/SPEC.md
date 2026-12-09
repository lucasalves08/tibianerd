# Spec: TibiaNerd

## Objective

Tools for Tibia players in Brazilian Portuguese that answer one question each, fast, on a phone: what it takes to
train a skill, how to hurt a creature, what an imbuement costs, where to hunt, who to hunt with and how a hunt went.
Tools work without sign-up; login exists only where an identity is needed (characters, party ads, saved sessions).

## Features

| Spec | Feature | Page | Status |
| --- | --- | --- | --- |
| [SPEC-001](SPEC-001-exercise-calculator.md) | Exercise weapon calculator | `/tools/exercise` | implemented |
| [SPEC-002](SPEC-002-monster-lookup.md) | Monster lookup | `/tools/monsters` | implemented |
| [SPEC-003](SPEC-003-imbuements.md) | Imbuement costs | `/tools/imbuements` | implemented |
| — | Charm optimizer (built without a spec) | `/tools/charms` | implemented |
| [SPEC-005](SPEC-005-hunting-places.md) | Hunting places | `/tools/hunting-places` | implemented |
| [SPEC-006](SPEC-006-party-finder.md) | Party finder with Discord | `/tools/party/` | implemented |
| [SPEC-007](SPEC-007-hunt-sessions.md) | Hunt sessions | `/tools/hunts/` | implemented |

There is no SPEC-004: it was a Bestiary tracker, dropped and folded into the monster lookup (commit `7a98522`).
New specs take the next free number.

## Success Criteria

- Each tool gives its first answer in under a minute on a phone, at 375 px with no horizontal scrolling.
- Every screen with game data says which server it covers, with source and review date.
- Results match the references named in each spec.

## Tech Stack, Commands, Style, Testing, Boundaries

See [AGENTS.md](../AGENTS.md). It holds the rules and the numbered principles that specs cite; this file does not
repeat them.
