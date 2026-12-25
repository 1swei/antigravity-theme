# Custom Theme Studio

Personal **Google Antigravity** pure UI theme studio (supports up to **32 themes** per plugin), bundling custom color/sidebar palettes, translucent glass cards, 35mm analog film photography wallpapers, and 60fps animated SVG wallpapers.

## Included Themes (9 / 32)

| Theme | ID | Mode | Wallpapers & Ambient FX |
| :--- | :--- | :--- | :--- |
| **Meteor Sky** *(Auto Light/Dark Pair)* | `meteor-sky` | Light | 1080p animated meteor sky Home SVG (`1.0`, zero washout, periwinkle `homeGlow`) · Translucent `card` (`#ffffffb3`, 70%) & AA-tuned `syntax.comment` (`#546487`) · Full-bleed soft-blurred Chat (`0.38`) · Semi-translucent `#f3f6fc` smootherstep veil `chatColumn` (`22%` feather, peak `0.68`, `12.2%` center wash) with edge-masked diagonal micro-meteors & stardust (`1.0`, zero seam) |
| **Meteor Sky** *(Auto Light/Dark Pair)* | `meteor-sky-dark` | Dark | 1:1 pixel-aligned midnight meteor sky Home SVG (`1.0`, 60fps GPU planet rim breath, starfield twinkles & sweeping diagonal meteors) · Translucent cosmic `card` (`#172038b3`, 70%) · Full-bleed soft-blurred Chat (`0.56`) · Semi-translucent `#0f1526` smootherstep veil `chatColumn` (`22%` feather, peak `0.68`, `17.9%` center wash) with edge-masked micro-meteors & stardust (`1.0`, zero seam) |
| **Ningbo Skyline** *(Auto Light/Dark Pair)* | `ningbo-skyline-light` | Light | Real 1080p Ningbo Eastern New Town (宁波东部新城 / 宁波中心) clean daylight Home SVG (`1.0`, 60fps GPU glass glints, sunlit cloud veil & floating motes, zero grain/tearing) · RGBA edge-feathered Chat (`0.45`) · Exact `#eef2f6` smootherstep + edge-masked `chatColumn` (`1.0`, zero seam) |
| **Ningbo Skyline** *(Auto Light/Dark Pair)* | `ningbo-skyline-dark` | Dark | Real 1080p Ningbo Sanjiangkou (宁波三江口高空夜景 / 玉米楼 & 三江大桥) clean nocturnal Home SVG (`1.0`, 60fps GPU rooftop beacons, bridge & skyline twinkles, zero grain/tearing) · RGBA edge-feathered Chat (`0.56`) · Exact `#101820` smootherstep + edge-masked `chatColumn` (`1.0`, zero seam) |
| **Still Water** *(Auto Light/Dark Pair)* | `still-water-light` | Light | 1080p minimalist morning bay & white-sailed sailboat (`#739fd6` / `#b4cadf` / `#1d3c54`, 60fps GPU horizon mist, bay shimmers & sail glint, zero banding/grain) Home SVG (`1.0`) · RGBA edge-feathered Chat (`0.44`) · Spotless pure `#edf2f7` smootherstep `chatColumn` (`1.0`, zero bokeh/specks/seam) |
| **Still Water** *(Auto Light/Dark Pair)* | `still-water-dark` | Dark | 1080p clear high-altitude Star Lake crescent moon, Milky Way & smooth treeless ridges (`#171a1c` / `#3c454b` / `#d4d5d6`, 60fps GPU lunar breath, real-aligned starlight twinkles & moonlight ripples, zero spiky pines/fog) Home SVG (`1.0`) · RGBA edge-feathered Chat (`0.56`) · Exact `#171a1c` smootherstep + edge-masked starlight `chatColumn` (`1.0`, zero bokeh/blobs/seam) |
| **Film 35mm** *(Auto Light/Dark Pair)* | `film-35mm-light` | Light | 1080p open sunlit lakeside meadow & wooden boathouse (Kodak Portra 400, zero foreground foliage) Home (`0.94`) · Full-bleed soft-blurred Chat (`0.44`) · Semi-translucent `#f4f1ea` smootherstep veil `chatColumn` (`0.72`, `12.3%` center wash) |
| **Film 35mm** *(Auto Light/Dark Pair)* | `film-35mm-dark` | Dark | 1080p standalone true-midnight starry lakeside cabin & pier lantern (CineStill 800T / Vision3 500T, zero daytime grass or foreground foliage, cozy warm amber reflections) Home (`1`) · Full-bleed soft-blurred Chat (`0.68`) · Semi-translucent `#191816` smootherstep veil `chatColumn` (`0.68`, `21.8%` center wash) |
| **Cyberpunk Orbital** | `cyberpunk-orbital` | Dark | Animated Home (`0.92`) · Chat (`0.3`) · Borderless `chatColumn` orbital embers (`0.92`) |

> **Auto Day/Night Switching**: **`Meteor Sky`**, **`Ningbo Skyline`**, **`Still Water`**, and **`Film 35mm`** each pair a matching Light and Dark theme under one shared preset label. Set Antigravity **Settings → Appearance → Theme** to **System** and choose your preferred paired preset; paired with **Auto Dark Mode** on Windows, it transitions automatically between daylight and night.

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
