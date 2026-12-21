# Custom Theme Studio

Personal **Google Antigravity** UI theme plugin pack (supports up to **32 themes** per plugin).

## Included Themes (2 / 32)

| Theme | ID | Mode | Wallpapers |
| :--- | :--- | :--- | :--- |
| **Cyberpunk Orbital** | `cyberpunk-orbital` | Dark | Home (`0.9`) & Chat (`0.3`) |
| **Meteor Sky** | `meteor-sky` | Light | Home (`0.9`) & Chat (`0.22`) |

## Install

### Windows (PowerShell)
```powershell
git clone https://github.com/1swei/antigravity-theme.git "$env:USERPROFILE\.gemini\config\plugins\custom-themes"
```

### macOS / Linux
```bash
git clone https://github.com/1swei/antigravity-theme.git ~/.gemini/config/plugins/custom-themes
```

Then open **Antigravity → Customizations → Themes** (or **Settings → Appearance → Preset**) and click **Apply**.

## Adding More Themes
1. Place wallpaper assets in `assets/` (`.webp` / `.png` / `.jpg` ≤ 4 MiB, or `.svg` ≤ 512 KiB).
2. Add `themes/<id>.json` following the existing JSON theme files.
3. Reload or open **Settings → Appearance → Preset** to apply.
