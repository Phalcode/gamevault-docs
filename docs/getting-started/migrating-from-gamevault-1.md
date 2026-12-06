---
sidebar_label: Migrating from GameVault 1
description: What carries over from GameVault 1 to GameVault 2, what does not, and how to migrate without losing your library.
sidebar_position: 4
---

# Migrating from GameVault 1

GameVault 2 (codename RockWhistle) is a new client, not an update of GameVault 1.
Your server, account and library stay the same; the client on your computer
changes.

## What carries over

- Your server and account. Sign in with the same credentials.
- The game library, metadata, user data and playtime recorded by the server.
- GameVault+ subscription status.

## What does not carry over

GameVault 2 uses a different layout for game installations. Games installed
with GameVault 1 cannot be reused, so they have to be downloaded and
installed again in GameVault 2.

Local client settings (download folders, window state, themes) are not
imported either. Look through the
[GameVault 2 settings reference](../clients/gamevault-2/settings.md) once after
installing.

## Recommended migration

1. Keep GameVault 1 installed for now.
2. Install GameVault 2 next to it. Both clients can use the same server.
3. Download and install the games you actively play in GameVault 2.
4. Once everything works, uninstall GameVault 1 and remove its old
   `Downloads` and `Installations` folders to free up space.

If disk space is tight, migrate one game at a time and remove the installation
created by GameVault 1 once the new one is verified.

## GameVault+ features

GameVault+ works in both clients, and the subscription follows your Phalcode®
account. Account sign-in, Discord Rich Presence, Steam library sync, Playnite,
community themes and the client APIs are available in GameVault 2. Cloud saves,
multiple profiles and premium themes are still GameVault 1 only. If you depend on
those, keep using GameVault 1 until they arrive; the
[feature comparison](../clients/feature-parity.md#gamevault) lists every
GameVault+ feature with its tracking issue.

## Reporting problems

Bugs in GameVault 2 belong in the
[gamevault-frontend issue tracker](https://github.com/Phalcode/gamevault-frontend/issues).
Server-side problems go to
[gamevault-backend](https://github.com/Phalcode/gamevault-backend/issues).
