---
title: Authelia
description: Connect GameVault Server to Authelia as an OpenID Connect provider.
sidebar_position: 1
---

[Authelia](https://www.authelia.com) is an open-source authentication server for self-hosted applications. When its OpenID Connect provider is enabled, GameVault can use it for single sign-on.

This guide assumes Authelia is running with OpenID Connect enabled and that GameVault has a URL players can reach. You need access to both configuration files.

## Create the client secret

Authelia recommends storing a PBKDF2 hash of the client secret. GameVault needs the plain secret, so generate both at once:

```bash
docker run --rm authelia/authelia:latest authelia crypto hash generate pbkdf2 --variant sha512 --random --random.length 72 --random.charset rfc3986
```

The command prints a plain secret and its hash. Put the hash into the Authelia client below and the plain secret into `AUTH_OAUTH2_CLIENT_SECRET` later.

## Add the client to Authelia

Add this client to the `identity_providers.oidc.clients` list in Authelia's configuration:

```yaml
identity_providers:
  oidc:
    clients:
      - client_id: "gamevault"
        client_name: "GameVault"
        client_secret: "$pbkdf2-sha512$..."
        public: false
        redirect_uris:
          - "https://gamevault.example.com/api/auth/oauth2/login"
        scopes:
          - "openid"
          - "email"
          - "profile"
        token_endpoint_auth_method: "client_secret_post"
        require_pkce: false
```

Replace `https://gamevault.example.com` with the public address of your GameVault server. The redirect URI must match `AUTH_OAUTH2_CALLBACK_URL` exactly.

Two settings in this client are required for GameVault:

- `token_endpoint_auth_method: "client_secret_post"` makes Authelia accept the client credentials from the token request body, which is how GameVault sends them. The Authelia default, `client_secret_basic`, rejects that request with `invalid_client`.
- `require_pkce: false` turns off PKCE, which GameVault does not support.

Keep `public: false` because the client has a secret.

## Configure GameVault

```env
AUTH_OAUTH2_CLIENT_ID=gamevault
AUTH_OAUTH2_CLIENT_SECRET=the-plain-secret
AUTH_OAUTH2_AUTH_URL=https://auth.example.com/api/oidc/authorization
AUTH_OAUTH2_TOKEN_URL=https://auth.example.com/api/oidc/token
AUTH_OAUTH2_USERINFO_URL=https://auth.example.com/api/oidc/userinfo
AUTH_OAUTH2_ISSUER_URL=https://auth.example.com
AUTH_OAUTH2_JWKS_URL=https://auth.example.com/jwks.json
AUTH_OAUTH2_CALLBACK_URL=https://gamevault.example.com/api/auth/oauth2/login
AUTH_OAUTH2_VERIFY_ID_TOKEN=true
```

Set `AUTH_OAUTH2_ENABLED=true` if it is not enabled already. Replace `auth.example.com` with the address of your Authelia instance and `gamevault.example.com` with the public GameVault address.

- `AUTH_OAUTH2_CLIENT_SECRET` is the plain secret from the first step. Do not use the hash here.
- `AUTH_OAUTH2_ISSUER_URL` is Authelia's base URL. GameVault compares it with the `iss` claim of the ID token, so it must match the issuer in Authelia's discovery document.
- `AUTH_OAUTH2_JWKS_URL` must serve a JWK Set, not the discovery document. You can remove it and let GameVault read `jwks_uri` from discovery instead.
- `AUTH_OAUTH2_CALLBACK_URL` must be listed in the Authelia client's `redirect_uris`.

The authorization and token URLs are Authelia's fixed OpenID Connect endpoints. `AUTH_OAUTH2_USERINFO_URL` is optional; GameVault uses it for additional profile claims.

## Test the login

Restart Authelia and GameVault, then open:

```text
https://gamevault.example.com/api/auth/oauth2/login
```

Authelia asks you to sign in and approve the requested scopes. GameVault then returns a JSON response containing `access_token` and `refresh_token`, and registers a user from the claims Authelia sends.

If the login fails, set `SERVER_LOG_LEVEL=debug` for more detail. An `invalid_client` error usually means the client secret pair or `token_endpoint_auth_method` does not match.

See the [Authelia OpenID Connect documentation](https://www.authelia.com/configuration/identity-providers/openid-connect/clients/) for all client options.
