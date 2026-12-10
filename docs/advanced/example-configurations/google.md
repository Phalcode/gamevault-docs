---
title: Google
description: Connect GameVault Server to Google as an OpenID Connect provider.
sidebar_position: 2
---

Create an OAuth client ID of type "Web application" in the [Google Cloud Console](https://console.cloud.google.com/apis/credentials). Add the GameVault callback URL as an authorized redirect URI:

```text
https://gamevault.example.com/api/auth/oauth2/login
```

Then configure GameVault with the generated client ID and secret:

```env
AUTH_OAUTH2_CLIENT_ID=XXXXXXXXXXXX-XXXXXXXXXXXXXXXXXXXXXXXXXXXXXX.apps.googleusercontent.com
AUTH_OAUTH2_CLIENT_SECRET=XXXXXX-XXXXXXXXXXXX-XXXXXXXXXXXX
AUTH_OAUTH2_AUTH_URL=https://accounts.google.com/o/oauth2/v2/auth
AUTH_OAUTH2_TOKEN_URL=https://oauth2.googleapis.com/token
AUTH_OAUTH2_USERINFO_URL=https://www.googleapis.com/oauth2/v3/userinfo
```

Set `AUTH_OAUTH2_ENABLED=true` if it is not enabled already. Replace `https://gamevault.example.com` with the public address of your GameVault server.
