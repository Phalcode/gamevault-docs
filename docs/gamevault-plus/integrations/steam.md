---
title: Steam
description: Add GameVault titles to your Steam library as Non-Steam Games and launch them from Steam.
sidebar_position: 3
---

GameVault+ integrates with [Steam](https://steampowered.com) through Steam library sync. While the sync is enabled, installed games appear in your Steam library as Non-Steam Games. Starting one from Steam launches it through GameVault and keeps your configured launch options.

## Prerequisites

- You are [signed in to GameVault+](../client-setup.md) with an active subscription.
- Steam is installed and you have signed in at least once.
- You use the GameVault desktop app. The Web UI cannot write Steam's files.
- Exit Steam fully with **Steam â†’ Exit** before changing the sync, so Steam
  cannot overwrite the file when it shuts down.

## Enable Steam library sync

### GameVault 2

1. Open **GameVault+** in the sidebar.
2. On the **Steam** card, switch **Sync** on.
3. Restart Steam. Your installed games appear under **Non-Steam Games**.

The switch is off by default and stays disabled until GameVault+ is active. The
card shows how many games are synced and whether Steam was found.

### GameVault 1 (legacy)

1. Fully shut down Steam with **Exit Steam**.
2. Open **Settings â†’ GameVault+ â†’ Features â†’ Steam**.
3. Switch **Sync** on.
4. Restart Steam.

## What the sync writes

- One Non-Steam shortcut per installed game owned by the current server. The
  shortcut opens a `gamevault://start` link, so launching it goes through
  GameVault and uses the game's launch options.
- Cover art and background images from GameVault's image cache. Games without
  cached art still get a shortcut; the art is added on a later sync.
- New installations are added automatically. Uninstalled games and entries for
  another server are removed on the next sync.
- Switching the sync off or losing the GameVault+ subscription removes the
  GameVault entries again.

GameVault only manages entries whose target is a `gamevault://start` link. Every
other shortcut in your Steam library is preserved. Before the first write,
GameVault creates `shortcuts.vdf.backup` next to Steam's `shortcuts.vdf`; copy it
back while Steam is closed to restore the previous list. GameVault 1 also shows a
**Restore Backup** button for this.

The sync supports native Steam on Windows, Linux and macOS, including Flatpak and
Snap installations on Linux. It targets the last logged-in Steam account.

## Important notes

- Steam reads the shortcut list at startup. Restart Steam after enabling the
  sync and after installing or uninstalling games.
- If Steam is running and rewrites its configuration, changes can be
  overwritten. The next GameVault start or sync writes them again.
- The GameVault 2 sync has no separate "Restore Backup" button. The backup file
  is next to `shortcuts.vdf` in the active Steam account's `config` folder.
- Toggling the sync off removes only the shortcuts GameVault created. Your own
  Non-Steam Games stay untouched.

## Troubleshooting

- **No games appear:** check that the Steam card shows Steam as available and
  that you restarted Steam. Games installed for a different server are skipped.
- **Some games are missing:** they may have no cached cover image yet; the
  shortcut is still created and the artwork follows later.
- **Entries disappeared:** Steam may have rewritten the file while it was
  running. Close Steam, toggle the sync off and on, then restart Steam.
