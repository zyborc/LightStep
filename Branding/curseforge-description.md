# LightStep

**A rotation helper for WoW Forever that works with secret values – not against them.**

LightStep shows your next spell as a big icon with a short timeline, lights it up on your action bar and
reviews every fight afterwards. It never reads values that WoW Forever hides in combat, so it keeps working
in combat without Lua errors.

![Echo display: Ashbringer sides in combat](https://media.forgecdn.net/attachments/2307/679/lightstep-1-ashbringer-combat-jpg.jpg)

> **Current focus: Retribution Paladin.** The Retribution rotation is the one that is played and tuned
> every day – seals, the Crusader opener on elites, Judgement / Holy Strike / Consecration, execute and
> undead/demon priorities, plus the **Echo display** for *Unsealed Wrath*.
> All other classes and specs already have a working rotation, but they are **first versions**: built
> from the class kits, tested much less. Feedback from those classes is very welcome (see below).

## What it does

- **Next spell** – one big icon, the following spells in a small timeline, an optional reason underneath
  ("Judgement ready", "Elite: Crusader opener").
- **Action bar glow** – the recommended button lights up: Blizzard bars, Bartender4, Dominos, ElvUI (and other
  LibActionButton bars) and Blizzard's Cooldown Manager.
- **Coach** – after each fight: share of casts that followed the recommendation, reaction time, unused GCD
  time, buffs that ran out (e.g. your seal), last 10 fights. Shift-click the minimap button to open it.
- **Priorities your way** – reorder or switch off every rule of a rotation (`/lstep prio`), per rotation
  options (e.g. which damage seal, Consecration from how many enemies).
- **Role detection** – group role, role buff (Righteous Fury) or form/stance (Bear Form, Defensive Stance)
  picks the rotation. Override with `/lstep role tank | dps | heal | auto`.
- **Masque** support, Edit Mode and `/lstep unlock` to move everything, German and English client.

![Proc alert and execute: Hammer of Wrath lights up below 20 %](https://media.forgecdn.net/attachments/2307/680/lightstep-2-proc-execute-jpg.jpg)

![Coach after a fight](https://media.forgecdn.net/attachments/2307/682/lightstep-4-coach-jpg.jpg)

![Priorities: reorder or switch off every rule](https://media.forgecdn.net/attachments/2307/683/lightstep-5-priorities-jpg.jpg)

## Retribution: Echo display

*Unsealed Wrath* stores copies of your seal and releases them when you switch seals. LightStep shows those
copies around your character – **drawn by Blizzard's own aura display**, so the stacks are exact, even in
combat where addons cannot read them. Styles: Echo arch, Ashbringer banner, Ashbringer arch, Ashbringer
sides, simple arcs, Blade of Light – or your own graphic. Colour (original, seal colour or your own), size
and opacity are adjustable; drag it with the mouse while unlocked.

![Echo display unlocked – drag it with the mouse](https://media.forgecdn.net/attachments/2307/681/lightstep-3-echo-unlocked-jpg.jpg)

LightStep does **not** recommend seal twisting: hits and stacks are hidden in combat, so any suggestion would
be a guess. The Echo display shows you the real copies – when to switch is your call.

## Classes

| Class | Rotations | Status |
|---|---|---|
| **Paladin** | **Retribution**, Protection (tank), Holy | **Retribution: main focus** · others: first version |
| Warrior | Arms, Fury, Protection (tank) | first version |
| Hunter | Ranged, Survival (melee) | first version |
| Rogue | one rotation, builder selectable | first version |
| Priest | Shadow, Healer | first version |
| Shaman | Elemental, Enhancement, Restoration | first version |
| Mage | Fire, Frost, Arcane | first version |
| Warlock | Affliction, Demonology, Destruction | first version |
| Druid | Cat, Balance, Bear (tank), Restoration | first version |

## How it works with secret values

WoW Forever hides health, power, auras, cooldown timers and the combat log from addons during combat.
LightStep reads only what stays readable (your own casts, usability, range, target info) and **tracks the
rest itself**: cooldowns, your buffs, DoTs per target, combo points, totems, weapon enchants. Out of combat
everything is synced with the real values. In combat, Blizzard's **Cooldown Manager** (Edit Mode) also tells
LightStep whether a tracked aura – e.g. your seal – is active, and whether a cooldown came back early.

What this means:

- Procs (Hot Streak, Fingers of Frost …) and combo points from crits are invisible to addons.
- Healer rotations remind you of buffs and cooldowns – who to heal is up to you (health is secret).
- Execute, Overpower, Revenge and similar still show up exactly when they are usable.

## Quick start

1. Install, start the game, pick a target – the icon appears.
2. `/lstep` (or the minimap button) opens the settings, `/lstep help` lists all commands.
3. For Retribution: add your seals to Blizzard's Cooldown Manager in Edit Mode – LightStep then knows your
   seal in combat, too.

**Commands:** `/lstep` · `/lstep unlock` / `lock` · `/lstep prio` · `/lstep coach` · `/lstep role …` ·
`/lstep list` · `/lstep state` · `/lstep report`. `/lightstep` and the old `/frot` work as well.

## Formerly ForeverRotation

LightStep was called *ForeverRotation* up to version 0.19. If the old folder is still installed, LightStep
takes over your settings once and switches the old addon off – then delete `AddOns/ForeverRotation`.

## Feedback

Wrong recommendation or a Lua error? Open an issue on **[GitHub](https://github.com/zyborc/LightStep/issues)**
with class, level, rotation (`/lstep list`), what was recommended and what would have been right. Easiest:
`/lstep report` opens a copyable report (version, class, role, recommendation, state) – paste it into the issue. Especially welcome: reports from classes other than Paladin.

## Made with Claude Code

LightStep is designed and played by zyborc and built together with **Claude Code**, Anthropic's AI coding
assistant – from measuring what WoW Forever's secret values allow, to the rotations and these docs.

*Open source (MIT). English and German client.*
