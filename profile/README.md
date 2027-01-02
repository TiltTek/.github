<div align="center">

# Tilttek

### Game and gamification tools for PHP and Symfony
*Les outils de jeu et de ludification pour PHP et Symfony*

[![Licence: MIT](https://img.shields.io/badge/licence-MIT-blue)](https://opensource.org/license/mit)
[![PHP 8.5+](https://img.shields.io/badge/PHP-8.5%2B-777BB4?logo=php&logoColor=white)](https://www.php.net)
[![Symfony 8.2+](https://img.shields.io/badge/Symfony-8.2%2B-000000?logo=symfony&logoColor=white)](https://symfony.com)
[![tilttek.com](https://img.shields.io/website?url=https%3A%2F%2Ftilttek.com&label=tilttek.com)](https://tilttek.com)

**[English](#what-tilttek-is)** · **[Français](#version-française)**

</div>

---

## What Tilttek is

**Tilttek makes a site more playful without every site reinventing the game.** It is the family of game and
gamification packages of the [PHIL](https://github.com/parler-haut-interagir-librement) platform (phil-ip): PHP
libraries and their Symfony bundles to roll dice, generate random text, count points, award badges, trade rewards,
level up, offer quests, collect, rank — and to run the table itself, from safety tools to character sheets.

We built it first for the websites of Le Gnome Archiviste, a game shop and creator from Québec. **The tools are
open source; the data belongs to the sites that use them.**

Two families of packages:

1. **Game tools** — dice, the text generator, table-safety tools, and the tools of the table, the characters, the
   game master, campaigns and live-action role-play: a roll, a random table, a tavern name, an X-card, a character
   sheet.
2. **Gamification** — activity, points, badges, exchange, progression, quests, collections and leaderboards, which
   reward what the members of a site do.

[tilttek.com](https://tilttek.com) presents the project and will publish the package catalogue, one page per
package, generated from its documentation.

## Principles

Tilttek follows every rule of the PHIL packages:

- **Original code.** Third-party code enters a Tilttek package only as a declared Composer dependency. Other tools
  are studied for their ideas.
- **MIT, all of it.**
- **A modern floor:** PHP 8.5+ and Symfony 8.2+.
- **The next versions, early.** The next PHP and Symfony enter the test matrix at their first release candidate
  (today: PHP 8.6); a deprecation on the next PHP fails the build. The floor moves up at the next version's x.y.1 for
  a Symfony minor, x.0.3 for a Symfony major and x.y.3 for PHP, always in a new version of our packages.
- **Strict quality gates.** PHPStan at its maximum level with strict rules, PHP-CS-Fixer with the Symfony rules and
  strict types, Rector, Deptrac, Arkitect, PHPUnit failing on any deprecation, and every package tested on its own.
- **A perfect mutation score.** Infection must kill every mutant; the bar is never lowered.
- **Accessible by default.** Keyboard and screen readers, reduced motion, contrast — and dice whose faces are never
  told by colour alone.
- **Every language, not only ours.** The generator already speaks French, English, Spanish, German, Italian and
  Portuguese; nothing is limited to the languages of our own sites.
- **Privacy by design** (Loi 25, GDPR), no tracking.

And three rules of its own:

1. **A member is an opaque reference** supplied by the site: Tilttek reads no name, no email, no account. Nothing is
   public without the member's choice, and erasing a member erases their activity, points and badges.
2. **Everything replays.** A gain, a badge or a rank follows from recorded activity: change a rule, replay the
   activity, and you get the state the new rule would have given.
3. **Randomness is injectable and verifiable.** Dice, generators and draws take their source of randomness as a
   parameter: a secure generator in production, a fixed seed in tests, and a verifiable roll when the site asks.

Fair play is part of the design: points are never money, referrals and predictions are rewarded in points only,
raffles never sell chances, packs publish their odds, and leaderboards are opt-in.

## How the packages are organised

- **A pure PHP library and its Symfony bundle:** `tilttek/points` and `tilttek/points-bundle`.
- **Built on PHIL:** Tilttek packages use PHIL libraries (`phil/resource`, `phil/almanac`, `phil/privacy-bundle`…), never
  the other way round.
- **Incubation** in a private monorepo, `tilttek-prerelease`, the permanent incubator.
- **Release:** a finished package moves to the public monorepo
  [`TiltTek/tilttek`](https://github.com/TiltTek/tilttek), from which each package is split into
  its own read-only repository and published on [Packagist](https://packagist.org).
- **Tooling:** the same `phil/dev-tools` as PHIL.

## Tilttek UX kit

| Repository | What it holds | State |
|---|---|---|
| [ux-kit](https://github.com/TiltTek/ux-kit) | Gamification recipes for the Symfony UX Toolkit — achievement showcase, level gauge, streak flame, quest board, leaderboard, dice roller, collection binder — built on the Shadcn-compatible components and styled with phil-ux. `php bin/console ux:install <recipe> --kit=github.com/TiltTek/ux-kit` | 🧪 in incubation |
| [ux-kit-shadcn](https://github.com/TiltTek/ux-kit-shadcn) | The same recipes in Tailwind, in the Shadcn style | 🧪 in incubation |

## The packages

✅ **released** · 🧪 **in incubation**

**158 packages:** 151 released, 7 in incubation. The released packages are developed in the public monorepo
[`tilttek`](https://github.com/TiltTek/tilttek), each split into its own read-only repository.

<details>
<summary><b>Gamification core</b> — ✅ 35 · 🧪 1</summary>

- [`tilttek/activity`](https://github.com/TiltTek/activity) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/activity)) — The common entry: member activity recorded once, its totals and replayable projections
- [`tilttek/activity-bundle`](https://github.com/TiltTek/activity-bundle) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/activity-bundle)) — Activity recording in Symfony, with optional asynchronous projections
- [`tilttek/points`](https://github.com/TiltTek/points) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/points)) — A double-entry points ledger: currencies, earning rules, caps, FIFO expiry, never negative
- [`tilttek/points-bundle`](https://github.com/TiltTek/points-bundle) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/points-bundle)) — Points ledgers and rules configured in Symfony
- [`tilttek/badges`](https://github.com/TiltTek/badges) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/badges)) — Badges and achievements: criteria, tiers, hidden achievements, titles, showcase
- [`tilttek/badges-bundle`](https://github.com/TiltTek/badges-bundle) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/badges-bundle)) — Badges in Symfony: awarding, showcase, sharing with the member's consent
- [`tilttek/progression`](https://github.com/TiltTek/progression) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/progression)) — Experience and levels on a curve, several tracks, streaks in the member's time zone, seasons
- [`tilttek/progression-bundle`](https://github.com/TiltTek/progression-bundle) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/progression-bundle)) — Progression in Symfony, with streak freezes and milestone rewards
- [`tilttek/quests`](https://github.com/TiltTek/quests) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/quests)) — Quests and challenges in steps: personal, community, team and duels
- [`tilttek/quests-bundle`](https://github.com/TiltTek/quests-bundle) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/quests-bundle)) — Quests in Symfony, with seasonal dates computed
- [`tilttek/collections`](https://github.com/TiltTek/collections) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/collections)) — Collectibles: rarity, sets, duplicates, item of the day, packs with published, verifiable odds
- [`tilttek/collections-bundle`](https://github.com/TiltTek/collections-bundle) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/collections-bundle)) — Collections and dice sets in Symfony
- [`tilttek/exchange`](https://github.com/TiltTek/exchange) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/exchange)) — Trade points for rewards in two steps, and swap collectibles between members
- [`tilttek/exchange-bundle`](https://github.com/TiltTek/exchange-bundle) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/exchange-bundle)) — Reward shops and member trades in Symfony
- [`tilttek/leaderboards`](https://github.com/TiltTek/leaderboards) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/leaderboards)) — Leaderboards by measure and period, opt-in, pseudonyms, friend circles, snapshots
- [`tilttek/leaderboards-bundle`](https://github.com/TiltTek/leaderboards-bundle) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/leaderboards-bundle)) — Leaderboards configured and shown in Symfony
- [`tilttek/kudos`](https://github.com/TiltTek/kudos) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/kudos)) — Thanks between members, with no public count or ranking
- [`tilttek/referrals`](https://github.com/TiltTek/referrals) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/referrals)) — Referrals rewarded in points, never in money
- [`tilttek/guilds`](https://github.com/TiltTek/guilds) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/guilds)) — Member guilds and their shared goals
- [`tilttek/seasonal-events`](https://github.com/TiltTek/seasonal-events) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/seasonal-events)) — Yearly seasons by RFC 5545 rule, with announced content and multipliers
- [`tilttek/check-in-rewards`](https://github.com/TiltTek/check-in-rewards) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/check-in-rewards)) — Rewards for showing up, at a shop booth or a convention
- [`tilttek/stickers`](https://github.com/TiltTek/stickers) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/stickers)) — Stickers placed on surfaces, with limits and moderation
- [`tilttek/advent-calendar`](https://github.com/TiltTek/advent-calendar) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/advent-calendar)) — An advent calendar: one box a day, one surprise a box
- [`tilttek/predictions`](https://github.com/TiltTek/predictions) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/predictions)) — Predictions staked in points only
- [`tilttek/raffle`](https://github.com/TiltTek/raffle) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/raffle)) — Verifiable draws, with no buying of chances
- [`tilttek/fan-awards`](https://github.com/TiltTek/fan-awards) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/fan-awards)) — Fan awards: categories, nominations, votes
- [`tilttek/geek-dates`](https://github.com/TiltTek/geek-dates) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/geek-dates)) — Geek culture dates, as data
- [`tilttek/rpg-calendar-events`](https://github.com/TiltTek/rpg-calendar-events) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/rpg-calendar-events)) — Role-playing calendar events, as data
- [`tilttek/sets`](https://github.com/TiltTek/sets) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/sets)) — Versioned sets with tiers and rewards, a neutral building block
- [`tilttek/celebrations`](https://github.com/TiltTek/celebrations) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/celebrations)) — A rewards box that receives every package's achievements and shows each once
- [`tilttek/bounties`](https://github.com/TiltTek/bounties) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/bounties)) — Playful bounties prepaid in points, time-limited, never in money
- [`tilttek/friend-challenges`](https://github.com/TiltTek/friend-challenges) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/friend-challenges)) — Member-made challenges, between friends too, with a points prize held in escrow
- [`tilttek/play-insights-bundle`](https://github.com/TiltTek/play-insights-bundle) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/play-insights-bundle)) — Play measures shared by quests and progression, in aggregate
- [`tilttek/advent-calendar-bundle`](https://github.com/TiltTek/advent-calendar-bundle) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/advent-calendar-bundle)) — Advent calendars in Symfony: a box a day, a screen that works without JavaScript
- [`tilttek/sets-bundle`](https://github.com/TiltTek/sets-bundle) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/sets-bundle)) — The sets of tilttek/sets in Symfony, undelivered completions told again by a command, a message and a schedule
- `tilttek/gamification-insights` · 🧪 in incubation — An aggregated, anonymous dashboard to balance gamification

</details>

<details>
<summary><b>Dice &amp; randomness</b> — ✅ 17</summary>

- [`tilttek/dice`](https://github.com/TiltTek/dice) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/dice)) — Dice notation parsed, validated and rolled: pools, custom faces, verifiable and replayable rolls
- [`tilttek/dice-bundle`](https://github.com/TiltTek/dice-bundle) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/dice-bundle)) — Dice rolls in Symfony: replayable rolls, macros, a form field and Twig
- [`tilttek/generator`](https://github.com/TiltTek/generator) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/generator)) — Random generators written as data: weighted lists, Markov names, sandboxed Twig templates, grammar in six languages, maps, tables with a memory
- [`tilttek/generator-bundle`](https://github.com/TiltTek/generator-bundle) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/generator-bundle)) — Generators in Symfony: commands, Twig, a Stimulus controller and a rate-limited draw API
- [`tilttek/dice-probability`](https://github.com/TiltTek/dice-probability) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/dice-probability)) — Exact dice statistics: distributions, at least / at most, mean, events
- [`tilttek/dice-probability-bundle`](https://github.com/TiltTek/dice-probability-bundle) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/dice-probability-bundle)) — Dice statistics as tables and charts in Live Components
- [`tilttek/loot-tables`](https://github.com/TiltTek/loot-tables) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/loot-tables)) — Loot tables that declare their dice, drawn verifiably once (provisional name)
- [`tilttek/loot-tables-bundle`](https://github.com/TiltTek/loot-tables-bundle) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/loot-tables-bundle)) — Loot tables in Symfony, with published commitments to the draws
- [`tilttek/accessible-dice-bundle`](https://github.com/TiltTek/accessible-dice-bundle) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/accessible-dice-bundle)) — Dice read without seeing colours or aiming at small buttons, announced to screen readers
- [`tilttek/dice-tower-bundle`](https://github.com/TiltTek/dice-tower-bundle) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/dice-tower-bundle)) — A table's shared dice tower: every roll seen by all, in order
- [`tilttek/secret-rolls`](https://github.com/TiltTek/secret-rolls) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/secret-rolls)) — Hidden GM rolls, committed in advance and verifiable after the reveal
- [`tilttek/dice-jail`](https://github.com/TiltTek/dice-jail) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/dice-jail)) — Dice jail for unlucky dice, and the statistics behind it
- [`tilttek/dice-skins`](https://github.com/TiltTek/dice-skins) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/dice-skins)) — The look of a member's dice
- [`tilttek/luck-tokens`](https://github.com/TiltTek/luck-tokens) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/luck-tokens)) — Luck, inspiration or fate tokens a table gives and spends
- [`tilttek/card-deck`](https://github.com/TiltTek/card-deck) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/card-deck)) — Card decks shuffled, drawn and discarded
- [`tilttek/heraldry`](https://github.com/TiltTek/heraldry) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/heraldry)) — Coats of arms drawn from a seed, blazoned in English and French, as safe SVG
- [`tilttek/luck-tokens-bundle`](https://github.com/TiltTek/luck-tokens-bundle) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/luck-tokens-bundle)) — Luck, inspiration and fate tokens for a Symfony application's tables, every move kept in the database

</details>

<details>
<summary><b>At the table</b> — ✅ 30</summary>

- [`tilttek/table-safety`](https://github.com/TiltTek/table-safety) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/table-safety)) — Safety tools for tabletop games: lines and veils, anonymous signals, credits
- [`tilttek/table-safety-bundle`](https://github.com/TiltTek/table-safety-bundle) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/table-safety-bundle)) — Safety tools in Symfony, with session-zero templates
- [`tilttek/table-presence`](https://github.com/TiltTek/table-presence) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/table-presence)) — Who is at the online table, away or on a break
- [`tilttek/table-rules`](https://github.com/TiltTek/table-rules) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/table-rules)) — House rules written and accepted, and the rule variants a table picks
- [`tilttek/spotlight`](https://github.com/TiltTek/spotlight) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/spotlight)) — Share playing time fairly and see who is waiting
- [`tilttek/initiative-cards`](https://github.com/TiltTek/initiative-cards) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/initiative-cards)) — Initiative tracking with cards
- [`tilttek/gm-screen`](https://github.com/TiltTek/gm-screen) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/gm-screen)) — A GM screen, on screen or printed
- [`tilttek/session-prep`](https://github.com/TiltTek/session-prep) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/session-prep)) — Session preparation: scenes, NPCs, notes
- [`tilttek/gm-tips`](https://github.com/TiltTek/gm-tips) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/gm-tips)) — Tips for the GM, by situation
- [`tilttek/player-knowledge`](https://github.com/TiltTek/player-knowledge) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/player-knowledge)) — What players know, kept apart from what their characters know
- [`tilttek/handouts`](https://github.com/TiltTek/handouts) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/handouts)) — Handouts given to players during play
- [`tilttek/soundboard`](https://github.com/TiltTek/soundboard) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/soundboard)) — Ambiences and sound effects for a session
- [`tilttek/soundboard-bundle`](https://github.com/TiltTek/soundboard-bundle) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/soundboard-bundle)) — A table's soundboard: a player in each browser and the game master's remote, live through Mercure
- [`tilttek/rpg-systems`](https://github.com/TiltTek/rpg-systems) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/rpg-systems)) — A registry of game systems: attributes, dice, terms
- [`tilttek/reference-tables`](https://github.com/TiltTek/reference-tables) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/reference-tables)) — A system's reference tables
- [`tilttek/rules-lookup`](https://github.com/TiltTek/rules-lookup) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/rules-lookup)) — Search a system's rules, SRDs included
- [`tilttek/flashcards`](https://github.com/TiltTek/flashcards) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/flashcards)) — Learn a system's rules with spaced-repetition cards
- [`tilttek/encounter`](https://github.com/TiltTek/encounter) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/encounter)) — Encounters composed and balanced for the system
- [`tilttek/grid`](https://github.com/TiltTek/grid) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/grid)) — Square, hex, isometric or no grid, alignment and DPI reading; tools, never a virtual tabletop
- [`tilttek/rpg-data-fate-core`](https://github.com/TiltTek/rpg-data-fate-core) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/rpg-data-fate-core)) — Fate Core and Fate Accelerated rules, checked against the official SRD, with their CC BY 3.0 credit
- [`tilttek/rpg-data-pf2e`](https://github.com/TiltTek/rpg-data-pf2e) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/rpg-data-pf2e)) — Pathfinder 2e rolls, variant rules, DCs and encounter budgets, with their ORC License notice
- [`tilttek/rpg-data-srd-5.1`](https://github.com/TiltTek/rpg-data-srd-5.1) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/rpg-data-srd-5.1)) — The 5e rules of the SRD 5.1, checked against the official PDF, with their CC BY 4.0 credit
- [`tilttek/rpg-data-srd-5.2`](https://github.com/TiltTek/rpg-data-srd-5.2) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/rpg-data-srd-5.2)) — The 5e rules of the SRD 5.2.1, checked against the official PDF, with their CC BY 4.0 credit
- [`tilttek/rpg-data-firelights`](https://github.com/TiltTek/rpg-data-firelights) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/rpg-data-firelights)) — Firelights approaches, actions, Curses and card values, with the credit they require
- [`tilttek/rpg-data-dungeon-world`](https://github.com/TiltTek/rpg-data-dungeon-world) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/rpg-data-dungeon-world)) — Dungeon World classes, moves, spells, equipment and monsters, with the credits they require
- [`tilttek/rpg-data-charge`](https://github.com/TiltTek/rpg-data-charge) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/rpg-data-charge)) — Charge actions, dice pools, consequences and clocks, with the credits they require
- [`tilttek/rpg-data-breathless`](https://github.com/TiltTek/rpg-data-breathless) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/rpg-data-breathless)) — Breathless skills, stepped dice, loot results and random tables, with their ORC License notice
- [`tilttek/rpg-data-boundless`](https://github.com/TiltTek/rpg-data-boundless) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/rpg-data-boundless)) — Boundless attributes, dice pools, enemies and random tables, with their ORC License notice
- [`tilttek/rpg-data-basic-roleplaying`](https://github.com/TiltTek/rpg-data-basic-roleplaying) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/rpg-data-basic-roleplaying)) — Basic Roleplaying characteristics, skills, professions, powers and armor, with their ORC License notice
- [`tilttek/rpg-data-24xx`](https://github.com/TiltTek/rpg-data-24xx) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/rpg-data-24xx)) — 24XX skills, dice, gear and outcomes, with the credit they require

</details>

<details>
<summary><b>Characters</b> — ✅ 11</summary>

- [`tilttek/character-sheet`](https://github.com/TiltTek/character-sheet) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/character-sheet)) — Character sheets per system: computed attributes, equipment
- [`tilttek/inventory`](https://github.com/TiltTek/inventory) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/inventory)) — A character's inventory and encumbrance
- [`tilttek/conditions`](https://github.com/TiltTek/conditions) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/conditions)) — Conditions and effects: poisons, diseases, mutations, lost limbs
- [`tilttek/party`](https://github.com/TiltTek/party) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/party)) — A campaign's party, what it shares, and a balanced line-up
- [`tilttek/random-character`](https://github.com/TiltTek/random-character) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/random-character)) — A random character, ready to play
- [`tilttek/token-maker`](https://github.com/TiltTek/token-maker) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/token-maker)) — Virtual tabletop tokens from an image
- [`tilttek/relationships`](https://github.com/TiltTek/relationships) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/relationships)) — Links between characters and NPCs, and how they evolve
- [`tilttek/polyglot`](https://github.com/TiltTek/polyglot) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/polyglot)) — The languages a character speaks and reads, and what they understand of a text
- [`tilttek/character-retirement`](https://github.com/TiltTek/character-retirement) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/character-retirement)) — A character's retirement or death, and their memorial
- [`tilttek/crafting`](https://github.com/TiltTek/crafting) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/crafting)) — Item recipes that combine or evolve items
- [`tilttek/random-character-bundle`](https://github.com/TiltTek/random-character-bundle) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/random-character-bundle)) — A random character button in Symfony, characters shared by their seed

</details>

<details>
<summary><b>Campaigns &amp; worlds</b> — ✅ 19 · 🧪 2</summary>

- [`tilttek/session-scheduler`](https://github.com/TiltTek/session-scheduler) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/session-scheduler)) — Campaign sessions: recurrence, absences, rescheduling
- [`tilttek/campaign-wiki`](https://github.com/TiltTek/campaign-wiki) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/campaign-wiki)) — A campaign wiki and the GM's secrets
- [`tilttek/journal`](https://github.com/TiltTek/journal) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/journal)) — Journals of many kinds: session recaps, character and solo journals
- [`tilttek/campaign-stats`](https://github.com/TiltTek/campaign-stats) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/campaign-stats)) — A campaign's statistics
- [`tilttek/factions`](https://github.com/TiltTek/factions) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/factions)) — Factions, their reputation and their clocks
- [`tilttek/downtime`](https://github.com/TiltTek/downtime) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/downtime)) — Downtime between adventures: crafting, research, training
- [`tilttek/in-character-mail`](https://github.com/TiltTek/in-character-mail) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/in-character-mail)) — In-character letters between sessions, read by the GM
- [`tilttek/legacy-campaign`](https://github.com/TiltTek/legacy-campaign) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/legacy-campaign)) — Legacy campaigns and their permanent changes
- [`tilttek/west-marches`](https://github.com/TiltTek/west-marches) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/west-marches)) — Open campaigns with several GMs and changing tables
- [`tilttek/pbp`](https://github.com/TiltTek/pbp) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/pbp)) — Play-by-post, in scene threads
- [`tilttek/homebrew-hub`](https://github.com/TiltTek/homebrew-hub) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/homebrew-hub)) — House rules shared, rated and reused from table to table
- [`tilttek/fantasy-calendar`](https://github.com/TiltTek/fantasy-calendar) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/fantasy-calendar)) — Fantasy calendars
- [`tilttek/weather`](https://github.com/TiltTek/weather) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/weather)) — In-world weather: seasons and climate zones, conditions that follow the day before, reproducible from a seed
- [`tilttek/travel`](https://github.com/TiltTek/travel) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/travel)) — Journeys, their duration and their hazards
- [`tilttek/puzzle-builder`](https://github.com/TiltTek/puzzle-builder) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/puzzle-builder)) — Puzzles checked on the server: normalised answers, bounded guesses, tiered hints, an unlock graph
- [`tilttek/player-handbook`](https://github.com/TiltTek/player-handbook) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/player-handbook)) — A campaign's player handbook
- [`tilttek/journal-bundle`](https://github.com/TiltTek/journal-bundle) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/journal-bundle)) — A campaign's journal in Symfony: entries and blocks stored at a version, exported and erased
- [`tilttek/hexcrawl`](https://github.com/TiltTek/hexcrawl) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/hexcrawl)) — The land of a hex crawl shaped from a seed: relief, sea level, rivers and the climbs of a route
- [`tilttek/session-scheduler-bundle`](https://github.com/TiltTek/session-scheduler-bundle) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/session-scheduler-bundle)) — The sessions of a campaign in Symfony: recurrence, absences and rescheduling, on top of session-scheduler
- `tilttek/campaign-archive` · 🧪 in incubation — The sections of a campaign written to a ZIP archive, read and restored
- `tilttek/campaign-archive-bundle` · 🧪 in incubation — The export and import screens of a campaign in Symfony

</details>

<details>
<summary><b>Finding players &amp; game nights</b> — ✅ 12</summary>

- [`tilttek/game-catalog`](https://github.com/TiltTek/game-catalog) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/game-catalog)) — One game catalogue each site switches on: BoardGameGeek, RPGGeek, manual entries, errata
- [`tilttek/looking-for-group`](https://github.com/TiltTek/looking-for-group) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/looking-for-group)) — Find players by system, by place or online
- [`tilttek/game-night`](https://github.com/TiltTek/game-night) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/game-night)) — Game nights for a club or a shop: tables, games, sign-ups
- [`tilttek/tournament`](https://github.com/TiltTek/tournament) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/tournament)) — Swiss or elimination tournaments and their pairings
- [`tilttek/math-trade`](https://github.com/TiltTek/math-trade) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/math-trade)) — Chain game trades: the longest chain computed, everyone gives one and gets one
- [`tilttek/game-shelf`](https://github.com/TiltTek/game-shelf) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/game-shelf)) — A member's game shelf and prioritized wishlist
- [`tilttek/play-log`](https://github.com/TiltTek/play-log) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/play-log)) — A log of games played, players anonymous by default
- [`tilttek/rating`](https://github.com/TiltTek/rating) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/rating)) — Per-game Elo rating, private by default, with an unrated friendly mode
- [`tilttek/looking-for-group-bundle`](https://github.com/TiltTek/looking-for-group-bundle) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/looking-for-group-bundle)) — Looking for group in a Symfony application: posts and searches of tables on top of matchmaking-bundle, with details and application messages kept in Doctrine DBAL
- [`tilttek/play-log-bundle`](https://github.com/TiltTek/play-log-bundle) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/play-log-bundle)) — The play log in Symfony: scores and winners, seats each member confirms, and the statistics of members and groups
- [`tilttek/game-shelf-bundle`](https://github.com/TiltTek/game-shelf-bundle) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/game-shelf-bundle)) — Game shelves in Symfony: games owned, traded and wished, collection import, and a choice of who sees them
- [`tilttek/game-night-bundle`](https://github.com/TiltTek/game-night-bundle) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/game-night-bundle)) — Game nights in Symfony: sign-up with a guest, waiting list, tables and votes on the games the hosts plan

</details>

<details>
<summary><b>Games &amp; contests</b> — ✅ 15 · 🧪 1</summary>

- [`tilttek/quiz`](https://github.com/TiltTek/quiz) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/quiz)) — Quizzes: questions, timer, score
- [`tilttek/bingo`](https://github.com/TiltTek/bingo) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/bingo)) — Bingo with cards drawn from a server secret, printed cards that can be verified
- [`tilttek/mini-games`](https://github.com/TiltTek/mini-games) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/mini-games)) — Small games played on the site
- [`tilttek/tavern-games`](https://github.com/TiltTek/tavern-games) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/tavern-games)) — Tavern games from a game world, playable online
- [`tilttek/escape-room`](https://github.com/TiltTek/escape-room) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/escape-room)) — Escape rooms: chained puzzles, hints, timer
- [`tilttek/murder-mystery`](https://github.com/TiltTek/murder-mystery) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/murder-mystery)) — Murder-mystery nights: roles, clues, reveal
- [`tilttek/cosplay-contest`](https://github.com/TiltTek/cosplay-contest) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/cosplay-contest)) — Cosplay contests: entries, walk-on, jury and public vote
- [`tilttek/cosplay-progress`](https://github.com/TiltTek/cosplay-progress) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/cosplay-progress)) — A costume's build log, step by step
- [`tilttek/score-sheets`](https://github.com/TiltTek/score-sheets) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/score-sheets)) — Score sheets
- [`tilttek/deck-builder`](https://github.com/TiltTek/deck-builder) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/deck-builder)) — Card decks built to a format's declared rules, every breach readable, no publisher catalogue
- [`tilttek/game-engine`](https://github.com/TiltTek/game-engine) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/game-engine)) — Turn-based games as a move log, randomness committed in advance, replay
- [`tilttek/game-engine-bundle`](https://github.com/TiltTek/game-engine-bundle) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/game-engine-bundle)) — Game tables in Symfony: opaque seats, DBAL, a lock, private Mercure
- [`tilttek/turn-clock`](https://github.com/TiltTek/turn-clock) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/turn-clock)) — Turn clocks: initial time, time per move, moves per day
- [`tilttek/escape-room-bundle`](https://github.com/TiltTek/escape-room-bundle) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/escape-room-bundle)) — Escape rooms in Symfony: the host's console, real-time hints and bookable sessions
- [`tilttek/cosplay-contest-bundle`](https://github.com/TiltTek/cosplay-contest-bundle) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/cosplay-contest-bundle)) — Costume contests in Symfony: entries and waitlist, jury, running order, public vote by badge and awards
- `tilttek/jam` · 🧪 in incubation — Themed creation jams with deadlines: entries, votes and jury

</details>

<details>
<summary><b>Hobbies</b> — ✅ 6 · 🧪 1</summary>

- [`tilttek/wargame-army`](https://github.com/TiltTek/wargame-army) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/wargame-army)) — Army lists on a generic engine, against a catalogue the application provides
- [`tilttek/minis-tracker`](https://github.com/TiltTek/minis-tracker) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/minis-tracker)) — Track miniatures bought, built and painted
- [`tilttek/paint-recipes`](https://github.com/TiltTek/paint-recipes) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/paint-recipes)) — Miniature paint recipes: colours, steps, photos
- [`tilttek/reading-quests`](https://github.com/TiltTek/reading-quests) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/reading-quests)) — Reading quests for a book
- [`tilttek/writing-goals`](https://github.com/TiltTek/writing-goals) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/writing-goals)) — An author's writing goals: a plan that bends to the days they write, and no streak to break
- [`tilttek/reading-quests-bundle`](https://github.com/TiltTek/reading-quests-bundle) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/reading-quests-bundle)) — Reading quests in Symfony: each reader's place in a book, pages or minutes counted once, yearly goals
- `tilttek/geocache-quests` · 🧪 in incubation — Geocache quests

</details>

<details>
<summary><b>Live-action role-play</b> — ✅ 6 · 🧪 2</summary>

- [`tilttek/larp-characters`](https://github.com/TiltTek/larp-characters) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/larp-characters)) — LARP characters and their sheets
- [`tilttek/larp-checkin`](https://github.com/TiltTek/larp-checkin) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/larp-checkin)) — Player check-in on site
- [`tilttek/larp-economy`](https://github.com/TiltTek/larp-economy) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/larp-economy)) — A LARP's currency and trade
- [`tilttek/larp-crafting`](https://github.com/TiltTek/larp-crafting) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/larp-crafting)) — LARP crafting
- [`tilttek/larp-timeline`](https://github.com/TiltTek/larp-timeline) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/larp-timeline)) — The timeline of a LARP's world and events
- [`tilttek/larp-rules-quiz`](https://github.com/TiltTek/larp-rules-quiz) · ✅ released ([Packagist](https://packagist.org/packages/tilttek/larp-rules-quiz)) — A rules quiz before the first game
- `tilttek/larp-spells` · 🧪 in incubation — LARP spells
- `tilttek/larp-plots` · 🧪 in incubation — Writing a LARP's plots, linked to its characters

</details>


## Get involved

- 💬 Questions and ideas: [Discussions](https://github.com/orgs/TiltTek/discussions)
- 🐛 Bugs and feature requests: an issue in the repository concerned
- 🤝 [Contributing](https://github.com/TiltTek/.github/blob/main/CONTRIBUTING.md) ·
  [Code of conduct](https://github.com/TiltTek/.github/blob/main/CODE_OF_CONDUCT.md) ·
  [Security](https://github.com/TiltTek/.github/blob/main/SECURITY.md) ·
  [Support](https://github.com/TiltTek/.github/blob/main/SUPPORT.md)
- 🌐 [tilttek.com](https://tilttek.com) · sister project: [PHIL](https://github.com/parler-haut-interagir-librement)

---

## Version française

**Tilttek** — les outils de jeu et de ludification pour PHP et Symfony

### Ce qu'est Tilttek

**Tilttek rend un site plus joueur sans que chaque site réinvente le jeu.** C'est la famille des paquets de jeu et
de ludification de la plateforme [PHIL](https://github.com/parler-haut-interagir-librement) (phil-ip) : des
librairies PHP et leurs bundles Symfony pour lancer des dés, générer des textes au hasard, compter des points,
décerner des badges, échanger des récompenses, monter de niveau, proposer des quêtes, collectionner, classer — et pour
mener la table elle-même, des outils de sécurité aux fiches de personnage.

Nous l'avons d'abord bâti pour les sites du Gnome Archiviste, boutique et créateur de jeux du Québec. **Les outils
sont en code ouvert ; les données appartiennent aux sites qui les utilisent.**

Deux familles de paquets :

1. **Les outils de jeu** — les dés, le générateur de textes, les outils de sécurité à la table, et ceux de la table,
   des personnages, du meneur, des campagnes et du grandeur nature : un lancer, une table aléatoire, un nom de
   taverne, une carte X, une fiche de personnage.
2. **La ludification** — l'activité, les points, les badges, les échanges, la progression, les quêtes, les
   collections et les classements, qui récompensent ce que font les membres d'un site.

[tilttek.com](https://tilttek.com) présente le projet et publiera le catalogue des paquets, une page par paquet,
générée de sa documentation.

### Principes

Tilttek suit toutes les règles des paquets PHIL :

- **Du code original.** Le code tiers n'entre dans un paquet Tilttek que comme dépendance Composer déclarée. D'autres
  outils sont étudiés pour leurs idées.
- **MIT, en entier.**
- **Un plancher moderne :** PHP 8.5+ et Symfony 8.2+.
- **Les versions suivantes, tôt.** Le PHP et le Symfony suivants entrent dans la matrice de tests dès leur première
  version candidate (aujourd'hui : PHP 8.6) ; une dépréciation du PHP suivant fait échouer les tests. Le plancher
  monte au x.y.1 d’une mineure de Symfony, au x.0.3 d’une majeure de Symfony et au x.y.3 de PHP, toujours dans une
  nouvelle version de nos paquets.
- **Des barrières de qualité strictes.** PHPStan au niveau maximal avec les règles strictes, PHP-CS-Fixer aux règles
  de Symfony et types stricts, Rector, Deptrac, Arkitect, PHPUnit qui échoue à la moindre dépréciation, et chaque
  paquet testé seul.
- **Un score de mutation parfait.** Infection doit tuer chaque mutant ; la barre ne baisse jamais.
- **Accessible d'office.** Clavier et lecteurs d'écran, mouvement réduit, contraste — et des dés dont une face n'est
  jamais dite par la seule couleur.
- **Toutes les langues, pas seulement les nôtres.** Le générateur parle déjà français, anglais, espagnol, allemand,
  italien et portugais ; rien n'est limité aux langues de nos propres sites.
- **La vie privée dès la conception** (Loi 25, RGPD), aucun pistage.

Et trois règles à lui :

1. **Un membre est une référence opaque** fournie par le site : Tilttek ne lit ni nom, ni courriel, ni compte. Rien
   n'est public sans le choix du membre, et l'effacement d'un membre efface son activité, ses points et ses badges.
2. **Tout se rejoue.** Un gain, un badge ou un rang découle d'une activité enregistrée : changez une règle, rejouez
   l'activité, et vous obtenez l'état que la nouvelle règle aurait donné.
3. **Le hasard est injectable et vérifiable.** Les dés, les générateurs et les tirages prennent leur source de hasard
   en paramètre : un générateur sûr en production, une graine fixe dans les tests, et un lancer vérifiable quand le
   site le demande.

Le franc-jeu fait partie de la conception : les points ne sont jamais de l'argent, le parrainage et les prédictions se
récompensent en points seulement, les tirages ne vendent jamais de chances, les pochettes publient leurs
probabilités, et les classements se font sur accord.

### L'organisation des paquets

- **Une librairie PHP pure et son bundle Symfony :** `tilttek/points` et `tilttek/points-bundle`.
- **Bâti sur PHIL :** les paquets Tilttek utilisent des librairies PHIL (`phil/resource`, `phil/almanac`,
  `phil/privacy-bundle`…), jamais l'inverse.
- **L'incubation** dans un monodépôt privé, `tilttek-prerelease`, l'incubateur permanent.
- **La sortie :** un paquet fini passe au monodépôt public [`TiltTek/tilttek`](https://github.com/TiltTek/tilttek),
  d'où chaque paquet est scindé dans son propre dépôt en lecture seule et publié sur [Packagist](https://packagist.org).
- **L'outillage :** le même `phil/dev-tools` que PHIL.

### Le kit UX de Tilttek

| Dépôt | Ce qu'il contient | État |
|---|---|---|
| [ux-kit](https://github.com/TiltTek/ux-kit) | Des recettes de ludification pour le Toolkit de Symfony UX — vitrine des réussites, jauge de niveau, flamme de série, tableau des quêtes, classement, lanceur de dés, classeur de collection — bâties sur les composants compatibles Shadcn et habillées par phil-ux. `php bin/console ux:install <recette> --kit=github.com/TiltTek/ux-kit` | 🧪 en incubation |
| [ux-kit-shadcn](https://github.com/TiltTek/ux-kit-shadcn) | Les mêmes recettes en Tailwind, à la façon de Shadcn | 🧪 en incubation |

### Les paquets

✅ **publié** · 🧪 **en incubation**

**158 paquets :** 151 publiés, 7 en incubation. Les paquets publiés sont développés dans
le monodépôt public [`tilttek`](https://github.com/TiltTek/tilttek), scindés chacun dans son propre dépôt en lecture seule.

<details>
<summary><b>Cœur de la ludification</b> — ✅ 35 · 🧪 1</summary>

- [`tilttek/activity`](https://github.com/TiltTek/activity) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/activity)) — L'entrée commune : l'activité d'un membre enregistrée une fois, ses totaux et ses projections rejouables
- [`tilttek/activity-bundle`](https://github.com/TiltTek/activity-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/activity-bundle)) — L'enregistrement de l'activité dans Symfony, avec projections asynchrones facultatives
- [`tilttek/points`](https://github.com/TiltTek/points) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/points)) — Un grand livre de points à double entrée : devises, règles de gain, plafonds, expiration FIFO, jamais négatif
- [`tilttek/points-bundle`](https://github.com/TiltTek/points-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/points-bundle)) — Les grands livres et règles de points configurés dans Symfony
- [`tilttek/badges`](https://github.com/TiltTek/badges) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/badges)) — Badges et succès : critères, paliers, succès cachés, titres, vitrine
- [`tilttek/badges-bundle`](https://github.com/TiltTek/badges-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/badges-bundle)) — Les badges dans Symfony : décernement, vitrine, partage avec l'accord du membre
- [`tilttek/progression`](https://github.com/TiltTek/progression) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/progression)) — Expérience et niveaux sur une courbe, plusieurs pistes, séries au fuseau du membre, saisons
- [`tilttek/progression-bundle`](https://github.com/TiltTek/progression-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/progression-bundle)) — La progression dans Symfony, avec gel des séries et paliers récompensés
- [`tilttek/quests`](https://github.com/TiltTek/quests) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/quests)) — Quêtes et défis à étapes : personnels, communautaires, d'équipe et duels
- [`tilttek/quests-bundle`](https://github.com/TiltTek/quests-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/quests-bundle)) — Les quêtes dans Symfony, aux dates saisonnières calculées
- [`tilttek/collections`](https://github.com/TiltTek/collections) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/collections)) — Objets à collectionner : rareté, ensembles, doubles, objet du jour, pochettes aux probabilités publiées et vérifiables
- [`tilttek/collections-bundle`](https://github.com/TiltTek/collections-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/collections-bundle)) — Les collections et les sets de dés dans Symfony
- [`tilttek/exchange`](https://github.com/TiltTek/exchange) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/exchange)) — Échanger des points contre des récompenses en deux temps, et des objets entre membres
- [`tilttek/exchange-bundle`](https://github.com/TiltTek/exchange-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/exchange-bundle)) — Boutiques de récompenses et échanges entre membres dans Symfony
- [`tilttek/leaderboards`](https://github.com/TiltTek/leaderboards) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/leaderboards)) — Classements par mesure et période, sur accord, pseudonymes, cercles d'amis, instantanés
- [`tilttek/leaderboards-bundle`](https://github.com/TiltTek/leaderboards-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/leaderboards-bundle)) — Les classements configurés et montrés dans Symfony
- [`tilttek/kudos`](https://github.com/TiltTek/kudos) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/kudos)) — Les remerciements entre membres, sans décompte public ni classement
- [`tilttek/referrals`](https://github.com/TiltTek/referrals) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/referrals)) — Le parrainage récompensé en points, jamais en argent
- [`tilttek/guilds`](https://github.com/TiltTek/guilds) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/guilds)) — Les guildes de membres et leurs objectifs communs
- [`tilttek/seasonal-events`](https://github.com/TiltTek/seasonal-events) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/seasonal-events)) — Des saisons annuelles par règle RFC 5545, avec contenus et multiplicateurs annoncés
- [`tilttek/check-in-rewards`](https://github.com/TiltTek/check-in-rewards) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/check-in-rewards)) — La récompense d'une présence, au kiosque d'une boutique ou en convention
- [`tilttek/stickers`](https://github.com/TiltTek/stickers) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/stickers)) — Des autocollants posés sur des surfaces, avec limites et modération
- [`tilttek/advent-calendar`](https://github.com/TiltTek/advent-calendar) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/advent-calendar)) — Le calendrier de l'Avent : une case par jour, une surprise par case
- [`tilttek/predictions`](https://github.com/TiltTek/predictions) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/predictions)) — Les prédictions misées en points seulement
- [`tilttek/raffle`](https://github.com/TiltTek/raffle) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/raffle)) — Les tirages au sort vérifiables, sans achat de chances
- [`tilttek/fan-awards`](https://github.com/TiltTek/fan-awards) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/fan-awards)) — Les prix des fans : catégories, mises en nomination, votes
- [`tilttek/geek-dates`](https://github.com/TiltTek/geek-dates) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/geek-dates)) — Les dates de la culture geek, en données
- [`tilttek/rpg-calendar-events`](https://github.com/TiltTek/rpg-calendar-events) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/rpg-calendar-events)) — Les événements du calendrier rôliste, en données
- [`tilttek/sets`](https://github.com/TiltTek/sets) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/sets)) — Des ensembles versionnés à paliers et récompenses, une brique neutre
- [`tilttek/celebrations`](https://github.com/TiltTek/celebrations) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/celebrations)) — La boîte des récompenses, qui reçoit les réussites de chaque paquet et montre chacune une fois
- [`tilttek/bounties`](https://github.com/TiltTek/bounties) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/bounties)) — Les primes ludiques prépayées en points, limitées dans le temps, jamais en argent
- [`tilttek/friend-challenges`](https://github.com/TiltTek/friend-challenges) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/friend-challenges)) — Les défis créés par les membres, entre amis aussi, avec un prix en points gardé en dépôt
- [`tilttek/play-insights-bundle`](https://github.com/TiltTek/play-insights-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/play-insights-bundle)) — Les mesures de jeu partagées par les quêtes et la progression, en agrégat
- [`tilttek/advent-calendar-bundle`](https://github.com/TiltTek/advent-calendar-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/advent-calendar-bundle)) — Les calendriers de l'Avent dans Symfony : une case par jour, un écran qui fonctionne sans JavaScript
- [`tilttek/sets-bundle`](https://github.com/TiltTek/sets-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/sets-bundle)) — Les ensembles de tilttek/sets dans Symfony, les achèvements non livrés redits par une commande, un message et un horaire
- `tilttek/gamification-insights` · 🧪 en incubation — Un tableau de bord agrégé et anonyme pour équilibrer la ludification

</details>

<details>
<summary><b>Dés et hasard</b> — ✅ 17</summary>

- [`tilttek/dice`](https://github.com/TiltTek/dice) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/dice)) — La notation des dés lue, validée et lancée : réserves, faces propres, lancers vérifiables et rejouables
- [`tilttek/dice-bundle`](https://github.com/TiltTek/dice-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/dice-bundle)) — Les lancers de dés dans Symfony : lancers rejouables, macros, champ de formulaire et Twig
- [`tilttek/generator`](https://github.com/TiltTek/generator) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/generator)) — Des générateurs aléatoires écrits comme des données : listes pondérées, noms de Markov, gabarits Twig en bac à sable, grammaire en six langues, cartes, tables à mémoire
- [`tilttek/generator-bundle`](https://github.com/TiltTek/generator-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/generator-bundle)) — Les générateurs dans Symfony : commandes, Twig, contrôleur Stimulus et API de tirage sous limite de débit
- [`tilttek/dice-probability`](https://github.com/TiltTek/dice-probability) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/dice-probability)) — Les statistiques exactes des dés : distributions, au moins / au plus, moyenne, événements
- [`tilttek/dice-probability-bundle`](https://github.com/TiltTek/dice-probability-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/dice-probability-bundle)) — Les statistiques des dés en tableaux et graphiques en Live Component
- [`tilttek/loot-tables`](https://github.com/TiltTek/loot-tables) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/loot-tables)) — Des tables de butin qui déclarent leurs dés, tirées de façon vérifiable une seule fois (nom provisoire)
- [`tilttek/loot-tables-bundle`](https://github.com/TiltTek/loot-tables-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/loot-tables-bundle)) — Les tables de butin dans Symfony, avec les engagements publiés des tirages
- [`tilttek/accessible-dice-bundle`](https://github.com/TiltTek/accessible-dice-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/accessible-dice-bundle)) — Des dés lisibles sans voir les couleurs ni viser de petits boutons, annoncés aux lecteurs d'écran
- [`tilttek/dice-tower-bundle`](https://github.com/TiltTek/dice-tower-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/dice-tower-bundle)) — La tour de dés commune d'une table : chaque jet vu par tous, dans l'ordre
- [`tilttek/secret-rolls`](https://github.com/TiltTek/secret-rolls) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/secret-rolls)) — Les jets cachés du meneur, engagés d'avance et vérifiables après le dévoilement
- [`tilttek/dice-jail`](https://github.com/TiltTek/dice-jail) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/dice-jail)) — La prison des dés malchanceux, et les statistiques qui la justifient
- [`tilttek/dice-skins`](https://github.com/TiltTek/dice-skins) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/dice-skins)) — L'apparence des dés d'un membre
- [`tilttek/luck-tokens`](https://github.com/TiltTek/luck-tokens) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/luck-tokens)) — Les jetons de chance, d'inspiration ou de destin qu'une table distribue et dépense
- [`tilttek/card-deck`](https://github.com/TiltTek/card-deck) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/card-deck)) — Des paquets de cartes mélangés, tirés et défaussés
- [`tilttek/heraldry`](https://github.com/TiltTek/heraldry) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/heraldry)) — Des armoiries tirées d'une graine, blasonnées en anglais et en français, en SVG sûr
- [`tilttek/luck-tokens-bundle`](https://github.com/TiltTek/luck-tokens-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/luck-tokens-bundle)) — Les jetons de chance, d'inspiration et de destin des tables d'une application Symfony, chaque mouvement gardé en base

</details>

<details>
<summary><b>À la table</b> — ✅ 30</summary>

- [`tilttek/table-safety`](https://github.com/TiltTek/table-safety) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/table-safety)) — Des outils de sécurité pour les jeux de table : lignes et voiles, signaux anonymes, crédits
- [`tilttek/table-safety-bundle`](https://github.com/TiltTek/table-safety-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/table-safety-bundle)) — Les outils de sécurité dans Symfony, avec modèles de séance zéro
- [`tilttek/table-presence`](https://github.com/TiltTek/table-presence) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/table-presence)) — Qui est à la table en ligne, absent ou en pause
- [`tilttek/table-rules`](https://github.com/TiltTek/table-rules) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/table-rules)) — Les règles maison écrites et acceptées, et les variantes qu'une table choisit
- [`tilttek/spotlight`](https://github.com/TiltTek/spotlight) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/spotlight)) — Partager le temps de jeu et voir qui attend son tour
- [`tilttek/initiative-cards`](https://github.com/TiltTek/initiative-cards) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/initiative-cards)) — Le suivi d'initiative en cartes
- [`tilttek/gm-screen`](https://github.com/TiltTek/gm-screen) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/gm-screen)) — L'écran du meneur, à l'écran ou imprimé
- [`tilttek/session-prep`](https://github.com/TiltTek/session-prep) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/session-prep)) — La préparation d'une séance : scènes, PNJ, notes
- [`tilttek/gm-tips`](https://github.com/TiltTek/gm-tips) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/gm-tips)) — Les conseils au meneur, selon la situation
- [`tilttek/player-knowledge`](https://github.com/TiltTek/player-knowledge) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/player-knowledge)) — Ce que savent les joueurs, séparé de ce que savent leurs personnages
- [`tilttek/handouts`](https://github.com/TiltTek/handouts) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/handouts)) — Les documents remis aux joueurs pendant la partie
- [`tilttek/soundboard`](https://github.com/TiltTek/soundboard) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/soundboard)) — Les ambiances et les effets sonores d'une séance
- [`tilttek/soundboard-bundle`](https://github.com/TiltTek/soundboard-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/soundboard-bundle)) — La table de sons d'une table : un lecteur dans chaque navigateur et la télécommande du MJ, en direct par Mercure
- [`tilttek/rpg-systems`](https://github.com/TiltTek/rpg-systems) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/rpg-systems)) — Le référentiel des systèmes de jeu : caractéristiques, dés, termes
- [`tilttek/reference-tables`](https://github.com/TiltTek/reference-tables) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/reference-tables)) — Les tables de référence d'un système
- [`tilttek/rules-lookup`](https://github.com/TiltTek/rules-lookup) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/rules-lookup)) — La recherche dans les règles d'un système, SRD compris
- [`tilttek/flashcards`](https://github.com/TiltTek/flashcards) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/flashcards)) — Apprendre les règles d'un système par cartes à répétition espacée
- [`tilttek/encounter`](https://github.com/TiltTek/encounter) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/encounter)) — Une rencontre composée et équilibrée selon le système
- [`tilttek/grid`](https://github.com/TiltTek/grid) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/grid)) — Grilles carrées, hexagonales, isométriques ou absentes, alignement et DPI ; des outils, jamais une table virtuelle
- [`tilttek/rpg-data-fate-core`](https://github.com/TiltTek/rpg-data-fate-core) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/rpg-data-fate-core)) — Les règles de Fate Core et Fate Accelerated, vérifiées contre le SRD officiel, avec leur mention CC BY 3.0
- [`tilttek/rpg-data-pf2e`](https://github.com/TiltTek/rpg-data-pf2e) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/rpg-data-pf2e)) — Les jets, règles variantes, DD et budgets de rencontre de Pathfinder 2e, avec leur avis de licence ORC
- [`tilttek/rpg-data-srd-5.1`](https://github.com/TiltTek/rpg-data-srd-5.1) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/rpg-data-srd-5.1)) — Les règles 5e du SRD 5.1, vérifiées contre le PDF officiel, avec leur mention CC BY 4.0
- [`tilttek/rpg-data-srd-5.2`](https://github.com/TiltTek/rpg-data-srd-5.2) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/rpg-data-srd-5.2)) — Les règles 5e du SRD 5.2.1, vérifiées contre le PDF officiel, avec leur mention CC BY 4.0
- [`tilttek/rpg-data-firelights`](https://github.com/TiltTek/rpg-data-firelights) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/rpg-data-firelights)) — Les approches, actions, malédictions et valeurs de cartes de Firelights, avec la mention qu'elles exigent
- [`tilttek/rpg-data-dungeon-world`](https://github.com/TiltTek/rpg-data-dungeon-world) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/rpg-data-dungeon-world)) — Les classes, manœuvres, sorts, équipement et monstres de Dungeon World, avec les mentions qu'ils exigent
- [`tilttek/rpg-data-charge`](https://github.com/TiltTek/rpg-data-charge) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/rpg-data-charge)) — Les actions, réserves de dés, conséquences et horloges de Charge, avec les mentions qu'elles exigent
- [`tilttek/rpg-data-breathless`](https://github.com/TiltTek/rpg-data-breathless) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/rpg-data-breathless)) — Les compétences, dés dégressifs, butins et tables aléatoires de Breathless, avec leur avis de licence ORC
- [`tilttek/rpg-data-boundless`](https://github.com/TiltTek/rpg-data-boundless) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/rpg-data-boundless)) — Les attributs, réserves de dés, ennemis et tables aléatoires de Boundless, avec leur avis de licence ORC
- [`tilttek/rpg-data-basic-roleplaying`](https://github.com/TiltTek/rpg-data-basic-roleplaying) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/rpg-data-basic-roleplaying)) — Les caractéristiques, compétences, professions, pouvoirs et armures de Basic Roleplaying, avec leur avis de licence ORC
- [`tilttek/rpg-data-24xx`](https://github.com/TiltTek/rpg-data-24xx) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/rpg-data-24xx)) — Les compétences, dés, équipement et résultats de 24XX, avec la mention qu'ils exigent

</details>

<details>
<summary><b>Personnages</b> — ✅ 11</summary>

- [`tilttek/character-sheet`](https://github.com/TiltTek/character-sheet) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/character-sheet)) — La fiche de personnage selon le système : caractéristiques calculées, équipement
- [`tilttek/inventory`](https://github.com/TiltTek/inventory) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/inventory)) — L'inventaire d'un personnage et son encombrement
- [`tilttek/conditions`](https://github.com/TiltTek/conditions) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/conditions)) — Les états et les effets : poisons, maladies, mutations, membres perdus
- [`tilttek/party`](https://github.com/TiltTek/party) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/party)) — Le groupe d'une campagne, ce qu'il partage, et sa composition équilibrée
- [`tilttek/random-character`](https://github.com/TiltTek/random-character) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/random-character)) — Le personnage tiré au hasard, prêt à jouer
- [`tilttek/token-maker`](https://github.com/TiltTek/token-maker) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/token-maker)) — Les jetons de table virtuelle tirés d'une image
- [`tilttek/relationships`](https://github.com/TiltTek/relationships) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/relationships)) — Les liens entre personnages et PNJ, et leur évolution
- [`tilttek/polyglot`](https://github.com/TiltTek/polyglot) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/polyglot)) — Les langues qu'un personnage parle et lit, et ce qu'il comprend d'un texte
- [`tilttek/character-retirement`](https://github.com/TiltTek/character-retirement) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/character-retirement)) — La retraite ou la mort d'un personnage, et son mémorial
- [`tilttek/crafting`](https://github.com/TiltTek/crafting) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/crafting)) — Les recettes d'objets qui combinent ou font évoluer des objets
- [`tilttek/random-character-bundle`](https://github.com/TiltTek/random-character-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/random-character-bundle)) — Le bouton du personnage tiré au hasard dans Symfony, partagé par sa graine

</details>

<details>
<summary><b>Campagnes et mondes</b> — ✅ 19 · 🧪 2</summary>

- [`tilttek/session-scheduler`](https://github.com/TiltTek/session-scheduler) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/session-scheduler)) — Les séances d'une campagne : récurrence, absences, report
- [`tilttek/campaign-wiki`](https://github.com/TiltTek/campaign-wiki) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/campaign-wiki)) — Le wiki d'une campagne et les secrets du meneur
- [`tilttek/journal`](https://github.com/TiltTek/journal) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/journal)) — Un journal à genres : résumés de séance, journaux de personnage et de jeu solo
- [`tilttek/campaign-stats`](https://github.com/TiltTek/campaign-stats) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/campaign-stats)) — Les statistiques d'une campagne
- [`tilttek/factions`](https://github.com/TiltTek/factions) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/factions)) — Les factions, leur réputation et leurs horloges
- [`tilttek/downtime`](https://github.com/TiltTek/downtime) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/downtime)) — Les activités entre deux aventures : métier, recherche, entraînement
- [`tilttek/in-character-mail`](https://github.com/TiltTek/in-character-mail) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/in-character-mail)) — Le courrier en personnage entre les séances, lu par le meneur
- [`tilttek/legacy-campaign`](https://github.com/TiltTek/legacy-campaign) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/legacy-campaign)) — Les campagnes héritage et leurs changements permanents
- [`tilttek/west-marches`](https://github.com/TiltTek/west-marches) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/west-marches)) — Les campagnes ouvertes à plusieurs meneurs et à des tables changeantes
- [`tilttek/pbp`](https://github.com/TiltTek/pbp) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/pbp)) — La partie par messages, en fils de scène
- [`tilttek/homebrew-hub`](https://github.com/TiltTek/homebrew-hub) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/homebrew-hub)) — Les règles maison partagées, notées et reprises d'une table à l'autre
- [`tilttek/fantasy-calendar`](https://github.com/TiltTek/fantasy-calendar) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/fantasy-calendar)) — Les calendriers imaginaires
- [`tilttek/weather`](https://github.com/TiltTek/weather) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/weather)) — La météo du monde du jeu : saisons et zones climatiques, conditions qui suivent la veille, reproductible à partir d'une graine
- [`tilttek/travel`](https://github.com/TiltTek/travel) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/travel)) — Les voyages, leurs durées et leurs aléas
- [`tilttek/puzzle-builder`](https://github.com/TiltTek/puzzle-builder) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/puzzle-builder)) — Des énigmes vérifiées sur le serveur : réponses normalisées, propositions bornées, indices par paliers, graphe de déverrouillage
- [`tilttek/player-handbook`](https://github.com/TiltTek/player-handbook) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/player-handbook)) — Le manuel du joueur d'une campagne
- [`tilttek/journal-bundle`](https://github.com/TiltTek/journal-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/journal-bundle)) — Le journal d'une campagne dans Symfony : entrées et blocs gardés par version, exportés et effacés
- [`tilttek/hexcrawl`](https://github.com/TiltTek/hexcrawl) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/hexcrawl)) — Le terrain d'une exploration par hexagones, tiré d'une graine : relief, niveau de la mer, rivières et montées d'un trajet
- [`tilttek/session-scheduler-bundle`](https://github.com/TiltTek/session-scheduler-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/session-scheduler-bundle)) — Les séances d'une campagne dans Symfony : récurrence, absences et report, au-dessus de session-scheduler
- `tilttek/campaign-archive` · 🧪 en incubation — Les sections d'une campagne écrites dans une archive ZIP, lues et restaurées
- `tilttek/campaign-archive-bundle` · 🧪 en incubation — Les écrans d'exportation et d'importation d'une campagne dans Symfony

</details>

<details>
<summary><b>Trouver des joueurs et soirées de jeux</b> — ✅ 12</summary>

- [`tilttek/game-catalog`](https://github.com/TiltTek/game-catalog) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/game-catalog)) — Un catalogue de jeux unique que chaque site active : BoardGameGeek, RPGGeek, saisie, errata
- [`tilttek/looking-for-group`](https://github.com/TiltTek/looking-for-group) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/looking-for-group)) — Trouver des joueurs par système, par lieu ou en ligne
- [`tilttek/game-night`](https://github.com/TiltTek/game-night) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/game-night)) — Les soirées de jeux d'un club ou d'une boutique : tables, jeux, inscriptions
- [`tilttek/tournament`](https://github.com/TiltTek/tournament) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/tournament)) — Les tournois en rondes suisses ou à élimination, et leurs appariements
- [`tilttek/math-trade`](https://github.com/TiltTek/math-trade) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/math-trade)) — L'échange de jeux en chaîne : la plus longue chaîne calculée, chacun donne un jeu et en reçoit un
- [`tilttek/game-shelf`](https://github.com/TiltTek/game-shelf) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/game-shelf)) — L'étagère de jeux d'un membre et sa liste de souhaits priorisée
- [`tilttek/play-log`](https://github.com/TiltTek/play-log) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/play-log)) — Le journal des parties jouées, aux joueurs anonymes par défaut
- [`tilttek/rating`](https://github.com/TiltTek/rating) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/rating)) — Le classement Elo par jeu, privé par défaut, avec un mode amical sans cote
- [`tilttek/looking-for-group-bundle`](https://github.com/TiltTek/looking-for-group-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/looking-for-group-bundle)) — Recherche de groupe dans une application Symfony : annonces et recherches de tables sur matchmaking-bundle, avec les détails et les messages de candidature gardés dans Doctrine DBAL
- [`tilttek/play-log-bundle`](https://github.com/TiltTek/play-log-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/play-log-bundle)) — Le journal des parties dans Symfony : scores et gagnants, places que chaque membre confirme, statistiques des membres et des groupes
- [`tilttek/game-shelf-bundle`](https://github.com/TiltTek/game-shelf-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/game-shelf-bundle)) — Les étagères de jeux dans Symfony : jeux possédés, échangés et souhaités, import de collection et choix de qui les voit
- [`tilttek/game-night-bundle`](https://github.com/TiltTek/game-night-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/game-night-bundle)) — Les soirées de jeux dans Symfony : inscription avec un invité, liste d'attente, tables et votes sur les jeux que prévoient les hôtes

</details>

<details>
<summary><b>Jeux et concours</b> — ✅ 15 · 🧪 1</summary>

- [`tilttek/quiz`](https://github.com/TiltTek/quiz) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/quiz)) — Les jeux-questionnaires : questions, minuterie, score
- [`tilttek/bingo`](https://github.com/TiltTek/bingo) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/bingo)) — Le bingo aux cartes tirées d'un secret du serveur, cartes imprimées vérifiables
- [`tilttek/mini-games`](https://github.com/TiltTek/mini-games) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/mini-games)) — Les petits jeux qui se jouent dans le site
- [`tilttek/tavern-games`](https://github.com/TiltTek/tavern-games) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/tavern-games)) — Les jeux de taverne d'un univers de jeu, jouables en ligne
- [`tilttek/escape-room`](https://github.com/TiltTek/escape-room) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/escape-room)) — Les jeux d'évasion : énigmes enchaînées, indices, chronomètre
- [`tilttek/murder-mystery`](https://github.com/TiltTek/murder-mystery) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/murder-mystery)) — Les soirées meurtre et mystère : rôles, indices, révélation
- [`tilttek/cosplay-contest`](https://github.com/TiltTek/cosplay-contest) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/cosplay-contest)) — Le concours de costumes : inscriptions, passage, jury et vote du public
- [`tilttek/cosplay-progress`](https://github.com/TiltTek/cosplay-progress) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/cosplay-progress)) — Le journal d'un costume en cours, étape par étape
- [`tilttek/score-sheets`](https://github.com/TiltTek/score-sheets) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/score-sheets)) — Les feuilles de score
- [`tilttek/deck-builder`](https://github.com/TiltTek/deck-builder) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/deck-builder)) — Des paquets de cartes selon les règles déclarées d'un format, chaque infraction lisible, sans catalogue d'éditeur
- [`tilttek/game-engine`](https://github.com/TiltTek/game-engine) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/game-engine)) — Des jeux au tour par tour en journal de coups, hasard engagé d'avance, rejeu
- [`tilttek/game-engine-bundle`](https://github.com/TiltTek/game-engine-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/game-engine-bundle)) — Des tables de jeu dans Symfony : sièges opaques, DBAL, verrou, Mercure privé
- [`tilttek/turn-clock`](https://github.com/TiltTek/turn-clock) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/turn-clock)) — Les horloges de tour : temps initial, temps par coup, coups par jour
- [`tilttek/escape-room-bundle`](https://github.com/TiltTek/escape-room-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/escape-room-bundle)) — Les jeux d'évasion dans Symfony : la console de l'animateur, les indices en temps réel et les séances réservables
- [`tilttek/cosplay-contest-bundle`](https://github.com/TiltTek/cosplay-contest-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/cosplay-contest-bundle)) — Le concours de costumes dans Symfony : inscriptions et liste d'attente, jury, ordre de passage, vote du public par badge et prix
- `tilttek/jam` · 🧪 en incubation — Les concours de création à thème et à échéance : soumissions, votes et jury

</details>

<details>
<summary><b>Loisirs</b> — ✅ 6 · 🧪 1</summary>

- [`tilttek/wargame-army`](https://github.com/TiltTek/wargame-army) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/wargame-army)) — Des listes d'armée sur un moteur générique, contre un catalogue que fournit l'application
- [`tilttek/minis-tracker`](https://github.com/TiltTek/minis-tracker) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/minis-tracker)) — Le suivi des figurines achetées, montées et peintes
- [`tilttek/paint-recipes`](https://github.com/TiltTek/paint-recipes) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/paint-recipes)) — Les recettes de peinture des figurines : couleurs, étapes, photos
- [`tilttek/reading-quests`](https://github.com/TiltTek/reading-quests) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/reading-quests)) — Les quêtes de lecture d'un livre
- [`tilttek/writing-goals`](https://github.com/TiltTek/writing-goals) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/writing-goals)) — Les objectifs d'écriture d'un auteur : un plan qui suit les jours où il écrit, sans série à briser
- [`tilttek/reading-quests-bundle`](https://github.com/TiltTek/reading-quests-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/reading-quests-bundle)) — Les quêtes de lecture dans Symfony : la place de chaque lecteur dans un livre, pages ou minutes comptées une fois, objectifs annuels
- `tilttek/geocache-quests` · 🧪 en incubation — Les quêtes de géocache

</details>

<details>
<summary><b>Grandeur nature</b> — ✅ 6 · 🧪 2</summary>

- [`tilttek/larp-characters`](https://github.com/TiltTek/larp-characters) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/larp-characters)) — Les personnages d'un grandeur nature et leurs fiches
- [`tilttek/larp-checkin`](https://github.com/TiltTek/larp-checkin) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/larp-checkin)) — L'accueil des joueurs sur le terrain
- [`tilttek/larp-economy`](https://github.com/TiltTek/larp-economy) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/larp-economy)) — La monnaie et les échanges d'un grandeur nature
- [`tilttek/larp-crafting`](https://github.com/TiltTek/larp-crafting) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/larp-crafting)) — L'artisanat d'un grandeur nature
- [`tilttek/larp-timeline`](https://github.com/TiltTek/larp-timeline) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/larp-timeline)) — La ligne du temps de l'univers et des événements d'un grandeur nature
- [`tilttek/larp-rules-quiz`](https://github.com/TiltTek/larp-rules-quiz) · ✅ publié ([Packagist](https://packagist.org/packages/tilttek/larp-rules-quiz)) — Le questionnaire sur les règles avant le premier jeu
- `tilttek/larp-spells` · 🧪 en incubation — Les sorts d'un grandeur nature
- `tilttek/larp-plots` · 🧪 en incubation — L'écriture des intrigues d'un grandeur nature, liées à ses personnages

</details>


### Participer

- 💬 Questions et idées : [Discussions](https://github.com/orgs/TiltTek/discussions)
- 🐛 Bogues et demandes de fonctions : un ticket dans le dépôt concerné
- 🤝 [Contribuer](https://github.com/TiltTek/.github/blob/main/CONTRIBUTING.md) ·
  [Code de conduite](https://github.com/TiltTek/.github/blob/main/CODE_OF_CONDUCT.md) ·
  [Sécurité](https://github.com/TiltTek/.github/blob/main/SECURITY.md) ·
  [Soutien](https://github.com/TiltTek/.github/blob/main/SUPPORT.md)
- 🌐 [tilttek.com](https://tilttek.com) · projet frère : [PHIL](https://github.com/parler-haut-interagir-librement)
