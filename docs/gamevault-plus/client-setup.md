---
title: Client setup
description: Activate GameVault+ in GameVault 2 or GameVault 1 and sign in with your Phalcode account.
sidebar_position: 2
---

GameVault+ works in GameVault 2 and GameVault 1. You sign in once with your
Phalcode® account; the subscription is tied to that account, not to a device or
server.

## GameVault 2

GameVault 2 has a **GameVault+** page in the sidebar, both in the desktop app
and in the [Web UI](../clients/gamevault-2/web-ui.md).

1. Open **GameVault+** in the sidebar.
2. In the **Account** card, select **Login or Register**.
3. Sign in or create a Phalcode® account in the window that opens. The
   GameVault+ page updates when the sign-in completes.
4. Select **Subscribe to GameVault+** if the page says you are not subscribed,
   then finish the checkout and select **Recheck License** on the page.

With an active subscription the page shows the start and renewal dates, the
**Manage Billing** button and the GameVault+ feature cards.

### Desktop app and Web UI

The desktop app stores its GameVault+ session locally, so the page keeps
showing the last known subscription after a restart or while Phalcode cannot be
reached. Recheck when you are back online.

The Web UI signs in through your browser. It can manage the account and the
subscription, but the local integrations are desktop-only: the **Discord** and
**Steam** cards only show their switches in the [desktop app](../clients/gamevault-2/overview.md),
and the [client APIs](client-apis.md) require the desktop app.

### Troubleshooting a missing licence

- **Recheck License** in the subscription card fetches the state again.
- If the page says your session expired, sign in again.
- A newly purchased subscription can take a moment to confirm. Recheck after the
  payment provider confirms it.
- Logging out ends the GameVault+ session created by the sign-in window.

## GameVault 1 (legacy)

GameVault 1 is maintenance-only. Its GameVault+ settings are in
**Settings → GameVault+**.

1. Open the GameVault client and go to **Settings → GameVault+**.
2. Select **Log In** and enter your Phalcode® credentials.
3. Keep the GameVault+ page open while it fetches your licence.

The client stores the credentials and tries to sign in automatically on the
next start. A valid licence is cached locally, so GameVault+ features keep
working offline until the subscription period ends. **Refresh** fetches the
licence again.

## Verify

- The GameVault+ page shows **You are subscribed to GameVault+** and your
  renewal date.
- The **Discord** and **Steam** switches on the GameVault+ page are enabled in
  the desktop app.
- A client API call such as `gamevault.exe install --gameid=3` proceeds instead
  of opening the checkout.

## Next steps

- [Client APIs](client-apis.md)
- [Discord integration](integrations/discord.md)
- [Steam integration](integrations/steam.md)
- [Playnite integration](integrations/playnite.md)
