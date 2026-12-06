---
title: Discord
description: Show the game you are playing in Discord with GameVault+ Rich Presence.
sidebar_position: 1
---

GameVault+ integrates with [Discord](https://discord.com) through Discord Rich
Presence. While a game from your GameVault installation is running, your Discord
profile shows its title and the GameVault app card.

## Prerequisites

- You are [signed in to GameVault+](../client-setup.md) with an active subscription.
- The GameVault desktop app is running. The Web UI cannot reach Discord.
- The Discord desktop app is installed, running and signed in. Discord Rich
  Presence does not work through the Discord website.

## Enable Discord Rich Presence

### GameVault 2

1. Open **GameVault+** in the sidebar.
2. On the **Discord** card, switch **Sync** on.
3. Start a game. GameVault adds it to your Discord profile.

The switch is off by default and stays disabled until GameVault+ is active. The
card shows whether Discord is reachable and which game is currently shared.

### GameVault 1 (legacy)

1. Open **Settings â†’ GameVault+ â†’ Features â†’ Discord**.
2. Switch **Sync** on.

## What Discord shows

- The game title currently tracked by the playtime tracker.
- The GameVault app card with the **What's GameVault?** button.

The presence clears when the tracker confirms the game has closed. Closing the
game through its own launcher can take up to about two minutes to detect, the
same grace period the playtime tracker uses. It also clears immediately when you
switch Discord sync off or the GameVault+ subscription becomes inactive.

Nothing leaves your computer: GameVault talks to the local Discord client only,
and the GameVault server is not involved.

## Troubleshooting

- If the card says Discord is not reachable, start the Discord desktop app and
  sign in, then start the game again.
- If the presence does not appear for a running game, check that the game is
  tracked in the library and that the switch is on.
- Discord privacy settings control who can see your activity. Manage them in
  Discord under **Settings â†’ Activity Privacy**.
