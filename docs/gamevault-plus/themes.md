---
title: Themes
description: Import community themes in GameVault 2, or install premium and custom themes in GameVault 1.
sidebar_position: 3
---

GameVault+ adds premium themes and lets you import custom community themes.
GameVault 2 supports community themes in `.gvtheme` files; GameVault 1 supports
its own premium and XAML theme catalogue.

## Community themes in GameVault 2

GameVault 2 ships with light, dark and system themes. With GameVault+ you can
browse the community library, install themes and switch back at any time.

1. Open **Settings → Appearance → Community themes**.
2. Select **Manage** and pick a theme from the **Community library**, or select
   **Import** to import a downloaded `.gvtheme` file.
3. The theme is applied immediately and selected in the **Theme** picker.

The community library is loaded from the
[community themes repository](https://github.com/Phalcode/gamevault-community-themes).
Use the refresh button to load new submissions and **Open repository** to see
the source files.

The **Manage** dialog lists installed themes. You can apply, remove or reinstall
them there. The **Theme** picker also lists installed themes next to System,
Light and Dark. Choosing a built-in theme clears the community selection.

Community themes only change colours. They cannot run code, load remote content
or change layout. Without an active GameVault+ subscription the picker falls
back to the built-in theme; imported themes stay saved and become available
again when the subscription returns.

### Theme file format

A `.gvtheme` file is TOML. Comments are allowed, and only the six base colours
and a name are required.

```toml
# Optional schema version, currently 1.
schema = 1

name = "Midnight Ocean"
author = "your-name"
description = "Calm blues for late-night sessions."
mode = "dark" # optional, inferred from the background when omitted

[colors]
background = "#0b1020" # main background
surface = "#131a2b"    # cards, panels and dialogs
text = "#f2f6ff"       # primary text
muted = "#9aa8bd"      # secondary text
accent = "#6d7cff"     # buttons, links and highlights
border = "#2a3650"     # borders and dividers

# Optional status colours:
success = "#56d692"
warning = "#f1c56c"
danger = "#ef7373"

# Optional colour for text and icons on accent-coloured controls.
# GameVault picks black or white for contrast when omitted.
# onAccent = "#ffffff"
```

- `name` and the six base colours are required.
- `schema` must be `1` when present.
- `mode` is `dark` or `light`; when omitted, GameVault infers it from the
  background.
- Colours must be plain hex values (`#rgb` or `#rrggbb`). The file limit is
  64 kB.
- Unknown keys are ignored so old theme files keep working.

To start a theme, select **Template** in the **Manage** dialog. GameVault
downloads `v2/_template.gvtheme` from the community repository, so the template
always matches the current format. To share a theme, add the file to the `v2`
folder and list it in `v2/index.json` in the
[community themes repository](https://github.com/Phalcode/gamevault-community-themes).
The client loads that index when the library is opened.

Themes are stored per installation. GameVault 2 keeps them in its application
settings on desktop, so they survive app updates; the Web UI keeps them in
browser storage.

## Premium themes in GameVault 1

GameVault 1 ships with these premium themes:

- **Phalcode® (Dark)**: dark theme in the Phalcode® colours.
  ![Phalcode® Dark theme](/img/themes/phalcode_dark.webp)
- **Phalcode® (Light)**: light theme in the Phalcode® colours.
  ![Phalcode® Light theme](/img/themes/phalcode_light.webp)
- **Halloween (Dark)**: orange and black, for autumn horror games.
  ![Halloween (Dark)](/img/themes/halloween_dark.webp)
- **Christmas (Dark)**: dark red and green.
  ![Christmas (Dark)](/img/themes/christmas_dark.webp)

The premium built-in catalogue has not been ported to GameVault 2 yet.

## Custom themes in GameVault 1 (legacy)

GameVault 1 uses XAML theme files, not `.gvtheme` files. Community themes live
in
[Phalcode/gamevault-community-themes](https://github.com/Phalcode/gamevault-community-themes/).

### Install a custom theme

:::note GameVault 1
These steps only apply to GameVault 1. Its XAML themes are not compatible with
GameVault 2.
:::

1. Place the theme `.xaml` file into your `themes` folder. Depending on your
   GameVault installation, the folder is
   `%USERPROFILE%\AppData\Local\Packages\Phalcode.174950BD81C41_dymsgn3qpfjxc\LocalCache\Roaming\GameVault\themes`
   or `%APPDATA%/GameVault/themes`.
2. Open **Settings → Application → Themes** and select the new theme.

### Create a GameVault 1 theme

Copy the latest template from the
[community themes repository](https://github.com/Phalcode/gamevault-community-themes/),
edit it in a text editor and save it in the `themes` folder. The legacy format
uses ARGB hex values, not RGB.

You can share GameVault 1 themes by opening a pull request in the community
repository. GameVault 2 themes are shared in the same repository by adding the
file to the `v2` folder and listing it in `v2/index.json`.
