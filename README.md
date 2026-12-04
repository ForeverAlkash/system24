# system24 for Prism

A [quickshell](https://quickshell.outfoxxed.me) theme port of [refact0r's system24](https://github.com/refact0r/system24) for my [rice](https://github.com/ForeverAlkash/rice) — a Prism fork (Hyprland shell) with a JSON theme engine.

TUI look: neutral greys, one accent, DM Mono everywhere, square corners, 2px borders, flat opaque panels, fieldset-style labels on every card. The colours are the original `:root` palette verbatim (`oklch` values, converted at load time — no recomputation). The accent is the one living part, and matugen drives it: on every wallpaper switch matugen ranks the wallpaper's colours, and the accent — tiles, window borders, title bar text — takes the first one that is neither grey nor black. On a monochrome wallpaper it stays the original purple.

| | |
|---|---|
| ![Home tab](screenshots/hometab.png) | ![Wallpaper picker](screenshots/wallpapers.png) |
| ![System search](screenshots/launcher.png) | ![Spotify](screenshots/spotify.png) |
| ![Discord](screenshots/discord.png) | ![Lock screen](screenshots/lock.png) |
| ![PLM login](screenshots/plm.png) | |

Home tab · wallpaper picker · system search · Spotify (spicetify) · Discord · lock screen · PLM login

## Install

Requires the shell from [ForeverAlkash/rice](https://github.com/ForeverAlkash/rice) (it carries the theme engine, `common/Themes.qml`).

1. Clone it as a theme folder:
   ```bash
   git clone https://github.com/ForeverAlkash/system24 ~/.config/quickshell/themes/system24
   ```
2. Pick it in dashboard → Settings → Theme (it writes `user.theme` in `config.json`), or:
   ```bash
   qs ipc call theme use system24
   ```

The theme is a folder: `system24.json` (colours with a `map` onto the shell's tokens, an accent spectrum, shape and fonts), its `fonts/`, and `matugen/` — the config the shell hands to matugen on every wallpaper switch while the theme is on. Its paths are relative to the folder, so nothing needs editing. The flat file alone (`prism theme install <url to system24.json>`) works too, but brings no matugen: the accent then stays purple. See the rice repo's [`themes/README.md`](https://github.com/ForeverAlkash/rice) for the format.

Discord and Spotify here run refact0r's own [system24 themes](https://github.com/refact0r/system24) to match.

## Lock screens

Two login surfaces follow the theme as well:

- **The shell's lock screen** (preview with `qs ipc call lock preview`) drops the
  blurred wallpaper for a flat themed surface with the system24 frame while a flat theme
  is on — prism keeps the wallpaper look.
- **PLM** (Prism Login Manager, the greetd greeter) has a theme in `plm-system24/`: the
  same palette as a console login with a tmux-style status bar. Install and activate:

  ```bash
  sudo plm theme install plm-system24 --activate
  ```

  The greeter sees only system-wide fonts, so DM Mono has to be installed there:
  `fonts/` → `/usr/share/fonts` (or any font dir), then `fc-cache -f`.

## Credits

- [refact0r/system24](https://github.com/refact0r/system24) (MIT) — palette, Discord and spicetify themes
- [DM Mono](https://fonts.google.com/specimen/DM+Mono) (OFL, in `fonts/`) — the theme font
