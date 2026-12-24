<div align="center">

<img src="assets/logo.svg" alt="Event Horizon Theme emblem" width="84" height="84" />

# Event Horizon Theme

**A photorealistic dark-night theme plugin for Google Antigravity featuring 4K-supersampled, Full HD (`1920×1080`) raymarched gravitational-lensing black hole wallpapers.**

[![Version](https://img.shields.io/badge/version-1.0.0-e5b976.svg)](plugin.json)
[![License: MIT](https://img.shields.io/badge/license-MIT-8ec8e2.svg)](LICENSE)
[![Resolution](https://img.shields.io/badge/wallpapers-1920%C3%971080%20Animated%20WebP-1c6354.svg)](#assets)
[![Contrast: WCAG AA](https://img.shields.io/badge/contrast-WCAG%20AA%2049%2F49-1c6354.svg)](#palette--contrast)

</div>

---

## Previews

### Home
![Event Horizon Home preview](docs/preview-home.png)

### Chat
![Event Horizon Chat preview](docs/preview-chat.png)

---

## Highlights

- **Cinema-grade Schwarzschild raymarching**: Rendered via WebGL2 GLSL at 4K (`3840×2160`) and Lanczos-downsampled to Full HD (`1920×1080`), with multi-pass HDR optical bloom and ACES filmic tone mapping.
- **Temporal-locked deep space**: Static obsidian void (`#07080C`) and background stars stay pixel-locked across frames so lossless-opened animated WebP deltas pour maximum quality into the accretion disk, lensing arches, photon ring, Doppler flare, and distant supernovae — staying strictly under Antigravity's `4 MiB` per-asset limit.
- **Dedicated Chat framing & feathered veil**: A gently tilted galactic plane fills the left and right margins outside conversations while a zero-filter, zero-mask SVG reading column (`chatColumn`) keeps prose and syntax-highlighted code razor-sharp.
- **Seamless infinite loops**: Both `Home` and `Chat` run at `13.33 fps` (`56` frames, `4.2 s` cycle) with byte-exact rendered loop endpoints.

---

## Install

### Antigravity CLI (One Command)

```bash
agy plugin install https://github.com/Madgod-xyz/event-horizon-antigravity-theme
```

### Manual Clone (App & IDE)

**macOS / Linux**

```bash
git clone https://github.com/Madgod-xyz/event-horizon-antigravity-theme.git ~/.gemini/config/plugins/event-horizon-theme
```

**Windows (PowerShell)**

```powershell
git clone https://github.com/Madgod-xyz/event-horizon-antigravity-theme.git "$env:USERPROFILE\.gemini\config\plugins\event-horizon-theme"
```

### Activate

1. Open Antigravity → **Plugins → Installed → Event Horizon Theme**.
2. Under **Themes**, click **Apply** on **Event Horizon**.
3. Switch themes or revert to `Default` anytime under **Settings → Appearance → Preset**.

---

## Assets

| File | Surface | Resolution | Frames / Rate | Loop | Size |
| :--- | :--- | :---: | :---: | :---: | :---: |
| `assets/event-horizon-home.webp` | Home | `1920×1080` | `56` @ `13.33 fps` | `4.2 s` (seam MAE `0.194/255`) | `3.87 MiB` |
| `assets/event-horizon-chat.webp` | Chat | `1920×1080` | `56` @ `13.33 fps` | `4.2 s` (seam MAE `0.223/255`) | `3.92 MiB` |
| `assets/event-horizon-column.svg` | Chat reading column | Vector | CSS animated | `prefers-reduced-motion` | `2.5 KB` |
| `assets/logo.svg` | Plugin emblem | `128×128` | Static | — | `1.8 KB` |

---

## Palette & Contrast

| Token | Hex | Role |
| :--- | :---: | :--- |
| `background` | `#07080C` | Obsidian cosmic edge match |
| `card` | `#0D111A` | Composer & prompt cards |
| `foreground` | `#E8ECF2` | Body text |
| `primary` | `#E5B976` | Accretion champagne gold |
| `codeForeground` | `#8EC8E2` | Glacial starlight blue |
| `cardBorder` | `#E5B97680` | `3.39:1` border contrast on `card` |

All **49/49** WCAG AA text, accent, and Prism syntax token checks pass `>= 4.5:1` against both `background` and `card` (lowest: `syntax.comment` on `card` at `6.15:1`).

---

## License

MIT — see [LICENSE](LICENSE).
