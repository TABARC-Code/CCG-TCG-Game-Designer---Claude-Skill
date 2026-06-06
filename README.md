# Card Game Designer Skill

**A modular design system for building, balancing, testing, refitting, and operating CCGs, TCGs, LCGs, deck builders, and expandable card games.**

Author: **TABARC-Code**  
Skill name: `card-game-designer`  
Version noted in skill metadata: `2.0`

This repository contains a specialist card game design skill. Not hopefully the vague sort that throws out a handful of flashy cards and hopes the table forgives it. This is a working design framework for card games as systems: turn structures, card anatomy, resource engines, faction identity, rarity models, playtest loops, organised play, production constraints, and long-term meta health.

It’s built for designers who need the machinery to hold together. and hekp wirj on ideas and get your fabe design up abd playtest running.

so a good card game is not just a pile of interesting effects. It is a clockwork argument. Every card asks a question. Every faction answers in its own accent. Every resource system tells the player what kind of tension they’re living inside.

This skill is designed to help with that work.

## What this is

`card-game-designer` is a Claude-compatible skill package for structured card game development. It works as a design studio in a box, with doctrine split into modular reference files so the assistant can load the right material for the job instead of guessing from general memory.

It can support:

- Original CCG and TCG design
- Expandable card games and living card games
- Deck builder systems
- Faction and keyword design
- Starter decks and booster ecosystems
- Draft, sealed, constructed, casual, and tournament formats
- Balance audits and power curve checks
- Card templating and rules wording
- Legacy game refits and modernisation passes
- Digital CCG design and live service considerations
- Playtesting protocols and persona-based reports
- Physical production, accessibility, and publishing constraints

The skill’s bias is simple: **make the game playable first**.

Theme matters. Cool cards matter. Lore matters. But if the first session collapses under ambiguous timing windows, one dominant combo deck, or a resource system that strangles half the table, the rest is theatre smoke.

## Core design stance

The skill follows several recurring principles.

### Playability before ornament

Cards should create decisions, not merely decoration. If a mechanic sounds clever but produces no meaningful choice, it is probably dead weight. So uts fairly ruthless and kills, if thats hurtful to your clever 
ruke, tough. Been there. 

Note: it also works on the principles of you are not designing Chess. so the gabe should have clever synergy abd asymmetry.

### Elegance over bloat

Complexity is allowed. Mud is not!. The skill prefers small rules with deep consequences, clean language, tight numbers, and repeatable procedures that survive blind playtesting.

### Asymmetry with discipline

Factions should feel genuinely different. That does not mean every faction gets a shiny gimmick-shaped hat and a private rulebook. Mechanical identity needs boundaries, weaknesses, and pressure points.

### Balance as a live process

A game is not balanced because one designer stared at it for an afternoon. The skill treats balance as basically an evidence loop: hypotheses, playtest data, dominant strategy audits, fixes, retests, and version notes.

### Expansion space matters

A card game that burns through all its ideas in Set One is already in trouble. The framework considers future cards, future formats, future factions, future product lines, and the dull but important business of not power-creeping yourself into a ditch.

## Repository structure

```text
card-game-designer/
├── SKILL.md
├── references/
│   ├── A-design-philosophy.md
│   ├── B-card-anatomy.md
│   ├── C-game-structure.md
│   ├── D-resource-systems.md
│   ├── E-faction-keyword-engine.md
│   ├── F-balance-and-meta.md
│   ├── G-expansion-design.md
│   ├── H-player-archetypes.md
│   ├── I-theme-and-world.md
│   ├── J-monetisation-formats.md
│   ├── K-refit-and-modernisation.md
│   ├── L-rules-writing.md
│   ├── M-playtesting-protocols.md
│   ├── N-traditional-game-formats.md
│   ├── O-physical-production.md
│   ├── P-persona-modes.md
│   ├── Q-digital-ccg.md
│   ├── R-ccg-case-studies.md
│   └── S-deck-builder-and-formats.md
└── evals/
    └── default-test-suite.md
```

`SKILL.md` is the hub. It describes the skill, routes user requests to the correct reference modules, and provides crisis handling for common card game design failures.

The `references/` folder contains the working doctrine. Each module has a narrow job. Together they form a full card game design pipeline.

The `evals/` folder contains test material for checking whether the skill behaves correctly against representative design tasks.

## Module map

| Module | Focus | Typical use |
| --- | --- | --- |
| A | Design Philosophy | Core theory, elegance, decision space, agency, low-number design |
| B | Card Anatomy | Card templates, card types, rarity, keywords, visual hierarchy |
| C | Game Structure | Turn structure, zones, deck construction, win conditions, multiplayer |
| D | Resource Systems | Mana, energy, land, sacrifice systems, tempo, resource caps |
| E | Faction and Keyword Engine | Faction identity, keyword webs, asymmetry, neutral cards |
| F | Balance and Meta | Power curves, combo detection, bans, meta health, power creep |
| G | Expansion Design | Set structures, release cadence, promos, expansion as balance tool |
| H | Player Archetypes | Creative, power, competitive, collector, beginner, lapsed player needs |
| I | Theme and World | Knitted theme, lore delivery, faction flavour, IP adaptation |
| J | Monetisation and Formats | TCG, CCG, LCG economics, boosters, starters, secondhand markets |
| K | Refit and Modernisation | Legacy games, errata, rotation, rules rewrites, ban list revision |
| L | Rules Writing | Rulebook structure, terminology, glossaries, timing, tournament docs |
| M | Playtesting Protocols | Blind tests, persona tests, data collection, alpha strike detection |
| N | Traditional Game Formats | Trick-taking, rummy, shedding, climbing, poker-family structures |
| O | Physical Production | Prototypes, card stock, accessibility, packaging, crowdfunding |
| P | Persona Modes | Forge, Audit, Retheme, DevOps, Playtest, Pitch, Community |
| Q | Digital CCG | UI, RNG, async play, AI opponents, ladders, onboarding, QoL |
| R | CCG Case Studies | Hearthstone, Gwent, Artifact, Runeterra, Marvel Snap, market entry |
| S | Deck Builders and Formats | Deck builder design, enemy design, live formats, market survival |

## Operating modes

The skill uses two main thinking patterns.

### Slime Mould Mode

Used for rules, systems, loops, timings, costs, resource structures, and mechanical problem-solving.

It spreads through the design space, tests routes, abandons dead ends, and reinforces the paths that actually work. This is the mode for finding bottlenecks, overcomplicated phases, false choices, dominant strategies, degenerate loops, and awkward rules grit hiding under the tablecloth.

Use it for prompts like:

```text
Audit this resource system and identify where it breaks.
```

```text
Design a cleaner turn structure for this faction card game.
```

```text
Find the dominant strategy risk in this starter deck pool.
```

### Ant Colony Mode

Used for worldbuilding, faction identity, product structure, set design, card pools, player experience, and commercial planning.

It dispatches specialist perspectives in parallel: rules clarity, balance, faction identity, card wording, new player experience, competitive play, casual fun, expansion design, art direction, lore, economy, draft format, edge cases, layout, and playtester simulation.

Use it for prompts like:

```text
Design the first expansion for this game.
```

```text
Build five faction identities with mechanical weaknesses and future set hooks.
```

```text
Create a starter product line for beginners, collectors, and competitive players.
```

## Common workflows

### Start a new CCG or TCG

1. Establish genre, audience, play time, player count, complexity, core fantasy, and product assumptions.
2. Write three to five design pillars.
3. Build the core loop.
4. Define card anatomy and zones.
5. Select a resource system.
6. Build factions, keywords, and weaknesses.
7. Create starter decks.
8. Design a first set skeleton.
9. Test against player archetypes.
10. Produce rules, glossary, balance notes, and expansion hooks.

### Audit an existing design

The skill looks for:

- Dominant strategies
- Dead cards
- Mandatory inclusions
- Unclear timing windows
- Over-efficient card draw
- Resource denial problems
- First-turn advantage
- Miserable repeated effects
- Keyword collision
- Rarity-to-power problems
- Beginner failure points
- Expansion bottlenecks

It reports problems directly, then suggests fixes in priority order.

### Refit an older card game

The refit workflow preserves the soul of the original game while modernising the parts that no longer carry their own weight.

Typical refit work includes:

- Updating rules language
- Quarantining broken legacy cards
- Reworking obsolete keywords
- Creating rotation or format structures
- Revising ban lists
- Rebuilding starter products
- Producing a public change explanation

### Build an expansion

Expansion work is not just “more cards”. The skill checks whether the set adds real decision space, supports underused archetypes, preserves balance, and leaves room for the next release.

Expansion outputs can include:

- Set pillars
- New mechanics
- Returning mechanics
- Draft archetypes
- Common and uncommon skeletons
- Rare and mythic design roles
- Promo strategy
- Release event structure
- Balance intervention notes
- Future set hooks

## Example prompts

```text
Use Slime Mould Mode. Audit this turn structure for bottlenecks, false choices, and first-turn advantage.
```

```text
Use Ant Colony Mode. Design four factions for a grimy industrial fantasy TCG, each with a keyword package, weakness, resource relationship, and visual identity.
```

```text
Create a 60-card starter deck pair for a beginner-friendly duelling card game. Include card roles, rarity assumptions, and teaching order.
```

```text
Run a persona-based playtest simulation using new player, kitchen-table casual, competitive optimiser, rules lawyer, draft player, engine builder, and accessibility-focused player perspectives.
```

```text
Modernise this legacy CCG ruleset. Preserve the core identity, but rewrite timing, keywords, and card text into current rulebook language.
```

## Output style

The skill is designed to produce practical design documents rather than glossy nonsense.

Expected outputs may include:

- Game concept summaries
- Design pillars
- Rulebook drafts
- Card type definitions
- Keyword glossaries
- Faction identity stacks
- Example cards with purpose annotations
- Starter deck outlines
- Booster structures
- Set skeletons
- Balance risk logs
- Playtest reports
- Organised play notes
- Expansion roadmaps
- Change logs

The writing style is direct, occasionally dry, and built around usable decisions. It should read like a designer with coffee cooling beside the keyboard, not a marketing brochure wearing a lanyard.

## Design quality checks

Before a response is considered useful, the skill should test the work against these questions:

- Does this function at the table without the designer explaining it in person?
- Can a new player read the rule and perform the action?
- Does every card or rule create a meaningful decision?
- Is the strongest strategy also the most boring one?
- Does the resource system create tension or paperwork?
- Are factions distinct without becoming private mini-games?
- Are rarity and power drifting into pay-to-win territory?
- Can this design survive expansion?
- Is the language precise enough for rules lawyers and plain enough for tired humans?

That last one matters. Tired humans are the real final boss of rulebook design.

## Installation

Place the `card-game-designer/` folder inside the relevant skills directory for your Claude-compatible setup.

The expected package root is:

```text
card-game-designer/SKILL.md
```

Keep the `references/` folder beside `SKILL.md`. The hub file depends on those modules for routing and doctrine.

## Usage notes

The skill is strongest when the prompt gives it the real constraints. Useful constraints include:

- Target play time
- Player count
- Intended age or complexity level
- Physical or digital format
- Deck size
- Desired product model
- Comparable games
- Setting and tone
- Whether the goal is casual, competitive, or hybrid
- Current known problems

Bad input produces broad answers. Specific input produces design work.

## Limitations

This skill can structure, audit, and prototype design work. It cannot prove final balance without real human playtesting, table data, production tests, and repeated revisions.

It should not be treated as a magic oracle. It is closer to a sharp design bench: useful, a little unforgiving, and much better when someone keeps feeding it actual test results.

## Author

Created by **TABARC-Code**.

GitHub: `https://github.com/TABARC-Code/`

## Licence

No licence is assumed from this README. Add the intended licence file before public release, especially if this repository will be shared, forked, packaged, or used commercially.
