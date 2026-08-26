# Iron Man Theme for Omarchy

Dark navy / repulsor red / gold-visor theme built to match the
`wallhaven-q67oel.jpg` background.

Palette: near-black navy background, red accent (`#e8352c`), gold (`#e8b923`),
steel blue (`#2b4c9c`), cyan eye-glow (`#7fd8ff`).

## Install

```bash
mkdir -p ~/.config/omarchy/themes/ironman/backgrounds
cp colors.toml shell.toml preview.png ~/.config/omarchy/themes/ironman/
cp backgrounds/wallhaven-q67oel.jpg ~/.config/omarchy/themes/ironman/backgrounds/
omarchy theme set ironman
```

Omarchy regenerates the terminal/Hyprland/shell configs from `colors.toml`
on `theme set`.

## Apply changes after edits

```bash
omarchy theme set ironman   # regenerate everything from colors.toml
hyprctl reload              # pick up hyprland.lua border colors
omarchy restart shell       # pick up quickshell bar/workspace colors
```

## Files

- `colors.toml` — theme palette, source of truth for all generated configs.
- `shell.toml` — overlay: forces quickshell bar text/icons to repulsor red (`#e8352c`) instead of the generated near-white, matching the active workspace pill color.
- `preview.png` — lock-screen preview, cropped from the wallpaper.
- `backgrounds/wallhaven-q67oel.jpg` — the Iron Man wallpaper this theme is built around.
