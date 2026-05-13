# needle-pacman

Natural language Arch Linux package management powered by a finetuned
[Needle](https://github.com/anomalyco/needle) model.

Talk to pacman like you'd talk to a person:

```
$ needle-pacman "install ripgrep"
→ install_package  sudo pacman -S ripgrep
  Execute? [y/N] y

$ needle-pacman "search for a markdown editor in the AUR"
→ search_aur  paru -Ss markdown editor

$ needle-pacman "any updates?"
→ check_updates  checkupdates
linux 6.12.1.arch1-1 -> 6.13.2.arch1-1
```

## How it works

1. You type a natural language request
2. A 26M-parameter Needle model (finetuned on pacman tool calls) generates a
   structured JSON tool call
3. The script maps it to the real `pacman`/`yay`/`paru` command
4. Destructive commands (install, remove) ask for confirmation before executing

## Prerequisites

- Python 3.11+
- [Needle](https://github.com/anomalyco/needle) installed and working in a venv
- The needle venv must be activated (`source /path/to/needle/.venv/bin/activate`)
- `pacman` (always)
- `paru` or `yay` (for AUR search)

## Quickstart

```bash
# Activate the needle virtualenv
source /path/to/needle/.venv/bin/activate

# Try it (uses the included checkpoint)
./needle-pacman --json "install ripgrep"
./needle-pacman "search for a terminal file manager"
./needle-pacman --dry-run "remove firefox recursively"
./needle-pacman "what does the neovim package look like?"
./needle-pacman "any updates?"
```

## Reproduce from scratch

If you want to regenerate the finetuned checkpoint from the base Needle model:

```bash
# 1. Clone and install Needle
git clone https://github.com/anomalyco/needle
cd needle
source ./setup
pip install -e .

# 2. Finetune on the pacman tools dataset
needle finetune /path/to/needle-pacman/pacman_tools.jsonl

# 3. Copy the resulting checkpoint
cp checkpoints/needle_finetuned_*_best.pkl /path/to/needle-pacman/checkpoints/needle_finetuned.pkl
```

## Tools

The model is finetuned to understand 6 tool categories:

| Tool | Query examples |
|------|---------------|
| `check_updates` | "any updates?", "got anything new?", "check for system updates" |
| `install_package` | "install ripgrep", "get me fd and bat", "install starship without asking" |
| `remove_package` | "remove vim", "get rid of discord", "purge thunderbird recursively" |
| `search_packages` | "find a tiling wayland compositor", "is there a package for signal?" |
| `search_aur` | "look up hyprland on the AUR", "find a music visualizer on the AUR" |
| `package_info` | "show info on neovim", "what does the mpv package look like?" |

## Training data

`pacman_tools.jsonl` — 21 examples across 6 tools with varied phrasing styles
(terse, polite, indirect, multi-call). See the file for the full dataset.

## Options

```
--checkpoint PATH   Override the default checkpoint path
--dry-run           Print commands without executing them
--json              Output raw JSON from the model without running commands
```
