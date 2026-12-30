# Omarchy Game Mode 🎮

An immersive, console-style **Game Mode** utility for [Omarchy Linux](https://omarchy.org/), powered by Gamescope, Steam Gamepad UI, and Hyprland's hidden `special:gaming` workspace.

## Features

- **Hidden Console Space (`special:gaming`)**: Gamescope, Steam Big Picture, and Steam games live cleanly outside your numbered workspaces (`1`–`9`), always returning you to the exact workspace you were on.
- **One-Key Instant Switch (<kbd>Super</kbd> + <kbd>G</kbd>)**: Enters Game Mode directly with zero menu friction, or toggles smoothly between your game and desktop while keeping your game running.
- **Compact Control Menu (<kbd>Super</kbd> + <kbd>Ctrl</kbd> + <kbd>G</kbd>)**: Jump between `Gaming` and `Desktop`, or `Exit` completely.
- **Distraction-Free Immersion**: Automatically hides the top bar (and restores it instantly even if you leave with `Super + 1`), silences notifications (DND), pauses screensaver/idle lock (controller-friendly), and pauses Nightlight — faithfully restoring your previous desktop state on exit.
- **Auto-Restore on Exit**: Closing Steam / Gamescope automatically exits Game Mode and restores your desktop.

## Dependencies

- `hyprland` (Omarchy default)
- `jq` (for Hyprland JSON queries)
- `gamescope`
- `steam`

## Installation

Clone the repository and run the installer to set up `omarchy-game-mode`, the `special:gaming` window rules, automatic bar sync, and `Super + G` / `Super + Ctrl + G` bindings:

```bash
git clone https://github.com/Mojarras7/omarchy-game-mode.git
cd omarchy-game-mode
./install.sh
```

## Usage

- **<kbd>Super</kbd> + <kbd>G</kbd>** — Enter Game Mode, or switch instantly between Game and Desktop.
- **<kbd>Super</kbd> + <kbd>Ctrl</kbd> + <kbd>G</kbd>** — Open the compact control menu (`Desktop`, `Gaming`, `Exit`).

## Removal

```bash
rm -f ~/.local/bin/omarchy-game-mode
rm -rf ~/.local/state/omarchy/game-mode
```

Then remove the `special:gaming` rules from `~/.config/hypr/hyprland.lua` and the `omarchy-game-mode` bindings from `~/.config/hypr/bindings.lua`, and run `hyprctl reload`.

## License

MIT — see [LICENSE](LICENSE).
