# Doubao Pixel

A pixel-art dark theme for [Omarchy](https://omarchy.org), built from the palette of the Doubao CLI welcome screen: near-black ink, azure accent, and the character's skin and hair tones.

![Doubao Pixel](preview.png)

## Install

```bash
omarchy theme install https://github.com/X15964623340/omarchy-doubao-pixel-theme
```

Then pick it from *Super + Space → Style → Theme*, or apply it directly:

```bash
omarchy theme set doubao-pixel
omarchy theme bg next   # cycle through the three wallpapers
```

`omarchy theme update` keeps it current.

## Palette

| Role | Color | |
| --- | --- | --- |
| Background | `#1b1b27` | ink, taken from the CLI banner |
| Darker background | `#101018` | |
| Panel / selection | `#243254` | the banner's navy panel |
| Accent | `#3d7bff` | the logo azure `#0464f8`, lifted for legibility |
| Foreground | `#dde3f2` | |
| Muted | `#535568` | |
| Cyan | `#56c8e8` | the prompt chevron |
| Skin | `#fdd7cb` | mascot highlight |
| Brown | `#5f3021` | mascot hair |

Full set, including the `bright_*` variants, lives in [`colors.toml`](colors.toml). Everything else — Alacritty, Foot, Ghostty, Kitty, btop, Helix, Neovim, VSCode, Obsidian, Chromium, Hyprland borders, the bar and lock screen — is generated from that file by Omarchy's own templates.

## Backgrounds

Three 16:9 wallpapers, 4096×2304, generated in the same pixel grid and palette as the CLI's mascot.

| | |
| --- | --- |
| ![Night desk](backgrounds/0-night-desk.webp) | ![Mascot](backgrounds/1-mascot.webp) |
| `0-night-desk` — the mascot at a laptop, screen-lit | `1-mascot` — portrait with an azure rim light |
| ![Azure haze](backgrounds/2-azure-haze.webp) | |
| `2-azure-haze` — quiet 8×8 block gradient | |

## Icons

`icons.theme` is set to `Yaru-magenta`, which matches the pink skin highlight. Change the line to any of the `Yaru*` sets Omarchy ships if you prefer another.

## Credits

The mascot and the "Doubao" name belong to ByteDance; this is an unofficial fan theme, not affiliated with or endorsed by ByteDance or Omarchy. The wallpapers are AI-generated from the CLI's own welcome art as a reference.

## License

MIT — see [LICENSE](LICENSE).
