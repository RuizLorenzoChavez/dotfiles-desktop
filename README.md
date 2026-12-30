# Dotfiles Keybindings & Aliases Reference

A quick reference of all custom keybindings, aliases, and helper functions across this Stow-managed `dotfiles` repository.

> **Layout note:** Navigation across Hyprland, WezTerm, Neovim, Yazi, and Zsh uses **Colemak `h / n / e / i`** (`left / down / up / right`).

---

## Table of Contents
- [Hyprland (`hypr/.config/hypr/hyprland.lua`)](#hyprland)
- [WezTerm (`wezterm/.config/wezterm/wezterm.lua`)](#wezterm)
- [Neovim (`nvim/.config/nvim/`)](#neovim)
- [Yazi (`yazi/.config/yazi/keymap.toml`)](#yazi)
- [Zsh Keybindings (`zsh/.config/zsh/bindings.zsh` & `.zshrc`)](#zsh-keybindings)
- [Zsh Aliases & Functions (`zsh/.config/zsh/aliases.zsh`)](#zsh-aliases--functions)

---

## Hyprland

**Main modifier:** `SUPER` (`mainMod`)

### Apps & System
| Keybinding | Action |
|---|---|
| `SUPER + Q` | Launch terminal (`wezterm`) |
| `SUPER + C` | Close active window |
| `SUPER + M` | Exit Hyprland (`hyprshutdown` or `hyprctl dispatch exit`) |
| `SUPER + O` | Open file manager (`wezterm start -- yazi`) |
| `SUPER + Space` | Open Rofi launcher (`~/.config/rofi/launchers/type-1/launcher.sh`) |
| `Print` | Rofi screenshot menu (`~/.config/hypr/scripts/rofi-screenshot.sh`) |
| `SUPER + V` | Rofi clipboard picker (`~/.config/hypr/scripts/rofi-clipboard.sh`) |
| `SUPER + Shift + V` | Delete entry from Rofi clipboard (`rofi-clipboard.sh delete`) |

### Windows, Focus & Layout
| Keybinding | Action |
|---|---|
| `SUPER + T` | Toggle floating window |
| `SUPER + F` | Toggle fullscreen |
| `SUPER + P` | Toggle pseudo-tiling |
| `SUPER + J` | Toggle dwindle split direction |
| `SUPER + Y` | Pin active window |
| `SUPER + H / N / E / I` (or Arrow keys) | Move focus left / down / up / right |
| `SUPER + Shift + H / N / E / I` | Move/swap active window left / down / up / right |
| `SUPER + Ctrl + H / N / E / I` | Resize active window (±40px, repeatable) |
| `SUPER + LMB` (drag) | Drag/move window |
| `SUPER + RMB` (drag) | Resize window |

### Workspaces & Monitors
- **Left monitor (`DP-3`):** Workspaces `1–5` (`1` default)
- **Right monitor (`HDMI-A-1`):** Workspaces `6–10` (`6` default)

| Keybinding | Action |
|---|---|
| `SUPER + 1..9, 0` | Switch to workspace `1..10` (`0` = `10`) |
| `SUPER + Shift + 1..9, 0` | Move active window to workspace `1..10` |
| `SUPER + ,` / `SUPER + .` | Previous / next existing workspace (`e-1` / `e+1`) |
| `SUPER + Mouse Up / Down` | Previous / next existing workspace |
| `SUPER + Shift + ,` / `SUPER + Shift + .` | Move active window to previous / next monitor |
| `SUPER + S` | Toggle `magic` special workspace (scratchpad) |
| `SUPER + Shift + S` | Move active window to `magic` special workspace |

### Audio & Media
| Keybinding | Action |
|---|---|
| `XF86AudioRaiseVolume` / `XF86AudioLowerVolume` | Volume ±5% (`wpctl`, capped at 100%) |
| `XF86AudioMute` / `XF86AudioMicMute` | Toggle speaker / mic mute (`wpctl`) |
| `XF86AudioPlay` / `XF86AudioPause` | Play / pause (`playerctl`) |
| `XF86AudioNext` / `XF86AudioPrev` | Next / previous track (`playerctl`) |

---

## WezTerm

**Leader key:** `Ctrl + a` (1000ms timeout)

| Keybinding | Action |
|---|---|
| `Leader + r` | Split pane horizontally (right, preserves CWD) |
| `Leader + d` | Split pane vertically (down, preserves CWD) |
| `Leader + h / n / e / i` | Focus pane left / down / up / right |
| `Leader + s` | Enter `resize_pane` mode (`h/n/e/i` to resize by 2; `Esc` or `Enter` to exit) |
| `Leader + z` | Toggle pane zoom |
| `Leader + x` | Close current pane (with confirmation) |
| `Leader + c` | Spawn new tab (preserves CWD) |
| `Leader + p` / `Leader + f` | Previous / next tab |
| `Leader + w` | Fuzzy workspace switcher |
| `Leader + [` | Enter Copy Mode (Vim-style scrollback) |
| `Leader + Shift + R` | Reload WezTerm configuration |

---

## Neovim

**Leader key:** `Space` (`mapleader` & `maplocalleader`)

### Core Colemak Navigation & Editing (`lua/config/keymaps.lua`)
| Mode | Keybinding | Action |
|---|---|---|
| `n, x, o` | `h / n / e / i` | Left / Down / Up / Right |
| `n, x, o` | `H` / `I` | Start of line (`^`) / End of line (`$`) |
| `n, x, o` | `N` / `E` | Jump 5 lines down / up |
| `n, x, o` | `j` / `l` | Start of previous / next word (`b` / `w`) |
| `n, x, o` | `J` / `L` | End of word / WORD (`e` / `E`) |
| `n, x, o` | `gj` / `gJ` | End of previous word / WORD (`ge` / `gE`) |
| `n, x, o` | `k` / `K` | Insert (`i`) / Insert at start of line (`I`) |
| `n, x, o` | `m` / `M` | Next / previous search result (`n` / `N`) |
| `n` | `<leader>m` | Set mark (`m`) |
| `n` | `<leader>j` | Join lines (`J`) |
| `n` | `Ctrl + h / n / e / i` | Move to left / lower / upper / right window |
| `n` | `Ctrl + d` / `Ctrl + u` | Half-page down / up (centered) |
| `n` | `Esc` | Clear search highlight |
| `x` | `<` / `>` | Indent left / right (stay in visual mode) |
| `x` | `p` | Paste over selection without overwriting clipboard |
| `i, x` | `tn` | Quick exit to Normal mode (`<Esc>`) |
| `n` | `]b` / `[b` | Next / previous buffer |
| `n` | `<leader>bd` | Close current buffer |

### Starting Menu (`snacks.dashboard` in `lua/plugins/snacks.lua`)
| Key | Action |
|---|---|
| `f` | Find File (`:FzfLua files`) |
| `n` | New File (`:ene \| startinsert`) |
| `g` | Find Text (`:FzfLua live_grep`) |
| `r` | Recent Files in CWD (`:FzfLua oldfiles cwd_only=true`) |
| `c` | Open Neovim Config (`:FzfLua files` in config dir) |
| `s` | Restore Session (`persistence.nvim`) |
| `l` | Open Lazy plugin manager |
| `q` | Quit Neovim |

### Plugins (`lua/plugins/*.lua`)
| Plugin | Keybinding | Action |
|---|---|---|
| **fzf-lua** | `<leader>ff` | Find files |
| | `<leader>fg` | Live grep (search text) |
| | `<leader>fb` | Find open buffers |
| | `<leader>fh` | Search Neovim help |
| **LSP** *(buffer-local)* | `<leader>k` | Hover documentation |
| | `gd` / `gr` | Go to definition / references |
| | `<leader>rn` | Rename symbol |
| | `<leader>ca` | Code action |
| | `<leader>d` | Show line diagnostic float |
| **conform.nvim** | `<leader>cf` | Format buffer (also formats on save) |
| **neo-tree** | `<leader>e` | Toggle Neo-tree sidebar (`h` close node, `i` open) |
| **yazi.nvim** | `<leader>y` / `<leader>Y` | Open Yazi at current file / project root (`<F1>` help) |
| **lazygit.nvim** | `<leader>gg` | Open LazyGit |
| **vim-dadbod-ui** | `<leader>db` | Toggle Database UI |
| **molten-nvim** | `<leader>mi` | Init kernel |
| | `<leader>ml` / `<leader>mv` | Run line / visual selection |
| | `<leader>mc` | Re-run cell |
| | `<leader>mo` / `<leader>mh` | Show / hide output |
| | `<leader>md` | Delete cell output |

---

## Yazi

Yazi uses **Colemak `h / n / e / i`** (`h` parent/left, `n` up, `e` down, `i` enter/right) across `[mgr]`, `[tasks]`, `[spot]`, `[pick]`, `[input]`, `[confirm]`, `[cmp]`, and `[help]`.

### Manager (`[mgr]`) Highlights
| Keybinding | Action |
|---|---|
| `n` / `e` | Previous / next file (reversed from Vim `k/j`) |
| `h` / `i` | Leave (parent dir) / Enter (child dir) |
| `H` / `I` | History back / forward |
| `N` / `E` | Seek down / up 5 units in preview |
| `gg` / `G` | Top / bottom |
| `Ctrl+u` / `Ctrl+d`, `Ctrl+b` / `Ctrl+f` | Half-page / full-page scroll |
| `Space` / `Ctrl+a` / `Ctrl+r` | Toggle select / select all / invert selection |
| `v` / `V` | Visual select / visual unset |
| `o` / `O` / `Enter` | Open / open interactively |
| `y` / `x` / `p` / `P` | Copy / cut / paste / paste (overwrite) |
| `-` / `_` / `Ctrl+-` | Symlink (absolute / relative) / hardlink |
| `d` / `D` | Trash / permanently delete |
| `a` / `A` / `r` | Create / bulk create / rename |
| `.` | Toggle hidden files |
| `f` | Filter files |
| `/` / `?` / `k` / `K` | Find next / prev; jump next / prev match |
| `s` / `S` | Search by name (`fd`) / content (`rg`) |
| `z` / `Z` | Jump via `fzf` / `zoxide` |
| `gh` / `gc` / `gd` / `gt` / `g<Space>` | Go to `~` / `~/.config` / `~/Downloads` / trash / interactive `cd` |
| `cc` / `cC` / `cd` / `cf` / `cn` | Copy path / URL / dirpath / filename / stem |
| `ms` / `mp` / `mb` / `mm` / `mo` / `mn` | Linemode: size / perms / btime / mtime / owner / none |
| `,m` / `,b` / `,e` / `,a` / `,n` / `,s` / `,r` | Sort (uppercase = reverse) |
| `tt` / `tr` / `1–9` / `[` `]` / `{` `}` | New tab / rename tab / switch / prev-next / swap |
| `w` | Show task manager |
| `~` / `F1` | Open help |

> **Input mode (`[input]`):** Insert moved to `k` / `K` (so `i` stays right); end-of-word moved to `j` / `J`.

---

## Zsh Keybindings

Vi mode is enabled (`bindkey -v`, `KEYTIMEOUT=1`) with **Beam cursor** in Insert mode and **Block cursor** in Normal mode.

| Mode | Keybinding | Action |
|---|---|---|
| `viins` | `Ctrl + Space` | Accept `zsh-autosuggestions` |
| `viins` | `Alt + f` | Forward word |
| `viins, vicmd` | `Ctrl + r` | `fzf` incremental history search |
| `viins, vicmd` | `Ctrl + l` | Clear screen |
| `viins, vicmd` | `Alt + r` | Reload Zsh (`exec zsh`) |
| `vicmd, visual` | `h / n / e / i` | Left / history down / history up / right |
| `vicmd` | `u` / `U` | Enter Insert mode / Insert at start of line |
| `vicmd` | `l` | Undo (`vi-undo-change`) |
| `vicmd` | `f` | End of word (`vi-forward-word-end`) |

---

## Zsh Aliases & Functions

### Files & Core Utilities
| Alias | Expands To |
|---|---|
| `ll` | `eza --hyperlink -l -h --icons --group-directories-first -b -F --git --sort=age` |
| `lu` | `ll -a` |
| `ly` | `eza --tree --icons --group-directories-first --sort=age` |
| `cat` | `bat` (or `batcat` on Debian/Ubuntu) |
| `fd` | `fdfind` (when `fdfind` is present) |
| `cls` | `clear` |
| `grep` | `rg --color=auto` |
| `diff` | `diff --color=auto` |
| `df` | `df -h` |
| `vi` | `nvim` |
| `x` | `extract` (universal archive extractor function) |

### Git
| Alias | Expands To |
|---|---|
| `g` | `git` |
| `ga` | `git add` |
| `gcm` | `git commit -m` |
| `gp` | `git push origin` |
| `gcr` | `git clone` |

### Arch Package Management (`pacman` & `yay`)
| Alias | Expands To |
|---|---|
| `install` | `sudo pacman -S --needed` |
| `uninstall` | `sudo pacman -R` |
| `update` | `sudo pacman -Syu` |
| `installed` | `sudo pacman -Q` |
| `yay-install` | `yay -S` |

### Network (`nmcli`)
| Alias | Expands To |
|---|---|
| `wifi-scan` | `nmcli device wifi list` |
| `wifi-list` | `nmcli -f NAME,TYPE,DEVICE connection show \| grep wifi` |
| `wifi-add` | `nmcli --ask device wifi connect` |
| `wifi-connect` | `nmcli connection up` |
| `wifi-disconnect` | `nmcli connection down` |
| `plane-on` / `plane-off` | `nmcli radio all on` / `nmcli radio all off` |

### Bluetooth (`bluetoothctl`) & Web
| Alias / Function | Description |
|---|---|
| `bton` / `btoff` | Power Bluetooth on / off |
| `btscan` | 10-second Bluetooth scan |
| `btpaired` / `btconn-list` | List paired / connected devices |
| `btconn <MAC>` / `btdisc <MAC>` | Connect / disconnect device |
| `btsetup <MAC>` | Automated pair, trust, and connect (`NoInputNoOutput` agent) |
| `btpair-kb <MAC>` | Interactive keyboard pairing (`KeyboardDisplay` agent) |
| `btforget <MAC>` | Remove / unpair device |
| `web-search <query>` | Search DuckDuckGo Lite in `w3m` |
| `extract <file>` (`x`) | Extract `.tar.*`, `.zip`, `.7z`, `.rar`, `.bz2`, `.gz`, `.xz`, `.zst` |
