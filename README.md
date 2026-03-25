# td-tui

Minimal TUI for Apple Reminders via [remindctl](https://github.com/steipete/remindctl).

Manage your reminders from the terminal — syncs to iPhone/iPad/Mac via iCloud automatically.

![Python](https://img.shields.io/badge/python-3.8+-blue)
![macOS](https://img.shields.io/badge/platform-macOS-lightgrey)
![License](https://img.shields.io/badge/license-MIT-green)

## Requirements

- macOS
- Python 3.8+
- [remindctl](https://github.com/steipete/remindctl)

```bash
brew install steipete/tap/remindctl
```

## Install

```bash
curl -fsSL https://raw.githubusercontent.com/FallseF/td-tui/main/td-tui -o ~/.local/bin/td-tui
chmod +x ~/.local/bin/td-tui
```

## Usage

```bash
td-tui
```

## Keybindings

| Key | Action |
|-----|--------|
| `j` / `↓` | Move down |
| `k` / `↑` | Move up |
| `g` | Jump to top |
| `G` | Jump to bottom |
| `a` | Add reminder |
| `x` | Mark done |
| `d` | Delete |
| `r` | Reload |
| `q` / `ESC` | Quit |

## Optional aliases

Add to `~/.zshrc`:

```bash
alias td='remindctl show all --plain | awk -F"\t" "\$3==\"0\"{i++; print i\") \"\$6}"'
alias tda='remindctl add'
alias tdd='remindctl complete'
```

## License

MIT
