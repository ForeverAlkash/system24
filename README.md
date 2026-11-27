# system24 for Prism

A [quickshell](https://quickshell.outfoxxed.me) theme port of [refact0r's system24](https://github.com/refact0r/system24) for my [rice](https://github.com/ForeverAlkash/rice) — a Prism fork (Hyprland shell) with a JSON theme engine.

TUI look: neutral greys, one purple accent, DM Mono everywhere, square corners, 2px borders, flat opaque panels, fieldset-style labels on every card. The colours are the original `:root` palette verbatim (`oklch` values, converted at load time — no recomputation), and while the theme is on the shell never recolours from wallpaper changes.

| | |
|---|---|
| ![Home tab](screenshots/hometab.png) | ![Wallpaper picker](screenshots/wallpapers.png) |
| ![System search](screenshots/launcher.png) | ![Spotify](screenshots/spotify.png) |
| ![Discord](screenshots/discord.png) | |

Home tab · wallpaper picker · system search · Spotify (spicetify) · Discord

## Install

Requires the shell from [ForeverAlkash/rice](https://github.com/ForeverAlkash/rice) (it carries the theme engine, `common/Themes.qml`).

1. Copy `system24.json` into `~/.config/quickshell/themes/` and the fonts into `~/.config/quickshell/themes/fonts/`.
2. Pick it in dashboard → Settings → Theme (it writes `user.theme` in `config.json`), or:
   ```bash
   qs ipc call theme use system24
   ```

A theme file is a single JSON: colours (with a `map` onto the shell's tokens), an accent spectrum, shape (rounding/borders/flat/labels) and fonts — see the rice repo's [`themes/README.md`](https://github.com/ForeverAlkash/rice) for the format. Drop another JSON into `themes/` and it shows up in the picker.

Discord and Spotify here run refact0r's own [system24 themes](https://github.com/refact0r/system24) to match.

## Credits

- [refact0r/system24](https://github.com/refact0r/system24) (MIT) — palette, Discord and spicetify themes
- [DM Mono](https://fonts.google.com/specimen/DM+Mono) (OFL, in `fonts/`) — the theme font
