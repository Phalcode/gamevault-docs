---
title: Client APIs
description: Use the GameVault desktop client from the command line, gamevault:// links or the Windows named pipe, and read the query reference.
sidebar_position: 4
---

The GameVault Client APIs let other programs drive the GameVault desktop app: open the app or a game page, install, uninstall and start games. GameVault 2 implements the same actions over the command line, the `gamevault://` URI scheme and the Windows named pipe, which is how the [Playnite integration](./integrations/playnite.md) talks to the client.

The APIs are a GameVault+ feature. Without an active subscription, `install` and `uninstall` open the GameVault+ checkout instead, and `start` does not install a missing game automatically.

## Availability

| Interface    | Platforms             | Notes                                                                 |
| ------------ | --------------------- | --------------------------------------------------------------------- |
| Command line | Windows, Linux, macOS | Actions are forwarded to a running client, otherwise the app starts.  |
| URI          | Windows, Linux, macOS | The desktop app registers the `gamevault://` scheme.                  |
| Named pipe   | Windows               | The `GameVault` pipe returns one line for queries; actions run there. |

The named pipe only exists while the desktop app is running. The CLI and URI
interfaces can start the app themselves.

## Actions and parameters

| Action         | Required parameters | Optional parameters                        |
| -------------- | ------------------- | ------------------------------------------ |
| `show`         | none                | `gameid`, `minimized`                      |
| `install`      | `gameid`            | `versionid`, `minimized`                   |
| `uninstall`    | `gameid`            | `minimized`                                |
| `start`        | `gameid`            | `autoinstall`, `minimized`                 |
| `help`         | none                | action name                                |
| `version`      | none                | none                                       |
| `query` (pipe) | `query`             | `gameid` for queries that address one game |

- `show` opens the app or a game page. Without `gameid` it brings the main window forward.
- `install` opens the Downloads tab and starts the download. If the game is already installed, it only opens the game page.
- `uninstall` opens the game page and the uninstall confirmation. The game is removed only after you confirm.
- `start` launches an installed game. If the game is missing and `autoinstall` is not `false`, a GameVault+ subscriber gets the normal download flow in the Downloads tab; everyone else gets the game page.
- `help` and `version` open a dialog in the desktop app; GameVault has no console window.
- `query` is answered through the named pipe only. A URI-delivered query has no channel to return a result.

### Parameter values

- `gameid` and `versionid` are positive integers.
- `minimized=true` keeps the window in the background. `minimized=false` brings it forward.
- Without `minimized`, `show`, `install` and `uninstall` bring the window forward. `start` and `query` stay in the background, so a game can launch without interrupting you.
- `autoinstall` controls only `start`. It defaults to `true`; use `autoinstall=false` to open the game page instead of downloading.
- Parameter names in URIs are case-insensitive (`gameID` works).

## Command line

Put the action first and the parameters after it. Options accept `--key=value` and `--key value`.

```ps1
# Open GameVault
gamevault.exe

# Open a game page
gamevault.exe show --gameid=3

# Start the download of a game
gamevault.exe install --gameid=3

# Uninstall a game (asks for confirmation)
gamevault.exe uninstall --gameid=3

# Launch a game, installing it first if needed
gamevault.exe start --gameid=3

# Launch a game and bring GameVault into view
gamevault.exe start --gameid=3 --minimized=false

# Same parameters without "="
gamevault.exe start --gameid 3 --autoinstall false

# Show help or the client version
gamevault.exe help
gamevault.exe help start
gamevault.exe version
```

A bare `gamevault.exe` is the same as `show`. Unknown actions show the help
dialog. The legacy `--uridata "<uri>"` argument is still accepted and performs
the URI action.

The examples use the Windows executable name. On Linux and macOS use the
GameVault binary name instead.

GameVault runs as a single instance. Starting the executable while it is running
forwards the arguments to the existing window; the action and focus rules above
still apply.

## URI

```uri
gamevault://show
gamevault://show?gameid=3
gamevault://show?minimized=true
gamevault://install?gameid=3
gamevault://install?gameid=3&versionid=9
gamevault://uninstall?gameid=3
gamevault://start?gameid=3
gamevault://start?gameid=3&autoinstall=false
gamevault://start?gameid=3&minimized=false
```

`versionid` on `install` selects a specific game version, which is what the Web UI uses for **Download via GameVault Client**.

Links received before you sign in are remembered and applied after the client is
ready, so a cold start does not lose them. Uninstall links always stop at the
confirmation dialog. URI `query` links are accepted, but there is no response
channel; use the named pipe for queries.

## Named pipe

The desktop app creates the Windows named pipe `GameVault` when it starts. Another
program connects, writes one URI line, and reads one line back when the action is
a query.

```text
gamevault://query?query=installed&gameid=3
```

The legacy `ShowMainWindow` message brings the main window forward and returns no
response. Unknown messages are ignored.

Queries return:

| Query                 | Response                                                                  |
| --------------------- | ------------------------------------------------------------------------- |
| `exists`              | `True` if the game is installed or the current server knows it.           |
| `installed`           | `True` if the game is installed for the current server.                   |
| `downloaded`          | `True` if the game is installed or a download is queued.                  |
| `getname`             | The game title.                                                           |
| `getinstalldirectory` | The installation folder, or an empty line when the game is not installed. |
| `getappversion`       | The GameVault client version.                                             |
| `getserverurl`        | The connected server URL.                                                 |
| `isloggedin`          | `True` or `False`.                                                        |
| `getallgames`         | Base64 of the UTF-8 JSON from the server's `/api/games?limit=-1` request. |

Queries that address a game need `gameid`. Failures return one of
`error: no game id`, `error: invalid query`, `error: game not found` or
`error: timeout`. A query that the client cannot answer within ten seconds
returns `error: timeout`.

### C# example

```csharp
using System;
using System.IO;
using System.IO.Pipes;
using System.Text;
using System.Threading;
using System.Threading.Tasks;

public static class GameVaultInteraction
{
    public static async Task<string> SendPipeMessage(string message, CancellationToken cancellationToken, bool expectsResult = false, int timeout = 500)
    {
        string result = null;
        using var client = new NamedPipeClientStream("GameVault");
        StreamWriter writer = null;
        StreamReader reader = null;

        try
        {
            await client.ConnectAsync(timeout, cancellationToken);

            writer = new StreamWriter(client, Encoding.UTF8, 1024, leaveOpen: true) { AutoFlush = true };
            await writer.WriteLineAsync(message);

            if (expectsResult)
            {
                reader = new StreamReader(client, Encoding.UTF8, false, 1024, leaveOpen: true);
                result = await reader.ReadLineAsync();
            }
        }
        finally
        {
            SafeDispose(writer);
            SafeDispose(reader);
            SafeDispose(client);
        }

        return result;
    }

    private static void SafeDispose(IDisposable disposable)
    {
        if (disposable == null)
            return;

        try
        {
            disposable.Dispose();
        }
        catch (Exception) { }
    }
}
```

## GameVault+ gate

`install` and `uninstall` require an active GameVault+ subscription for the
connected server. Without one, the GameVault+ checkout opens instead of acting
on the game. `start` still works for installed games; for a missing game it only
auto-installs for subscribers in the Downloads tab, otherwise it opens the game
page.

Calls started from the app's own interface are not affected. Uninstall requests
from any interface go through the normal confirmation dialog.

## Next steps

- [Playnite integration](./integrations/playnite.md)
- [Client setup](./client-setup.md)
- [GameVault 2 usage](../clients/gamevault-2/using.md)
