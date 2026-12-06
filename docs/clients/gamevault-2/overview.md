---
description: GameVault 2 is the actively developed client for Windows, Linux and macOS, and the Web UI in your browser.
sidebar_position: 1
---

# Overview

GameVault 2 (codename RockWhistle) is the actively developed GameVault client.
It runs on Windows, Linux and macOS, and the same interface is served by the
server as the [Web UI](web-ui.md) for browser access.

:::note Status
GameVault 2 is in public beta. Bugs and missing features are expected.
GameVault+ is available: the account, Discord Rich Presence, Steam library sync,
Playnite, community themes and the client APIs work in GameVault 2. Cloud saves,
multiple profiles and the premium theme catalogue are still GameVault 1 only; the
[feature comparison](../feature-parity.md#gamevault) lists the remaining gaps.
:::

## What it covers

- Browse, search, filter and bookmark your server's library.
- Download games, choose between versions, extract and install them.
- Launch games, track playtime and report progress to the server.
- Saved archive passwords, desktop shortcuts and local interface translation.
- Native Linux support with umu-launcher, per-game Proton prefixes and
  gamepad navigation.
- A built-in updater with stable, early-access and unstable channels.
- The **GameVault+** page for the subscription, Discord Rich Presence, Steam
  library sync and the client APIs used by Playnite and other tools.
- Community themes: import a `.gvtheme` file under
  **Settings → Appearance → Community themes**.

The [feature comparison](../feature-parity.md) shows what GameVault 2 does not
support yet and links to the tracking issue for each gap.

## Platforms

| Platform | Package               | Guide                                    |
| -------- | --------------------- | ---------------------------------------- |
| Windows  | `*-setup.exe`         | [Installing on Windows](installation.md) |
| Linux    | `.AppImage` or `.deb` | [Installing on Linux](linux.md)          |
| macOS    | `.dmg`, Apple Silicon | [Installing on macOS](macos.md)          |
| Browser  | none                  | [Web UI](web-ui.md)                      |

## Documentation

- [Usage](using.md)
- [Streamer / OPSEC mode](opsec-mode.md)
- [Settings](settings.md)
- [Data locations](data.md)
- [Updating](updating.md)
- [Web UI](web-ui.md)

## Next steps

- [Connect to a server](../../getting-started/connect-to-server.md)
- [Migrating from GameVault 1](../../getting-started/migrating-from-gamevault-1.md)
- [GameVault+ setup](../../gamevault-plus/client-setup.md)
- [Client APIs](../../gamevault-plus/client-apis.md)
- [Troubleshooting](../../troubleshooting.md)
