---
description: Compare every GameVault 2 and GameVault 1 feature, including GameVault+ support and known gaps.
sidebar_position: 4
---

# Feature comparison

GameVault 2 (codename RockWhistle) is a rewrite, not an update of GameVault 1.
This page is the single source of truth for what each client can do. Every
missing feature links to the issue that tracks it in the
[gamevault-frontend repository](https://github.com/Phalcode/gamevault-frontend/issues).

The Web UI shares every row with GameVault 2 except local automation: download
queue, extraction, installation, launching, playtime tracking and file system
access. See [Web UI](gamevault-2/web-ui.md).

## Legend

| Symbol | Meaning                                           |
| ------ | ------------------------------------------------- |
| ✅     | Available                                         |
| ⚠️     | Partial, different behaviour, or platform limited |
| ❌     | Missing                                           |
| n/a    | Not applicable                                    |

## Summary

**GameVault 2 is ahead on:** native Linux (AppImage, `.deb`, umu-launcher,
per-game prefixes), macOS, multiple game versions with a version picker, launch
logs, the built-in updater with channels, Streamer/OPSEC mode, tray integration
and gamepad navigation. It also supports the GameVault+ account, Discord Rich
Presence, Steam library sync, Playnite, community themes and the client APIs.

**GameVault 1 is ahead on:** cloud saves, multiple profiles, the premium theme
catalogue and the Microsoft Store distribution.

If you need cloud saves, multiple profiles or the premium theme catalogue, stay
on [GameVault 1](gamevault-1/overview.md). The GameVault+ account, Discord,
Steam, Playnite, community themes and client API features work in
[GameVault 2](gamevault-2/overview.md).

## Platforms and distribution

| Feature              | GameVault 1              | GameVault 2                         | Notes                                                         |
| -------------------- | ------------------------ | ----------------------------------- | ------------------------------------------------------------- |
| Windows 10/11        | ✅                       | ✅                                  | GameVault 2 ships an NSIS installer                           |
| Linux                | ❌                       | ✅                                  | GameVault 2: AppImage and `.deb`; GameVault 1 is Windows-only |
| macOS                | ❌                       | ⚠️                                  | GameVault 2 targets Apple Silicon and is less tested          |
| Gamepad / Steam Deck | ❌                       | ✅                                  | GameVault 1 is Windows-only                                   |
| Distribution         | Microsoft Store + manual | GitHub Releases                     |                                                               |
| Update channels      | ❌                       | ✅ stable / early-access / unstable | GameVault 1 updates through the Store                         |
| Built-in updater     | ⚠️                       | ✅                                  | Store builds update via the Store; manual builds do not       |

## Library and browsing

| Feature              | GameVault 1 | GameVault 2 | Notes                                                           |
| -------------------- | ----------- | ----------- | --------------------------------------------------------------- |
| Browse library       | ✅          | ✅          |                                                                 |
| Search, filter, sort | ✅          | ✅          |                                                                 |
| Bookmarks            | ✅          | ✅          |                                                                 |
| Share links          | ✅          | ✅          |                                                                 |
| News                 | ✅          | ✅          |                                                                 |
| Random game picker   | ✅          | ✅          | Picks from the whole library, independent of the active filters |

## Game details and metadata

| Feature                                          | GameVault 1 | GameVault 2 | Notes                                                             |
| ------------------------------------------------ | ----------- | ----------- | ----------------------------------------------------------------- |
| Media player                                     | ✅          | ✅          | Trailers, videos, screenshots                                     |
| Markdown descriptions                            | ✅          | ✅          |                                                                   |
| Progress states                                  | ✅          | ✅          |                                                                   |
| Community progress                               | ✅          | ✅          |                                                                   |
| Multiple versions and version picker             | ❌          | ✅          | GameVault 1 always downloads the server default                   |
| Edit images (editor role)                        | ✅          | ✅          |                                                                   |
| Metadata remap and custom metadata (editor role) | ✅          | ✅          |                                                                   |
| Per-game executable and launch overrides         | ✅          | ✅          | Applies server-wide                                               |
| Desktop shortcuts                                | ✅          | ✅          | Created from Game Settings → Launch Options, removed on uninstall |
| Uninstall and disk usage                         | ✅          | ✅          |                                                                   |

## Downloads and installation

| Feature                               | GameVault 1 | GameVault 2 | Notes                                                                                                      |
| ------------------------------------- | ----------- | ----------- | ---------------------------------------------------------------------------------------------------------- |
| Download queue                        | ✅          | ✅          |                                                                                                            |
| Extraction and automatic installation | ✅          | ✅          |                                                                                                            |
| Default extraction passwords          | ✅          | ✅          | Sets the archive passwords tried in order, [#61](https://github.com/Phalcode/gamevault-frontend/issues/61) |
| Auto-delete source files              | ⚠️          | ✅          | GameVault 1 offers a manual "clear remains" step                                                           |
| Choose download and install folders   | ✅          | ✅          |                                                                                                            |
| Versioned folder layout               | ⚠️          | ✅          | GameVault 2 keeps title and version separated                                                              |

## Launching and operating systems

| Feature                       | GameVault 1 | GameVault 2 | Notes                                                     |
| ----------------------------- | ----------- | ----------- | --------------------------------------------------------- |
| Launch games                  | ✅          | ✅          |                                                           |
| Per-game Wine/Proton prefixes | ❌          | ✅          | Linux only                                                |
| umu-launcher support          | ❌          | ✅          | Linux only                                                |
| Launch logs                   | ⚠️          | ✅          | GameVault 1 has crash logs, not per-launch logs           |
| Tray menu with recent games   | ⚠️          | ✅          | GameVault 1 minimises to tray without a recent-games menu |
| Streamer / OPSEC mode         | ❌          | ✅          |                                                           |

## Progress, users and community

| Feature                             | GameVault 1 | GameVault 2 | Notes                                                                                                  |
| ----------------------------------- | ----------- | ----------- | ------------------------------------------------------------------------------------------------------ |
| Playtime tracking                   | ✅          | ✅          |                                                                                                        |
| Offline playtime and progress sync  | ✅          | ✅          | Minutes are buffered and sent on reconnect, see [Data locations](gamevault-2/data.md#offline-playtime) |
| User profiles, avatars, backgrounds | ✅          | ✅          |                                                                                                        |
| Community view                      | ✅          | ✅          |                                                                                                        |
| User and game administration        | ✅          | ✅          |                                                                                                        |
| Multiple profiles per installation  | ✅          | ❌          | GameVault+ feature, [#48](https://github.com/Phalcode/gamevault-frontend/issues/48)                    |

## Settings, data and customization

| Feature                             | GameVault 1 | GameVault 2 | Notes                                                                                       |
| ----------------------------------- | ----------- | ----------- | ------------------------------------------------------------------------------------------- |
| Light, dark, system theme           | ✅          | ✅          |                                                                                             |
| Interface translation               | ❌          | ✅          | Local Mozilla engine, works offline after the one-time model download                       |
| Community themes                    | ✅          | ✅          | GameVault+ feature. Import `.gvtheme` files under Settings → Appearance → Community themes. |
| Premium built-in themes             | ✅          | ❌          | GameVault+ feature, the GameVault 1 premium catalogue has not been ported yet.              |
| Ignore list                         | ✅          | ✅          |                                                                                             |
| Clear image cache                   | ✅          | ✅          |                                                                                             |
| Crash logs                          | ✅          | ⚠️          | GameVault 2 has launch logs and diagnostic logging                                          |
| Embedded browser settings           | ✅          | n/a         | GameVault 2 uses the system WebView instead of an embedded browser                          |
| Zoom, volume, hardware acceleration | ✅          | ✅          |                                                                                             |

## GameVault+

GameVault+ works in both clients. The
[GameVault+ documentation](../gamevault-plus/introduction.md) describes the
features themselves. The account, Discord Rich Presence, Steam library sync,
Playnite, community themes and the client APIs are available in GameVault 2;
cloud saves, multiple profiles and the premium theme catalogue are still
GameVault 1 only.

| Feature                            | GameVault 1 | GameVault 2 | Notes                                                                                          |
| ---------------------------------- | ----------- | ----------- | ---------------------------------------------------------------------------------------------- |
| Account sign-in and license        | ✅          | ✅          | GameVault 2: **GameVault+** page; the licence is cached and survives restarts and offline use. |
| Cloud saves (Ludusavi)             | ✅          | ❌          | [#47](https://github.com/Phalcode/gamevault-frontend/issues/47)                                |
| Multiple profiles                  | ✅          | ❌          | [#48](https://github.com/Phalcode/gamevault-frontend/issues/48)                                |
| Community themes                   | ✅          | ✅          | GameVault+ feature; import `.gvtheme` files in GameVault 2.                                    |
| Premium themes                     | ✅          | ❌          | The GameVault 1 premium catalogue has not been ported yet.                                     |
| Steam integration                  | ✅          | ✅          | GameVault 2: switch on the **Steam** card of the GameVault+ page; restart Steam.               |
| Discord Rich Presence              | ✅          | ✅          | GameVault 2: switch on the **Discord** card of the GameVault+ page; desktop only.              |
| Playnite integration               | ✅          | ✅          | Uses the client APIs; no separate Playnite login.                                              |
| Client APIs (CLI, URI, named pipe) | ✅          | ✅          | GameVault 2: CLI and URI on Windows, Linux and macOS; the named pipe is Windows-only.          |

## Keeping this page current

The page is updated when one of the tracking issues ships. If a row is wrong or
missing, open an issue in the
[documentation repository](https://github.com/Phalcode/gamevault-docs/issues).

## Next steps

- [GameVault 2 overview](gamevault-2/overview.md)
- [GameVault 1 overview](gamevault-1/overview.md)
- [Migrating from GameVault 1](../getting-started/migrating-from-gamevault-1.md)
