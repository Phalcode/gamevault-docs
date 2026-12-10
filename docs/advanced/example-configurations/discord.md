---
title: Discord
description: Connect GameVault Server to Discord as an OAuth2 provider.
sidebar_position: 3
---

Create an application in the [Discord Developer Portal](https://discord.com/developers/applications). Add the GameVault callback URL as a redirect in the OAuth2 settings:

```text
https://gamevault.example.com/api/auth/oauth2/login
```

Then configure GameVault with the application's client ID and client secret:

```env
AUTH_OAUTH2_CLIENT_ID=XXXXXXXXXXXXXXXXXXXXXXXX
AUTH_OAUTH2_CLIENT_SECRET=XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX
AUTH_OAUTH2_AUTH_URL=https://discord.com/oauth2/authorize
AUTH_OAUTH2_TOKEN_URL=https://discord.com/api/oauth2/token
AUTH_OAUTH2_SCOPES=openid,email,identify
AUTH_OAUTH2_USERINFO_URL=https://discord.com/api/users/@me
```

Set `AUTH_OAUTH2_ENABLED=true` if it is not enabled already. Replace `https://gamevault.example.com` with the public address of your GameVault server.
