# Changelog

Each version has a section `## <version> (<date>)` summarising, for players, what is new (`### New`), fixed (`### Fixed`) and changed (`### Changed`). That section, and only that section, is sent to CurseForge as the changelog of the version's file, so it shows on the website and in the CurseForge app. A beta (`1.1.0-beta1`) uses its own section if it has one, otherwise the section of its final version (`1.1.0`). The full feature list is in FEATURES.md.

## 1.1.0 (2026-11-28)

Base owners and countdowns are done for Arathi Basin and Warsong Gulch only (Warsong Gulch has no bases to take, so there is nothing to show there). Alterac Valley and Darkspear Islands will follow soon.

### New

- Arathi Basin: the place codes on the map show who holds each base, blue for the Alliance, red for the Horde, gold for nobody. While a base is under assault, its code takes the attacker's colour and counts down the seconds before it is taken, with a small bar (option "Base owners and countdowns", or `/bgc owners`).
- Wheel size: a slider in the options (20% to 150%, or `/bgc scale 80`). The distance to drag for each count follows the size.

### Changed

- Near a screen edge, the wheel moves inward so that all of it stays on screen. Your drag still starts where you clicked.

## 1.0.1 (2026-11-23)

### Changed

- Darkspear Islands: the banner in the middle of the map is called `flag` ("3 inc flag"), instead of its full name.
- The wheel has its own look: a dark disc, a gold glow on the call you point at, and an icon for every call (a warning sign for INC, an eye for SPOTTED, a shield for HELP, arrows for OMW, a tick for CLEAR, the enemy's flag for EFC). The message under the wheel sits on a rounded label.
- The wheel's texts are larger, with a thick outline and a shadow, so they read at a glance.

## 1.0.0 (2026-11-22)

First public release of BGComs - Battle Ground Communications, for World of Warcraft: Forever.

### New

- Middle-click a place on the battlefield map (Shift-M), drag towards a call and release: the callout goes out in battleground chat, where everyone reads it, with or without the addon.
- Six calls: INC and SPOTTED with a count from 1 to 5+ (drag further for more), HELP, OMW, CLEAR, and EFC in flag battlegrounds. Release in the centre to cancel.
- Places for Arathi Basin, Warsong Gulch, Alterac Valley and Darkspear Islands, shown as codes on the map. Move them or add your own with `/bgc place`.
- Works in combat.
- The battlefield map opens by itself when you enter a battleground.
- Options (`/bgc`): the click, your own messages, the map, test buttons.
- Test mode anywhere (`/bgc test ab`): Arathi Basin on your map, callouts shown in your chat only, or really sent with `/s`.
