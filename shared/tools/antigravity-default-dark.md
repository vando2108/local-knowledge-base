---
project: shared
type: pattern
status: active
created: 2026-12-03
updated: 2026-12-03
tags:
  - shared
  - type/pattern
  - status/active
  - theme
aliases: [Antigravity theme, Antigravity Default Dark]
sources: []
---

# Antigravity Default Dark in Pi, Ghostty, and Neovim

> Use the Antigravity **agent** appearance as the source for a consistent dark theme across the terminal and editor.

## Palette

In Antigravity’s agent **Appearance** settings, select **Dark**, **Strong** contrast, and the **Default Dark** preset. This is separate from the editor’s `workbench.colorTheme` (Tokyo Night on this setup).

| Role | Color |
| --- | --- |
| Background | `#070708` |
| Foreground | `#FFFFFF` |
| Accent | `#2F71E3` |
| Readable blue for links and labels | `#6FA5FF` |
| Comment | `#8292A2` |
| Keyword | `#67D9EF` |
| Function and type | `#E6DB74` |
| String | `#A6E32E` |
| Number | `#AE81FF` |

## Apply or restore the setup

| Tool | Config | Apply |
| --- | --- | --- |
| Ghostty (macOS) | `~/Library/Application Support/com.mitchellh.ghostty/config`: `background = #070708` | Press `⌘⇧,` to reload. Verify with `ghostty +validate-config` and `ghostty +show-config --changes-only=false`. |
| Pi | `~/.pi/agent/themes/antigravity-default-dark.json`; `~/.pi/agent/settings.json` selects `"theme": "antigravity-default-dark"`. | Run `/reload`; select `antigravity-default-dark` in `/settings` → **Theme** if needed. |
| Neovim (LazyVim) | `~/.config/nvim/colors/antigravity-default-dark.lua`; `~/.config/nvim/lua/plugins/colorscheme.lua` sets `LazyVim/LazyVim`’s `opts.colorscheme` to `"antigravity-default-dark"`. | Restart, or run `:colorscheme antigravity-default-dark`. Check `:highlight Normal` for `guibg=#070708`. Use `:colorscheme kanagawa` to switch back for the current session. |

## Background behavior

- Pi inherits its main interactive background from Ghostty through tmux when tmux pane styles are `default`. Pi’s theme colors its message and tool panels separately. Its `export.pageBg` sets the HTML background, not the terminal canvas.
- Neovim sets its `Normal` highlight background to `#070708` explicitly, so it matches even in a terminal using a different background.

## Related

- [[../_index|Shared Knowledge Index]]
