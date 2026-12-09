# Spec Delta: Exercise Weapon Calculator

Status: implemented · Created: 2026-11-04 · Page: `/tools/exercise`
Migrated from Spec Kit on 2026-12-08; the original files (plan, research, data model, page contract, tasks) are in
git history at commit `975892c`, folder `specs/001-exercise-calculator/`.

## Objective

A Tibia Global player wants to raise a skill and needs to know what it takes: how many exercise weapons of each
type, the total gold or Tibia Coin cost, and how long the training lasts. This is the question that brings players
to the tool, so the first answer (charges, cost, time) must work on its own; buying advice and bonuses come on top.

Input from the maintainer: "Exercise weapon calculator for Tibia Global players. A player enters vocation, skill
type, current skill level, percent left to the next level, target skill level and options that change training
speed, and sees how many exercise weapons of each type they need, the total gold or Tibia Coin cost, and how long
it takes."

## Current Behavior

Before this spec, the home page listed the calculator as unavailable.

## New Behavior

1. **(P1) See what it takes to reach a skill.** The player picks vocation and skill, enters current level, percent
   left and target level, and sees charges, weapons, gold, Tibia Coins and time.
   - Given a Knight with melee 110 and 100% left, when the target is 120, then the tool shows the charges,
     weapons, gold, Tibia Coins and time for that training.
   - Given a complete form, when the player changes any value, then the result updates without a submit step.
   - Given a skill in progress, when the percent left changes, then the result counts only the remaining part of
     the current level.
2. **(P2) Choose how to buy the weapons.** The tool shows the amount using only Exercise, only Durable or only
   Lasting weapons, plus a suggested mix that starts with the largest weapons.
   - Given 2,000 charges are needed, when the result appears, then the suggested mix is 1 Durable and 1 Exercise.
   - Given any result, when the player reads a weapon option, then it shows quantity, gold and Tibia Coins.
3. **(P3) Include training bonuses.** Loyalty, private dummy and double skill event reduce the amount.
   - Given a result, when the private dummy is on, then charges drop as if each charge were worth 10% more.
   - Given a result, when the double skill event is on, then charges drop as if each charge were worth twice as much.
   - Given levels entered as shown in the game, when a loyalty bonus is chosen, then charges drop by that bonus.

**Edge cases:** target at or below current level → explain, no result. Percent left outside 0.01–100 → explain the
range. Empty field → say what is missing, never a result of zero. Target above the supported range → explain the
limit. Every vocation and skill pair uses its own rate. Large numbers use thousands separators; long durations
appear in days and hours. Charges and weapons round up (a player cannot buy part of a charge).

**Page contract:**

| Label | Control | Default |
| --- | --- | --- |
| Vocação | Choice of 5 vocations | Knight |
| Skill | Choice limited by vocation | First available |
| Skill atual | Number, as shown in the game | Empty |
| % restante | Number from 0.01 to 100 | 100 |
| Skill desejada | Number, as shown in the game | Empty |
| Loyalty | Choice from 0% to 50% | 0% |
| Dummy privado | Checkbox | Off |
| Evento de skill em dobro | Checkbox | Off |

Outputs: charges, training time, suggested mix with gold and Tibia Coins; the same values for each weapon alone;
a note that levels are the ones shown in the game, with loyalty; data scope, source and review date. Invalid input
shows a message linked to its field. Changing vocation keeps the skill when available, or picks the first one.

## Success Criteria

- **FR-001**: Users can choose a vocation: Knight, Paladin, Sorcerer, Druid or Monk.
- **FR-002**: Users can choose a skill available to that vocation: Knight melee, shielding or magic; Paladin distance
  or magic; Sorcerer and Druid magic; Monk fist or magic.
- **FR-003**: Users enter the current level as shown in the game, the percent left and the target level.
- **FR-004**: The tool shows the total charges needed, rounded up.
- **FR-005**: The tool shows quantity, gold and Tibia Coins using only Exercise, only Durable and only Lasting weapons.
- **FR-006**: The suggested mix uses as many Lasting as fit, then as many Durable as fit, then Exercise for the rest.
- **FR-007**: The tool shows the total training time, at one charge every 2 seconds.
- **FR-008**: Users can turn on a private dummy bonus of 10%.
- **FR-009**: Users can turn on a double skill event and choose a loyalty bonus from 0% to 50%, in steps of 5%.
- **FR-010**: The result updates as values change, with no submit step.
- **FR-011**: The tool validates input and explains each problem in Brazilian Portuguese.
- **FR-012**: The tool works without login and remembers the last values in the same browser when storage is available.
- **FR-013**: The tool states that its data covers Tibia Global, with source and review date.
- **FR-014**: The tool states the assumptions used in the result.
- **FR-015**: The home page links to the tool and no longer labels it as unavailable.
- **SC-001**: A player gets a result in under 30 seconds on a phone.
- **SC-002**: Charges match TibiaPal and the TibiaWatch Tibia Global table within 1% in the reference scenarios.
- **SC-003**: The result updates with no perceptible delay after each change.
- **SC-004**: The tool works at 375 px wide with no horizontal scrolling.
- **SC-005**: Every invalid input from the edge cases shows a clear message, never a misleading result.

Verified by `src/domain/exerciseCalculator.test.ts` (formulas, reference results) and `e2e/exercise.spec.ts` (page).

## Decisions

Reviewed on 2026-11-04. Sources at the end.

- **R1. Skill formula.** Points for one level are `A × b^(skill − c)`: `c` is 0 for magic and 10 for other skills;
  `A` is 1600 magic, 50 melee and fist, 30 distance, 100 shielding. Reason: TibiaWiki's formula reproduces the
  TibiaWatch Tibia Global table. Rejected: Bred World, which uses RubinOT rates.

  | Vocation | Pair | b |
  | --- | --- | --- |
  | Knight | Melee / Shielding | 1.1 |
  | Knight | Magic | 3.0 |
  | Paladin | Distance | 1.1 |
  | Paladin | Magic | 1.4 |
  | Sorcerer, Druid | Magic | 1.1 |
  | Monk | Fist | 1.1 |
  | Monk | Magic | 1.25 |

- **R2. Points per charge.** Melee and fist 7.2, distance 4.32, shielding 14.4, magic 600. Reason: TibiaWiki and
  TibiaPlan agree and the results match the references. Rejected: 2.16 distance hits per charge (blood hits only).
- **R3. Reference results.** TibiaWatch (no bonuses, 100% left): Knight melee 110→120 publishes 1,525,600 charges,
  formula 1,525,191; Druid magic 110→120 1,519,400 vs 1,519,088; Paladin distance and Monk fist 100→110 588,300 vs
  588,028. TibiaPal (Exercise weapons alone) differs by at most 0.4%, inside the 1% criterion; TibiaWatch stays
  closer to TibiaWiki's 7.2 / 4.32 / 14.4, so those stay.
- **R4. Prices.** Gold 434,028 / 1,562,500 / 12,500,000; Tibia Coins 25 / 90 / 720. Reason: TibiaDaily reports
  CipSoft's 25% increase on 2026-10-06, and TibiaPal uses the same prices. Rejected: older TibiaWiki/TibiaWatch prices.
- **R5. Bonuses.** Private dummy ×1.1, double skill event ×2, loyalty ×(1 + bonus), all multiplied, with levels as
  shown in the game. Reason: matches TibiaPal (3,039 base; 2,762 dummy; 1,520 event; 1,381 both; 2,762 with 10%
  loyalty; 2,026 with 50%). The loyalty rule is inferred, not official, and is stated on screen.
- **R6. Hand-curated data.** These values live in one data file (`src/data/exerciseWeapons.ts`) with sources and
  review date, instead of a generating script: no source offers them in a usable format, and a script would add
  more risk than the values. Exception to AGENTS.md, principle III.

## Boundaries

- **In:** Tibia Global only; data source and review date on screen.
- **Out:** Daily Reward training weapons. Other servers come later with their own data — for RubinOT, TibiaWatch
  lists 10x up to skill 80, 7x up to 100, 4x up to 120, 2x after, plus 10% VIP and 10% dummy (this explains the
  Bred World result of 380,000 charges for Knight melee 110→120).
- **Assumptions:** each charge lasts 2 seconds; Exercise, Durable and Lasting have 500, 1,800 and 14,400 charges
  (TibiaWiki).

Sources: https://tibia.fandom.com/wiki/Formulae · https://tibia.fandom.com/wiki/Exercise_Weapons ·
https://tibia.fandom.com/wiki/Loyalty_System · https://tibiawatch.com/calculators/exercise-weapons ·
https://tibiadaily.com/exercise-weapons-are-getting-more-expensive-again/ ·
https://tibiaplan.com/guides/tibia-exercise-weapons/ · https://tibiapal.com/exercise
