# Spec Delta: Imbuement Costs

Status: implemented · Created: 2026-11-04 · Page: `/tools/imbuements`
Migrated from Spec Kit on 2026-12-08; the original is in git history at commit `975892c`, folder `specs/003-imbuements/`.

## Objective

A player wants to know what an imbuement needs and what it costs per hour, and whether buying items or paying Gold
Tokens is cheaper.

## Current Behavior

Before this spec, the site had no imbuement tool.

## New Behavior

1. **(P1) See what an imbuement needs.** The player chooses an imbuement and a tier, and sees the items, the shrine
   fee and where it can be used.
2. **(P2) Compare the cost.** The player enters market prices and sees the total cost per use and per hour. For
   Strike, Vampirism and Void, they also compare buying items with Gold Tokens.
   - Given Powerful Scorch, when the page shows the items, then it lists 25 Fiery Heart, 5 Green Dragon Scale and
     5 Demon Horn, and a 250,000 gold fee.
   - Given every price is filled, when the total appears, then it adds the items and the fee, and shows the cost
     per hour over 20 hours.
   - Given a price is missing, when the total would appear, then the tool says which price is missing.
   - Given Powerful Void with prices, when the player enters the Gold Token price, then the tool shows the cheaper
     option.

## Success Criteria

- **FR-001**: Users can choose any of the 24 imbuements and its 3 tiers.
- **FR-002**: The tool shows effect, items, amounts, shrine fee and valid equipment.
- **FR-003**: The tool adds market prices and the fee, and shows the cost per hour.
- **FR-004**: The tool compares with Gold Tokens only for Strike, Vampirism and Void.
- **FR-005**: The tool remembers prices on the same browser when storage is available.
- **FR-006**: The tool states that data covers Tibia Global, with source and review date.
- **SC-001**: A player gets the cost of an imbuement in under 1 minute on a phone.
- **SC-002**: The page works at 375 px with no horizontal scrolling.

Verified by `src/domain/imbuementCost.test.ts` and `e2e/imbuements.spec.ts`.

## Boundaries

- **Out:** Imbuement Scrolls, in this version.
- **Assumptions:**
  - Market prices change by world, so the player enters them.
  - Shrine fees are 7,500, 60,000 and 250,000 gold, from TibiaWiki.
  - Yana trades items for 2, 4 or 6 Gold Tokens per tier. This comes from community answers and is stated on
    screen as something to confirm.
  - Each imbuement lasts 20 hours of use.
