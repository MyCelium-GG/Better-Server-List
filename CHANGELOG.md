# Changelog

All notable changes to Better Server List are documented here.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
Better Server List is versioned semantically (`MAJOR.MINOR.PATCH`).
It runs on Minecraft 26.4 (Fabric only for now), 26.3, 26.2 and 26.1 (Fabric + Forge + NeoForge, Java 25) and requires
[Mycel](https://github.com/MyCelium-GG/MyCel-Lib) (`my.celium.org`).

## [1.3.4] - 2026-12-18

### Changed
- NeoForge and Forge: also for Minecraft 26.4.1.
- Requires Mycel 1.9.2 or newer.

### Fixed
- Forge 26.4: no more crash at startup on Forge 26.4-67.0.6 and newer, which includes Forge for 26.4.1 (Forge removed the call the mod used to add its settings screen).

## [1.3.3] - 2026-12-17

### Changed
- Fabric: also for Minecraft 26.4.1 (the 26.4 jar runs on it unchanged).
- Requires Mycel 1.9.1 or newer.

## [1.3.2] - 2026-12-11

### Added
- Forge support on Minecraft 26.4.

### Changed
- Requires Mycel 1.8.2 or newer.

## [1.3.1] - 2026-12-09

### Added
- NeoForge support on Minecraft 26.4.

### Changed
- Requires Mycel 1.8.1 or newer.

## [1.3.0] - 2026-12-08

### Added
- Minecraft 26.4 support on Fabric. Forge and NeoForge follow as soon as they support 26.4.

### Changed
- Requires Mycel 1.8.0 or newer.

## [1.2.0] - 2026-11-19

### Added
- In 11 languages: English, German, Spanish, French, Dutch, Brazilian Portuguese, Russian, Polish, Italian, Japanese and Simplified Chinese.
- Installed without Mycel, the game still starts: the mod stays off and tells you in chat that Mycel is missing, with a download link.

### Changed
- Needs Mycel 1.7.0.

## [1.1.2] - 2026-11-04

### Changed
- Built for Mycel 1.6.1: chat messages get the new MyCelium look, and Mycel can share anonymous stats if you agree. What is sent: https://wiki.mycelium-gg.org/privacy#mycel-stats

### Added
- Anonymous stats (how big server lists get and which features get used) so we know what to improve. They follow your answer on Mycel's stats screen; nothing else is asked. What is sent: https://wiki.mycelium-gg.org/privacy#stats-betterserverlist

## [1.1.1] - 2026-11-02

### Changed
- Settings screen: on/off settings now show their real state when it opens (fixed in Mycel).
- Built against the newest Fabric API, Forge and NeoForge, including the first stable NeoForge for 26.3.

## [1.1.0] - 2026-10-28

### Added

- Minecraft 26.2 and 26.1 (26.1, 26.1.1, 26.1.2) support. Each release now
  has jars for 26.3, 26.2 and 26.1 on Fabric, Forge and NeoForge; pick the
  ones named for your Minecraft.

### Changed

- Requires Mycel 1.5.1 (for the same Minecraft version).

## [1.0.2] - 2026-10-26

### Changed

- Requires Mycel 1.4.1.

### Fixed

- NeoForge no longer stops at a warning screen during start-up because of
  this mod's icon setting.

## [1.0.1] - 2026-10-25

### Changed

- Requires Mycel 1.4.0. Operators now get one chat line per session when a
  MyCelium mod has an update, and `/mycel mods` marks it.

## [1.0.0] - 2026-10-24

### Added

- Initial release.
- Replaces the multiplayer screen; *Vanilla* opens the vanilla list until
  the title screen, and a *Better list* button there returns.
- Several server lists in a sidebar: create, rename, reorder, delete.
- Collapsible, colored categories inside each list; a *Pinned* section at
  the top.
- Type-anywhere search over name, address, MOTD, note and category.
- Sort by manual order, name, players, ping or last played; *Online only*
  filter.
- Drag and drop: reorder, move into a section, or onto another list
  (Ctrl copies).
- Right-click menus for servers, sections, lists and empty space.
- Per-server notes; name tooltip with address, category, note and play
  history.
- Vanilla-style rows (icon, MOTD, players, ping); unreachable servers show
  the red cross instead of pinging forever.
- LAN worlds section.
- Copy a list as text and paste servers from the clipboard.
- Keyboard: arrows, Shift+arrows, Enter, Delete, F2, F5, Ctrl+C, Ctrl+F.
- Imports `servers.dat` on first start and keeps it in sync afterwards.
- Config (`config/betterserverlist.json`): `enabled`, `replaceScreen`,
  `showLan`, `confirmDelete`, `debug`; live reload via
  `/mycel reload betterserverlist`; config screen from the mod list on Forge
  and NeoForge.
- Client-side only. Built on Mycel 1.3.1
  (`com.github.MyCelium-GG:MyCel-Lib:1.3.1` via JitPack).
