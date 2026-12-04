# LightStep

Rotationshelfer für **World of Warcraft: Forever** (Client 1.60, `Interface 16001`). Zeigt den nächsten
Zauber als großes Icon mit Timeline, lässt ihn auf der Aktionsleiste leuchten und wertet nach dem Kampf
aus, wie nah du an der Empfehlung warst (Coach). Alle neun Klassen, Rolle wird automatisch erkannt.

> **Schwerpunkt aktuell: Vergeltungs-Paladin.** Die Vergeltungs-Rotation wird täglich gespielt und
> abgestimmt (Siegel, Kreuzfahrer-Opener, Echo-Anzeige für Unsealed Wrath). Die übrigen Klassen und
> Specs funktionieren, sind aber erste Fassungen und deutlich weniger getestet – Rückmeldungen willkommen.

*Bis 0.19 hieß das Addon ForeverRotation.* Ist der alte Ordner noch installiert, übernimmt LightStep die
Einstellungen einmalig und schaltet das alte Addon ab – danach `AddOns/ForeverRotation` löschen.

*English below.*

## Installation

Am einfachsten über **CurseForge** (App oder Website). Von Hand:

1. Unter [**Releases**](https://github.com/zyborc/LightStep/releases) die neueste
   `LightStep-vX.Y.Z.zip` herunterladen.
2. Entpacken nach `World of Warcraft/_forever_/Interface/AddOns/`.
   Danach muss es `…/AddOns/LightStep/LightStep.toc` geben.
3. Spiel (neu) starten, in der Charakterauswahl unter *AddOns* prüfen, dass es aktiv ist.

> Nicht den grünen „Code → Download ZIP“-Knopf nehmen: der Ordner heißt dann
> `LightStep-main` und WoW lädt ihn nicht (umbenennen in `LightStep` hilft).

Aktualisieren: neue ZIP drüber entpacken. Bei neuen Dateien den Client neu starten, sonst reicht `/reload`.

## Bedienung

- **`/lstep`** oder Klick aufs **Minimap-Symbol** öffnet die Einstellungen
  (Anzeige, Hinweise, Rotation, Coach). **Shift-Klick** öffnet direkt den Coach, Rechtsklick
  entsperrt/fixiert die Anzeige zum Verschieben.
- **Rolle**: automatisch über Gruppenrolle, Rollen-Buff (Righteous Fury) oder Gestalt/Haltung
  (Bärengestalt, Verteidigungshaltung). Von Hand: `/lstep role tank | dps | heal | auto`.
- **Prioritäten** pro Rotation umsortieren oder abschalten: `/lstep prio`.
- `/lstep help` zeigt alle Befehle.

## Klassen

| Klasse | Rotationen |
|---|---|
| Krieger | Waffen, Furor, Schutz (Tank) |
| Paladin | Vergeltung (mit Echo-Anzeige für Unsealed Wrath), Schutz (Tank), Heilig |
| Jäger | Fernkampf, Überleben (Nahkampf) |
| Schurke | eine Rotation, Aufbauer wählbar (Mutilate, Hemorrhage, Backstab, Sinister Strike) |
| Priester | Schatten, Heiler |
| Schamane | Elementar, Verstärkung, Wiederherstellung (Totems, Schilde, Waffen) |
| Magier | Feuer, Frost, Arkan |
| Hexenmeister | Gebrechen, Dämonologie, Zerstörung (Flüche **und** Banes) |
| Druide | Katze, Gleichgewicht, Bär (Tank), Wiederherstellung – die Gestalt wählt die Rotation |

## Was das Addon kann – und was nicht

WoW Forever versteckt im Kampf viele Werte („secret values“): Leben, Mana/Wut/Energie, alle Auren,
Cooldown-Zeiten und das Kampflog. LightStep liest deshalb nur, was lesbar bleibt (eigene Zauber,
Nutzbarkeit, Reichweite, Ziel-Infos, Bedrohung) und **zählt den Rest selbst mit**: Cooldowns, eigene
Buffs, DoTs pro Ziel, Combo-Punkte, Totems. Außerhalb des Kampfs gleicht es alles mit den echten Werten ab.
Im Kampf hilft zusätzlich Blizzards **Cooldown-Manager** (Edit Mode): Verfolgt er eine Aura (z. B. dein
Siegel), erkennt das Addon, ob – und beim Siegel welches – gerade aktiv ist. Außerdem prüft es, ob ein
Cooldown vorzeitig frei geworden ist (nur ja/nein, die Restzeit bleibt geheim).
Für Vergeltungs-Paladine zeigt die **Echo-Anzeige** die gespeicherten Kopien von Unsealed Wrath am
Charakter (Echo-Bogen, Ashbringer-Banner, Ashbringer-Bogen, Ashbringer seitlich, schlichte Bögen oder
Klinge des Lichts). Gezeichnet wird sie von Blizzards
eigener Aura-Anzeige – die Stapel stimmen also 1:1, auch im Kampf, obwohl sie für Addons geheim sind.
Farbe (Original, Siegelfarbe oder eigene Farbe), Größe und Deckkraft sind einstellbar; verschieben lässt
sie sich mit der Maus, wenn das Addon entsperrt (`/lstep unlock`) oder der Bearbeitungsmodus offen ist.

Folgen davon:
- Procs (Hot Streak, Fingers of Frost, …) und Combo-Punkte aus kritischen Treffern sieht das Addon nicht.
- Heiler-Rotationen erinnern an Buffs und Cooldowns. Wen du heilst, entscheidest du selbst (Leben ist geheim).
- Execute, Overpower, Revenge, Victory Rush usw. erscheinen trotzdem genau dann, wenn sie nutzbar sind.

## Feedback

Fehler oder falsche Empfehlungen bitte als [Issue](https://github.com/zyborc/LightStep/issues)
melden: Klasse, Stufe, Rotation (`/lstep list`), was empfohlen wurde und was richtig gewesen wäre.
Lua-Fehler sichtbar machen mit `/console scriptErrors 1`. Am einfachsten: `/lstep report` öffnet einen Bericht
(Version, Klasse, Rolle, Empfehlung, Zustand), den du mit Strg+C kopierst und ins Issue einfügst.

---

## English

Rotation helper for **World of Warcraft: Forever**. Shows your next spell as a big icon with a
timeline, highlights it on your action bars, and reviews each fight afterwards (coach). Supports all nine
classes; your role is detected automatically. The interface follows your client language (German/English).

**Current focus: Retribution Paladin** – played and tuned daily. All other classes and specs work, but are
first versions and much less tested; feedback is welcome. *Formerly ForeverRotation* (up to 0.19): if the old
folder is still installed, LightStep takes over your settings once and disables it – then delete it.

**Install:** via CurseForge, or download the latest `LightStep-vX.Y.Z.zip` from
[Releases](https://github.com/zyborc/LightStep/releases), extract it into
`World of Warcraft/_forever_/Interface/AddOns/` so that `AddOns/LightStep/LightStep.toc`
exists, then restart the game.

**Use:** `/lstep` or the minimap button opens the settings, shift-click opens the coach, `/lstep help` lists
all commands, `/lstep role tank|dps|heal|auto` sets your role.

**Limits:** Forever hides health, resources, auras, cooldown timers and the combat log during combat.
The addon tracks cooldowns, buffs, DoTs, combo points and totems from your own casts instead, and syncs
them with the real values out of combat. In combat, Blizzard's Cooldown Manager (Edit Mode) also tells the
addon whether a tracked aura (e.g. your seal) is active, and whether a cooldown is ready early (yes/no only).
For Retribution, the Echo display shows your Unsealed Wrath copies around your character, drawn 1:1 by
Blizzard's own aura display (works in combat); several styles, color, size and opacity are adjustable,
and it can be dragged with the mouse while unlocked (`/lstep unlock`) or in Edit Mode.
Procs are mostly invisible to addons; healer rotations only cover buffs and cooldowns.

License: [MIT](LICENSE)
