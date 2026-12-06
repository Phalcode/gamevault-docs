---
title: Playnite
description: Browse, install and launch GameVault titles from Playnite with the GameVault extension.
sidebar_position: 2
---

GameVault+ integrates with [Playnite](https://playnite.link) through the [Playnite Library Extension](https://playnite.link/addons.html#GameVault_fab8be77-18ab-4e6c-ad3d-89097b492d74). It lets you browse, launch, and install GameVault titles from Playnite.

## Prerequisites

- You are [signed in to GameVault+](../client-setup.md) with an active subscription.
- You use the GameVault desktop app on Windows and are signed in to your server.
- Playnite is installed.

## Install the extension

1. Open **Add-ons...** in Playnite with F9 or the context menu in the top left
   corner.
2. Select **Browse â†’ Libraries**.
3. Search for GameVault and install the **GameVault Library Extension**.
4. Restart Playnite if necessary.

![Extension Browser Screenshot](/img/plus/integrations/playnite/download.webp)

:::note Alternative download
You can also download the extension from the
[GitHub Releases](https://github.com/Phalcode/gamevault-playnite-integration/releases)
or the [Playnite website](https://playnite.link/addons.html#GameVault_fab8be77-18ab-4e6c-ad3d-89097b492d74)
directly.
:::

## Communication with the client

The extension talks to GameVault through the [client APIs](../client-apis.md). It
reads the game list and sends launch and install requests through the same local
APIs that the command line and `gamevault://` links use. You do not need a
separate Playnite login. The extension reads the game list from the server linked
to the currently signed-in GameVault client.

GameVault 2 implements the same API as GameVault 1. Keep the desktop app running
and connected while you use the extension; installing and uninstalling games
from Playnite requires an active GameVault+ subscription, like any other client
API call.

## What you can do

- Browse the library that belongs to the connected GameVault server and account.
- Launch installed games through GameVault, including their launch options.
- Install missing games.
- Uninstall installed games. GameVault still asks for confirmation before it
  removes anything.

## Troubleshooting

- **The extension finds no games:** start the GameVault desktop app, sign in to
  your server, and refresh the Playnite library.
- **Installing asks for a subscription:** GameVault+ is not active for the
  connected server, or the client is still checking the subscription. Open the
  GameVault+ page and recheck the licence.
- **Nothing happens on launch or install:** make sure the GameVault desktop app
  is running and that the extension is up to date.
