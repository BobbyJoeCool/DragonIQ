# DragonIQ build plan

DragonIQ is a solo D&D table where you are the Dungeon Master and the computer plays the party. Three to five AI characters, each with its own personality, goals and character sheet, react to your scenes, argue with each other, and roll when you call for checks. It is for practicing DM skills, rehearsing tricky situations, brainstorming story ideas, and playing when there's no group available.

Status: draft, Dec 17, 2026. Nothing is built yet.

## 1. Scope

**In v1**

- Text chat, theatre of the mind. No maps, tokens, images or voice.
- You narrate as the DM. The party responds in character, one or several at a time.
- 3 to 5 party members. Each one is independent: its own personality, motives, fears, opinions of the others, and memory of the campaign. Characters can disagree, interrupt, and refuse.
- You call for rolls in plain language ("Thorn, make a Stealth check", "everyone roll a Dexterity save", "Mira attacks the goblin"). The app rolls with the right modifiers, applies the result to the sheet, and the character reacts.
- A full character sheet per party member, built on the D&D 2024 rules (SRD 5.2.1): ability scores, skills, proficiencies, HP, AC, spell slots, spells, features, inventory, conditions. Sheets level up.
- Campaigns and sessions that save and resume.
- Practice tools: a scenario mode that throws situations at you to handle, and a brainstorm mode for events, hooks and NPCs.
- Works on iPhone, iPad/tablet and Mac as an installable web app.

**Not in v1**

- Multiple human players, sharing, or accounts beyond one user (v1 has one passkey-protected user).
- Characters learning monster AC from play (planned as a later option).
- Rules outside the SRD (no non-SRD classes, subclasses, spells or settings).
- The AI acting as DM.

## 2. The core rule: code owns the numbers

The AI decides what characters say, want and try. Code decides everything with a number in it.

| Code does | The AI does |
| --- | --- |
| Rolls dice, applies modifiers, advantage, proficiency | Chooses what the character attempts and how they say it |
| Tracks HP, spell slots, conditions, inventory | Reacts to success, failure, damage and danger |
| Validates that a spell or feature is actually available | Picks which spell or feature fits the moment |
| Applies level-up choices to the sheet | Proposes level-up choices in character |

The AI reads the current sheet in its prompt and asks for actions through tool calls (for example `cast_spell`, `use_item`). Code checks and applies them. This keeps sheets correct even when a free model is weak at math, and it is the most interesting engineering in the project for a portfolio reader.

## 3. Architecture

```mermaid
flowchart LR
    subgraph Devices[iPhone · iPad · Mac]
        PWA[DragonIQ web app]
    end
    subgraph Voyager[Voyager · Ubuntu]
        APP[DragonIQ<br/>Next.js + SQLite]
        HQ[HailIQ]
    end
    subgraph Janeway[Janeway]
        OL[Ollama]
    end
    PWA -- Tailscale --> APP
    APP -- hailiq-apps network --> HQ
    APP -- Tailscale --> OL
    HQ --> Cloud[Free cloud models<br/>paid only if enabled]
```

- **App:** Next.js (App Router, TypeScript), one Docker container on Voyager, reached over Tailscale only. Installable as a PWA on all three devices.
- **Data:** SQLite (Drizzle ORM) in a mounted volume, with nightly backups.
- **Model layer:** one OpenAI-compatible client with two backends, since both HailIQ and Ollama speak the OpenAI chat format.
  - **HailIQ** on Voyager over the `hailiq-apps` Docker network. DragonIQ gets its own app key with `default_mode: free` and `paid_allowed: false`.
  - **Ollama** on Janeway over Tailscale, for fully local play.
- **Paid models are opt-in.** A setting in DragonIQ, off by default. When on, requests send `mode: free-first` (or `paid` if you choose it), and HailIQ must also have `paid_allowed: true` for DragonIQ. Both switches must be on, and HailIQ's monthly cap still applies.
- **Model config file:** a `config/models.yaml` maps roles to models (for example `party.voice`, `party.director`, `rules.parser`, `brainstorm`), each pointing at a HailIQ alias or an Ollama model. Nothing else in the code names a model.

## 4. How a turn works

1. You send a message as the DM (narration, an NPC line, or a roll call).
2. **Roll parser:** if the message calls for rolls, a small model call (or a rule-based parser first) turns it into structured requests: who, what kind of roll, which ability or skill, DC if you gave one. Code rolls and records results.
3. **Director:** a cheap model call decides who reacts and in what order, based on the scene, each character's personality, and who has been quiet. Usually 1 to 3 characters, not all 5 every time.
4. **Each character speaks** in its own model call with its own system prompt: personality card, current sheet summary, private goals, relationships, and recent memory. Characters see what the others just said, so they can argue.
5. Actions the characters take come back as tool calls that code validates and applies to the sheets.
6. Everything is saved, turn by turn, so the DM can rewind to an earlier turn to take back a mistake. Long campaigns get summarized into per-character memory so prompts stay small.

## 5. Characters

- **Personality card:** name, ancestry, class, background, alignment, voice and speech habits, ideals, bonds, flaws, fears, goals, and how they feel about each other party member.
- **Sheet:** SRD 5.2.1 data, versioned so a level-up is an undoable change.
- **Memory:** a running summary of what this character knows and cares about. Characters only know what they witnessed.
- **Creation:** DragonIQ generates a level 3 party (default: Cleric, Barbarian, Sorcerer, Rogue, Bard) with built-in friction (two who clash, one peacemaker, and so on). The DM can edit any character before play, build one by hand, or swap one in to replace a fallen character.

### 5.1 Party trackers

Each party member has a tracker that updates live as the game changes their sheet.

- **Phone:** a row of compact buttons (name, plus a red dot when hurt or down). Tapping one opens that character's full sheet.
- **Tablet and Mac:** a panel of small cards beside the chat, one per character. Each card shows name, class and level; HP as a bar with current, max and temporary HP; AC; conditions; concentration (and on what); spell slot pips; and death saves when at 0 HP. Tapping a card opens the full sheet.
- **Later version:** a portrait on each tracker and sheet.

### 5.2 Possible future home: DragonLedger Heroes

This feature might later move into DragonLedger Heroes. To keep that cheap, the rules engine (sheets, dice, checks, level-up) and the party engine (director, character calls, memory) live in their own packages with no Next.js code in them, so another app could reuse them.

**Importing a character from Heroes (later version).** Heroes already stores full characters (classes, features with snapshots, HP rolls, state, inventory, spells) in SQLite and has a mechanical-effects resolver. It has no character export yet. The plan: define one JSON character file, versioned, that Heroes exports and DragonIQ imports. DragonIQ's character model follows Heroes' types from the start, so the import is a straight mapping instead of a conversion. The imported character becomes an AI party member, and the DM adds a personality card.

## 6. Rules data

- **Source:** DragonLedger, Bob's D&D content database app (Electron, SQLite, Prisma). It already holds the 2024 SRD content imported from Open5e, structured the way a rules engine needs: classes with hit die, saving throws, proficiencies and caster type; class and subclass features by level; spells, species, backgrounds, items, conditions and feats.
- **A copy, not a live link.** DragonLedger runs only on the Mac, and DragonIQ runs on Voyager. DragonIQ has an import command (`npm run import:dragonledger`) that reads a DragonLedger export or its SQLite file into DragonIQ's own database. Re-run it when content changes.
- **Shared format.** DragonIQ reuses DragonLedger's `content-types` Zod schemas so both apps agree on the shape of a class, spell or feature.
- **SRD only in the repo.** The repo, its seed data, screenshots and demos use only the SRD 2024 source. A local instance may import other sources Bob owns, but that data is never committed. The import command takes a source allow-list, defaulting to the SRD source.
- **License:** the SRD 5.2.1 is published by Wizards of the Coast under Creative Commons Attribution 4.0 (https://www.dndbeyond.com/srd). The README and an in-app credits page carry the required attribution.

## 7. Phases

**Phase 0: model test (small).** Script that runs the same scene through candidate models (HailIQ `fast`/`smart`, a few Ollama models on Janeway) with 4 characters, and scores whether voices stay distinct, characters disagree, and nobody plays the DM. Results go in `docs/phase0-results.md` and pick the defaults.

**Phase 1: foundation.** Next.js app, Docker on Voyager, Tailscale access, PWA install, SQLite schema, model layer with both backends and the paid switch, DragonLedger import (SRD source by default) with checks on the data v1 uses, character sheet model based on Heroes' types, and the rules engine copied from DragonLedger Heroes (`src/engine`: dice, abilities, HP, combat, spells, conditions, resources, inventory, mechanical effects) into `packages/rules`, with its tests and a note of where it came from.

**Phase 2: the party.** Personality cards, director, per-character calls, roll parser, tool calls for actions, chat UI with character names and roll results, party trackers (phone buttons, tablet/Mac cards), save and resume.

**Phase 3: growth and memory.** Level-up flow, campaign summaries and per-character memory, rests and resource recovery.

**Phase 4: practice and planning.** Scenario practice mode, brainstorm mode, session recap export.

Each phase ends with tests passing, the README Status table updated, and a tagged release.

## 8. Portfolio

- Public repo `BobbyJoeCool/DragonIQ` with CI (lint, type check, tests) on every push.
- README with a short demo GIF, the architecture diagram, the "code owns the numbers" explanation, and the SRD attribution.
- Provider keys never live in this repo; DragonIQ holds only its own HailIQ key in `.env`.

## 9. Decisions

Made by Bob (Dec 16-17, 2026):

- Text only, theatre of the mind. 3 to 5 independent party members.
- D&D 2024 rules, SRD only.
- AI through HailIQ and local Ollama; paid models only when explicitly enabled.
- Rules data comes from DragonLedger (copied in by an import command), SRD only in the repo.
- Next.js. App runs where it can reach HailIQ (Voyager) and Ollama (Janeway). Public portfolio repo.

Made by Bob (Dec 17, 2026):

- **Ollama access:** reachable from Voyager over Tailscale. Ollama keeps listening on localhost on Janeway; `tailscale serve` forwards a tailnet-only port to it, so nothing else on Janeway changes.
- **Local models:** one ~12B 4-bit model (about 8 GB while loaded) plays every character. HailIQ is the default; Local mode is an opt-in setting.
- **Hosting:** the app runs on Voyager.
- **Party size:** 3 to 5 per campaign; the generated default party has 5.
- **Death is real**, following SRD death saves. In the fiction the party can Revivify a fallen member, or the DM replaces the character with a new one. Outside the fiction, the DM can take back mistakes (see section 4).
- **Leaving the party:** only in extreme cases, and only when the DM confirms it.

Made by Bob (Dec 17, 2026, continued):

- **The DM runs monsters and NPCs** and rolls their dice however they like. When a monster attacks, the DM asks the target "Does a 23 hit?" and the character answers from its AC on the sheet. The DM then gives damage ("the ogre hits Thorn for 12") and the app applies it. The app tracks the party's sheets and initiative order but never controls monsters.
- **Starting party:** DragonIQ generates a ready-to-play party at level 3, editable before play. The default party is 5 characters: Cleric, Barbarian, Sorcerer, Rogue, Bard.
- **No metagaming:** characters never see DCs or monster AC, and only know what their character witnessed. Later version: an optional setting where characters learn a monster's AC from play (a 17 hit, a 16 missed).
- **Sign-in:** a passkey login in v1.0, on top of Tailscale.
- **Rules engine:** copied from DragonLedger Heroes into DragonIQ for v1. Later, both apps move to one shared package.
- **Repo:** created private first, flipped public when the README is ready.

Still open: see the questions in the project thread (Dec 17).

## 10. Risks

- **Free models are inconsistent.** Mitigation: Phase 0 testing, fallback through HailIQ, and code owning all numbers.
- **Free tier limits.** A 5-character turn can be 6 to 7 model calls. Mitigation: the director only wakes the characters who'd react, and the cheap `fast` alias handles director and parser calls.
- **Latency.** Several calls per turn. Mitigation: stream each character's reply as it arrives, and run independent characters in parallel.
- **Rules data gaps.** DragonLedger stores some details as text (for example, spell slot tables come from caster type). Mitigation: the import validates everything v1 uses, and tests cover spell slots, class features by level and proficiency bonus.
- **Non-SRD content leaking into the repo.** Mitigation: SRD-only allow-list by default, local data git-ignored, and a CI check that seed data comes only from the SRD source.
