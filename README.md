# Aurora Christmas

A dark [Omarchy](https://omarchy.org/) theme built around the *Aurora* Christmas wallpaper and animated cabin loop by **[Nesh3d (`@neshath`)](https://github.com/neshath)** from [neshath/Wallpapers (`Christmas/`)](https://github.com/neshath/Wallpapers/tree/main/Christmas). All rights to the original wallpaper artwork remain with the creator.

![Aurora Christmas desktop preview](.github/readme-hero.jpg)

## What's included

- `colors.toml` with deep midnight-navy surfaces, a quiet candlelit-snow accent (`#dcd6ca`), muted winter ANSI colors, and a 45° moonlit-slate to warm-snow border gradient (`#7d92b5` → `#dcd6ca`). Omarchy generates all app themes from it automatically (Hyprland, shell bar, popups, notifications, lock screen, boot splash, terminals, btop, Neovim, VS Code, and keyboard backlight).
- `backgrounds/1-aurora-cabin.webp`: 8K (`7680×4320`) static wallpaper.
- `backgrounds/intros/1-aurora-cabin.mp4`: silent 9.25-second 4K (`3840×2160`) intro, trimmed from Nesh3d's original *Aurora cabin 4K* video for a clean handoff to the still. Plays once on login and theme switch, then settles onto the static wallpaper.

## Installation

```bash
omarchy theme install https://github.com/shawnyeager/omarchy-aurora-christmas-theme
```

To toggle the boot/switch intro animation independently:

```bash
omarchy theme bg intro toggle
```

## Palette

| Role | Hex | Notes |
| --- | --- | --- |
| Background | `#111626` | Deep arctic midnight sky |
| Dark / Darker BG | `#0c101d` / `#080b14` | Unfocused surfaces and zenith sky |
| Lighter BG / Selection | `#1b2338` / `#2a344d` | Elevated panels and frost highlight |
| Foreground / Bright FG | `#e2ddd5` / `#f2eee6` | Warm starlight text (13.3:1 on BG) |
| Light / Dark FG / Muted | `#c4bfb8` / `#7d88a1` / `#5b6885` | Secondary and recessed text |
| Accent | `#dcd6ca` | Candlelit snow (12.4:1 on BG) |
| Active / Inactive Border | `#7d92b5` → `#dcd6ca` / `#2a344d` | 45° moonlit gradient and muted slate |
| Red / Bright Red | `#d97380` / `#e88f9a` | Muted berry crimson |
| Yellow / Bright Yellow | `#e0b878` / `#edd09d` | Christmas tree starlight gold |
| Orange / Brown | `#d49166` / `#7a5440` | Cabin window amber and log timber |
| Green / Bright Green | `#88b39a` / `#a4ccb4` | Winter pine |
| Cyan / Bright Cyan | `#7ea8b8` / `#9cc2d1` | Dusty arctic ice |
| Blue / Bright Blue | `#849ec7` / `#a3bae0` | Moonlit snowdrift blue |
| Magenta / Bright Magenta | `#b38fc4` / `#caa8db` | Smoky aurora violet |
