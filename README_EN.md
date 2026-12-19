<div align="center">

<img src="docs/icon-128.png" width="96" alt="More Switches Tracker">

# More Switches Tracker

**16 quality-of-life toggles + 12 tracking modules + free-form GUI scale + overhead health bars, one window, four tabs**

Minecraft 1.21.1 / 26.3 · Fabric &amp; NeoForge · English / 中文

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Version](https://img.shields.io/badge/version-1.2.0-brightgreen.svg)](CHANGELOG.md)

[中文](README.md) · [English](README_EN.md)

By **黑山大叔 (Heishan Dashu)** · [Bilibili](https://space.bilibili.com/19428259) · [GitHub](https://github.com/heiheids)

</div>

---

## Contents

- [What this is](#what-this-is)
- [Which file to download](#which-file-to-download)
- [Installation](#installation)
- [Opening the window](#opening-the-window)
- [Free GUI scale (new in 1.1.0)](#free-gui-scale-new-in-110)
- [The 16 toggles](#the-16-toggles)
- [The 12 tracking modules](#the-12-tracking-modules)
- [Tracker commands](#tracker-commands)
- [Health bar (new in 1.2.0)](#health-bar-new-in-120)
- [More Custom (new in 1.2.7)](#more-custom-new-in-127)
- [Language](#language)
- [Config files](#config-files)
- [Compatibility](#compatibility)
- [Building from source](#building-from-source)
- [Project layout](#project-layout)
- [Testing status](#testing-status)
- [Known limitations](#known-limitations)
- [License](#license)

---

## What this is

`More Switches Tracker` merges two previously separate mods into a single window:

| Original mod | What it provides |
|---|---|
| **More Switches** | 16 client/server quality-of-life toggles |
| **Tracker** | 12 modules that highlight entities, drops and world state |

After the merge there is exactly one key, **J**: it opens one window, and the three tabs at the top switch between the two halves. Every feature, default value, config file and command from both mods is preserved — nothing was rewritten, and nothing was crammed into one giant screen.

<p align="center">
  <img src="docs/screenshots/tab-switches.png" width="49%" alt="Switches tab">
  <img src="docs/screenshots/tab-tracker.png" width="49%" alt="Tracker tab">
</p>

### New in 1.1.0: free GUI scale

Vanilla only offers four integer steps, 1× to 4×. Too big on a small screen, too small on a large one. 1.1.0 adds a third tab, **Free GUI scale**, between *Tracker* and the language button, that lets you pick any value from **0.5× to 8×**.

See [Free GUI scale](#free-gui-scale-new-in-110).

---

## Which file to download

Check your game version and loader, then pick the matching jar:

| Game version | Loader | File | Java |
|---|---|---|---|
| 1.21.1 | NeoForge 21.1.x | `moreswitchtracker-neoforge-1.21.1-1.2.8.jar` | Java 21 |
| 26.3 | NeoForge | `moreswitchtracker-neoforge-26.3-1.2.8.jar` | Java 25 |
| 26.3 | Fabric | `moreswitchtracker-fabric-26.3-1.2.8.jar` | Java 25 |
| 26.4 | Fabric | `moreswitchtracker-fabric-26.4-1.2.8.jar` | Java 25 |
| 26.4 | NeoForge | `moreswitchtracker-neoforge-26.4-1.2.8.jar` | Java 25 |
| 26.4.1 | Fabric | `moreswitchtracker-fabric-26.4.1-1.2.8.jar` | Java 25 |
| 26.4.1 | NeoForge | `moreswitchtracker-neoforge-26.4.1-1.2.8.jar` | Java 25 |

> **Install only one.** Never put two of these in the same `mods` folder. A jar built for the wrong loader will fail to start.

---

## Installation

1. Install the matching Minecraft version and loader.
2. Drop the jar into `.minecraft/mods` (or the instance's `mods` folder).
3. Start the game and press **J**.

**Installing on both client and server is recommended.** Legacy tracking, cross-dimension player positions, wandering traders, persistent mobs, lag sources, mob ESP and aggro lines all involve server-side logic; client-only installs will degrade or disable those features. Purely client-side features (window lock, particles, sounds, light overlay, free GUI scale, …) work with a client-only install.

---

## Opening the window

```
[ Switches ] [ Tracker ] [ Free GUI scale ]              [ Language: Auto ]
──────────────────────────────────────────────────────────────────────────
                        contents of the current tab
──────────────────────────────────────────────────────────────────────────
                  Press J to open or close this window
                                [ Done ]
```

- **J** opens and closes. The window does **not** pause single-player, so you can watch firework cooldowns or trader countdowns live.
- Three tabs at the top switch the contents.
- The language button cycles **Auto → 中文 → English → Auto**. It only changes this mod's text, never the game language.
- One independent switch per feature; changes are saved immediately.
- Scroll wheel scrolls the list, with a scrollbar on the right.

---

## Free GUI scale (new in 1.1.0)

<p align="center">
  <img src="docs/screenshots/tab-display.png" width="70%" alt="Free GUI scale tab">
</p>

Vanilla's *GUI Scale* option has five choices — Auto, 1×, 2×, 3×, 4× — and they are all integers. There is nothing between 2× and 3×. This tab lets you choose for yourself.

### Three ways to set it

| Method | Behaviour |
|---|---|
| **Drag the slider** | Any value from 0.5× to 8× in 0.05× steps. It commits when you release, so dragging never rebuilds the screen repeatedly |
| **Click a vanilla preset** | `Vanilla` `1×` `2×` `3×` `4×`, matching the game's own steps |
| **Type a number** | Enter a value in the field (decimals such as `1.75` are fine) and press **Apply** |

A status line below shows the current scale. If the value you asked for exceeds what the window can support, it reports both: `requested 4.00×, actual 2.67×`.

### Where the cap comes from

The scale cannot grow forever, or a single button would no longer fit on screen. The cap is the smallest of three values:

```
cap = min( 8.0, window width in px / 320, window height in px / 180 )
```

In other words the GUI always keeps at least a 320×180 logical resolution. An 854×480 window caps out near 2.67×, 1280×720 near 4.00×, and 1920×1080 near 6.00×. The bigger the window, the further you can push it.

### What the "Vanilla" button does

It hands sizing back to the game: the free scale is switched off and the GUI size is decided by the vanilla *Video Settings → GUI Scale* option again. Click it when you want the stock behaviour back.

While a free scale is active, the vanilla GUI Scale option has no effect — it can only express integer steps. That is by design, not a bug.

### It persists

The scale is written to the config file and restored on the next launch. A value of `0` means "free scale off" (i.e. vanilla behaviour); in that case the key is not written at all.

### Distance and smoothness

The bar has a fixed size in blocks (about 1.35 blocks wide at Medium) and is converted to screen pixels with the same pinhole maths the projection uses, so **a distant creature gets a smaller bar and a close one a larger bar** — the same perspective a vanilla name tag has. The pixel width is clamped between 10 and 200 so it neither shrinks to a dot nor covers the screen.

The bar is drawn with frame interpolation: entity positions, the eye and the view vector all use the current frame's partial tick, and the result is placed on sub-pixel offsets, so a moving creature no longer makes the bar stutter once per tick.

### One caveat

A non-integer scale puts GUI elements on fractional pixels, so text edges can look very slightly softer than at integer scales. That is the inherent cost of any fractional scaling, and it is what buys you the freedom. If sharpness matters more to you, stick to integer steps such as `1×` or `2×`.

---

## The 16 toggles

All off by default.

| # | Toggle | Effect |
|---|---|---|
| 1 | Lock window size | Dragging can no longer resize the window; it can still be moved |
| 2 | Firework rocket cooldown | Cannot use another rocket for 3 seconds after one |
| 3 | Sleep when raining | Sleep during the day while it rains and skip to the next day |
| 4 | Disable Q drop | Q / Ctrl+Q no longer drop items |
| 5 | Disable F11 fullscreen | F11 no longer toggles fullscreen; the button in Video Settings still works |
| 6 | Hide potion particles | Hides potion particles; the effect itself is unchanged |
| 7 | Light level preview | Shows the light level in cyan while holding a light source |
| 8 | Dynamic light | Adds a visual brightness gradient around a held light source |
| 9 | Disable resource pack warning | No more "made for a different version" prompts |
| 10 | Disable campfire smoke | Campfires stop smoking |
| 11 | Disable tutorial | No tutorial pop-ups or new-recipe reminders |
| 12 | Survival fake players | Edits the Carpet config so `/player` works in survival; rejoin the world to apply |
| 13 | Auto-refill totem | Moves a totem of undying from your inventory into the offhand |
| 14 | Mute explosions | Removes explosion sounds |
| 15 | Mute minecarts | Removes minecart rolling / riding sounds |
| 16 | Mute pistons | Removes piston extend / retract sounds |

---

## The 12 tracking modules

Only **Legacy tracking** is on by default; the rest are off.

| # | Toggle | Effect |
|---|---|---|
| 1 | Legacy tracking | Highlights your death point and drops for 5 minutes, with a countdown and a loss report |
| 2 | Player tracking | Type `@name` in chat to highlight that player for 10 minutes, with distance |
| 3 | Wandering trader tracking | Spawn notice, despawn countdown, 10-minute highlight, chime |
| 4 | Persistent mob tracking | Finds mobs that never despawn (named, picked up items, …) |
| 5 | Lag source tracking | Tick cost per entity / block entity / chunk |
| 6 | Elite mob tracking | Highlights high-health mobs and shows their health |
| 7 | End gateway tracking | Marks the nearest end gateway for 10 minutes |
| 8 | Villager POI tracking | Lines from villagers to their bed / workstation |
| 9 | Zombie aggro tracking | Red line from a zombie to its attack target |
| 10 | Ender dragon aggro tracking | Blue line from the dragon to the player it locked onto |
| 11 | Custom coordinate tracking | Enter `x y z` to highlight it persistently; the coordinates are saved |
| 12 | Mob ESP | Hostile mobs within 128 blocks get a glowing outline for 2 minutes |

---

## Tracker commands

```
/tracker show <id>            re-highlight a death point
/tracker hide                 stop highlighting the current death point
/tracker list                 list recorded death points
/tracker trader <uuid>        highlight a specific wandering trader
/tracker lag [id]             list / highlight lag hotspots
/tracker sound                preview the trader chime
/tracker elite [uuid]         list / highlight elite mobs
/tracker gateway              search for an end gateway
/tracker coord                show and restore saved coordinates
/tracker coord <x> <y> <z>    set coordinates and enable (supports ~)
/tracker coord off            stop highlighting, keep the coordinates
/tracker coord clear          clear the coordinates
```

Coordinates and ids printed in chat are clickable and run the matching command.

---


## Health bar (new in 1.2.0)

<p align="center">
  <img src="docs/screenshots/health-bars.png" width="70%" alt="Health bar tab">
</p>

A slim red bar above a creature's head, with its current and maximum health above it.

| Setting | Options |
|---|---|
| **Show** | Both / Bar only / Numbers only / Off |
| **Size** | Large / Medium / Small, scaling bar and text together |
| **Category** | Monsters / Villagers / Golems / Animals, each switched on separately |

- Up to 48 blocks away, at most 48 bars on screen at once.
- The bar is drawn on the HUD rather than in the world, so it does not shrink with distance and
  stays crisp at any GUI scale. The trade-off is that terrain does not hide it.
- Classification: ids containing `golem` are golems, `Enemy` is a monster, `villager`/`trader` is a
  villager, the remaining `Animal`s are animals. A zombie villager counts as a monster.
- Off by default; stored under `healthBar` in `config/moreswitches.json`.

## More Custom (new in 1.2.7)

Vanilla has a **high contrast block outline** in Accessibility: the targeted block gets a thick black backing line plus a thin coloured outline. This tab brings it into the same window and adds colour choice:

| Option | Effect |
|---|---|
| High contrast block outlines | The same switch as the vanilla Accessibility option on 26.3; changes are written to `options.txt` immediately |
| Vanilla high contrast | No override, keep the vanilla cyan outline |
| Yellow-green / Orange / Purple | Replace the thin coloured line; the black backing stays, so contrast is unchanged |

The page is a compact one-row-per-setting layout: label on the left, control on the right, switch and the four colours inside a single divider box with the swatches on one row. Colour names and the "turn the switch on first" hint live in the hover tooltip, so they cost no extra height. Adding a future setting is one more entry in the row list.

Two implementations, depending on the game version:

- **26.3 (Fabric / NeoForge)**: only the outline colour passed to `LevelRenderer.submitHitOutline` is changed. Drawing is not taken over, so the surface for conflicts with other rendering mods is small.
- **1.21.1 (NeoForge)**: that version has no high contrast block outline at all, so the mod draws it: `RenderHighlightEvent.Block` cancels the vanilla outline, then the same shape is drawn twice — an 8-pixel black backing plus a 2.8-pixel coloured line. The backing writes no depth, so the coloured line cannot fight it for the depth test, and there are no dashed edges or flicker.

The switch state lives in `config/moreswitches.json`: on 26.3 it is kept in sync with the vanilla Accessibility option, on 1.21.1 the mod stores it itself.

### Attack range highlight (new in 1.2.8)

The same tab has a second switch: **Attack range highlight**. While you hold a melee weapon, every monster the weapon can currently reach glows with **the same white outline as a spectral arrow**, and the outline clears on the next frame once the monster leaves that range.

| Rule | Detail |
|---|---|
| Monsters only | The entity must be a hostile mob (`Mob` and `Enemy`). Zombies, skeletons, creepers, spiders and piglins glow; villagers, animals, iron golems and players never do |
| Melee weapons only | Swords, axes, spears, tridents and maces; bare hands, bows, crossbows, food and blocks show nothing |
| Each weapon's own reach | 26.3 uses the weapon's `ATTACK_RANGE` (3 blocks for swords, 4.5 for spears, 5 in creative); 1.21.1 uses the entity interaction distance (3 survival, 5 creative) minus a 0.05-block safety margin. The distance is measured to the point a real click would hit when aiming at the body centre, not to the nearest corner of the hitbox |
| Live check | Recomputed every frame with no cached state, so it clears the instant a monster steps out and follows a weapon swap immediately |

Nothing is drawn by the mod: it only makes `Minecraft.shouldEntityAppearGlowing` return true for those monsters, so vanilla's `entity_outline` post chain does the work — the result is identical to a spectral arrow and stays compatible with shaders.


## Language

- **Auto** by default: Chinese if the game is Chinese, English otherwise.
- Manual **中文 / English** only affects this mod's screens, toggle names, descriptions, buttons, tooltips and the tracker settings page.
- Tracker chat messages and some in-world HUD text still follow Minecraft's own language system, so messages the server sends to players in different languages keep working. This is deliberate.
- Language files: `assets/moreswitchtracker/lang/zh_cn.json`, `en_us.json`.

---

## Config files

Two files under `config/`, independent of each other:

| File | Contents |
|---|---|
| `config/moreswitches.json` | the 16 toggles + language choice + free GUI scale |
| `config/tracker.json` | the 12 tracking toggles + custom coordinates |

Upgrading from an older version keeps your switch states, language and coordinates — no migration needed. Delete a file to restore that half's defaults.

---

## Compatibility

- **Sodium / Iris**: the free-scale renderer hooks Minecraft's own `Projection` and `Scissor` calls rather than a specific backend, so it coexists with shaders and render-optimisation mods. In rare cases a third-party mod that caches the GUI scale itself may show slightly offset HUD elements — please report it if you hit that.
- **Other GUI mods**: this mod only touches the `J` key and its own screens; vanilla screens are untouched.
- **Servers**: purely client-side features need no server install; tracking features do.
- **Carpet**: *Survival fake players* only works when Carpet is present.

---

## Building from source

Every game version lives on its **own branch**: the branch root is the complete project, so cloning it and running `./gradlew build` is all it takes.

| Branch | Game version | Loader | JDK |
|---|---|---|---|
| `main` | index page, no sources | — | — |
| `1.21.1-neoforge` | 1.21.1 | NeoForge | 21 |
| `26.3-fabric` | 26.3 | Fabric | 25 |
| `26.3-neoforge` | 26.3 | NeoForge | 25 |
| `26.4-fabric` | 26.4 | Fabric | 25 |
| `26.4-neoforge` | 26.4 | NeoForge | 25 |
| `26.4.1-fabric` | 26.4.1 | Fabric | 25 |
| `26.4.1-neoforge` | 26.4.1 | NeoForge | 25 |

```bash
git clone --branch 26.4-fabric https://github.com/heiheids/moreswitchtracker.git
cd moreswitchtracker
./gradlew build
# output: build/libs/moreswitchtracker-1.2.8.jar
```

Release artifact names:

| Branch | Artifact |
|---|---|
| `1.21.1-neoforge` | `build/libs/moreswitchtracker-1.2.8.jar` → `moreswitchtracker-neoforge-1.21.1-1.2.8.jar` |
| `26.3-fabric` | `build/libs/moreswitchtracker-fabric-26.3-1.2.8.jar` |
| `26.3-neoforge` | `build/libs/moreswitchtracker-neoforge-26.3-1.2.8.jar` |
| `26.4-fabric` | `build/libs/moreswitchtracker-fabric-26.4-1.2.8.jar` |
| `26.4-neoforge` | `build/libs/moreswitchtracker-neoforge-26.4-1.2.8.jar` |
| `26.4.1-fabric` | `build/libs/moreswitchtracker-fabric-26.4.1-1.2.8.jar` |
| `26.4.1-neoforge` | `build/libs/moreswitchtracker-neoforge-26.4.1-1.2.8.jar` |

All branches need network access to download Minecraft and loader dependencies; the first build is slow.

> **Note**: on some setups (JDK 25 + Windows) the 26.3 NeoForge `createMinecraftArtifacts` task fails. If you get stuck there, run `./gradlew createMinecraftArtifacts` on its own to produce the intermediate artifacts, then compile `src/main/java` with `javac` and package the jar by hand. That is how the 26.3 NeoForge release jar was produced.

---

## Project layout

```
src/main/java/com/heishandashu/
├── moreswitches/                 the "more switches" half
│   ├── client/ui/                window shell + the three tabs
│   │   ├── MergedSettingsScreen.java
│   │   ├── SettingsTab.java
│   │   ├── SwitchesSettingsTab.java
│   │   ├── TrackerSettingsTab.java
│   │   ├── FreeGuiScaleTab.java          ← free GUI scale tab
│   │   └── GuiScaleSlider.java           ← the continuous slider
│   ├── client/gui/               free-scale state machine
│   │   ├── FreeGuiScale.java             scale, bounds, window fitting
│   │   └── GuiScaleApplier.java          defers changes to the next tick
│   ├── config/                   toggle list and moreswitches.json
│   ├── i18n/                     bilingual text table
│   └── client/feature/           the 16 toggle modules
└── tracker/                      the tracker half (original module boundaries kept)
    ├── module/                   the 12 server / common modules
    ├── client/module/            client rendering and state
    ├── net/                      7 payload channels
    └── compat/                   loader event glue
```

One feature per module; the window shell, the tabs and the shared widgets are all separate, with no single enormous file.

---

## Testing status

An honest account of how much each build has been verified:

| Build | Compiles | Run in a real client |
|---|---|---|
| 26.3 Fabric | ✅ | ✅ every tab, plus the free-scale slider, presets, manual input and restart persistence |
| 26.4 Fabric | ✅ | ✅ clean startup with no mixin errors; attack range highlight verified (near zombie glows, far one does not, villagers never, empty hand never) |
| 26.4 NeoForge | ✅ | ✅ clean startup with no mixin errors; `logoFile` switched to `iconFile` (the deprecated key crashes vanilla narration on 26.4) |
| 26.4.1 Fabric | ✅ | ✅ clean startup with no mixin errors; GameTest verified glow (near zombie glows, far one does not, villagers never, empty hand never) |
| 26.4.1 NeoForge | ✅ | ✅ clean startup with no mixin errors (HUD layers moved to the new `RegisterHudLayersEvent` / `HudLayer` API) |
| 26.3 NeoForge | ✅ | ⚠️ shares the same client code as Fabric, not exercised item by item |
| 1.21.1 NeoForge | ✅ | ✅ More Custom (self-drawn outline) and the window lock both verified in a real client; the lock also survives a restart |

If something breaks, please open an issue with `logs/latest.log` attached.

---

## Known limitations

- Tracker chat messages and in-world HUD text follow the game language, not the language button.
- Lag-source statistics need server cooperation and one full sampling window after joining a world.
- End gateway search only covers loaded chunks.
- On a fully client-side server, player tracking only sees players the client has loaded.
- The free GUI scale is capped by window size, see [Where the cap comes from](#where-the-cap-comes-from).
- On 26.3, item icons are still drawn at the rounded integer scale, so they can be very slightly misaligned against text at fractional scales.

---

## License

[MIT](LICENSE) © 黑山大叔
