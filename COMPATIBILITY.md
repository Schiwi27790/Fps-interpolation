# GameZ — Device & Processor Compatibility (v1.0.1)

## Minimum Requirements

- **Android 10 or higher (64-bit `arm64-v8a`)** · **Hardware Vulkan 1.1+ GPU** · **Zero Root needed**
- **Android 11–17 activation:** Built-in Wireless Debugging, Shizuku, or PC ADB.
- **Android 10 activation:** One-tap Shizuku detection, copyable 1-line PC USB ADB command, or optional Root if present.
- **APK packaging:** Universal release APK (`arm64-v8a` + `armeabi-v7a`). Frame Generation requires 64-bit hardware with Vulkan 1.1+ compute support.

## Automatic Hardware Verification & 3-Tier Verdict

On first launch, GameZ benchmarks your device's real-world graphics performance and displays an upfront **3-tier Compatibility Verdict**:

- **Guaranteed · Verified Working** — Proven hardware path with full frame-generation support.
- **Driver Check** — Emerging or variable driver path; GameZ runs conservatively and checks driver behavior before pushing higher multipliers.
- **Not Working · Unsupported** — Incompatible chip or insufficient hardware compute budget (32-bit-only `armeabi-v7a`, legacy PowerVR Rogue GPUs, software Vulkan renderers, `< Vulkan 1.1`, or Android 9-). This guard is strictly enforced and cannot be bypassed or spoofed.

GameZ also displays clear in-app **Frame-Gen blocker diagnostics** whenever a competing OEM gaming overlay, invalid capture state, thermal/display constraint, or unsupported GPU prevents frame generation from running.

Behind the scenes, GameZ automatically selects the fastest safe engine tier:

1. **Flagship** — Full performance mode with `2×`, `3×`, and Custom multipliers (up to 240 Hz, panel-dependent), plus `50%–100%` Flow Scale headroom.
2. **Upper-Mid** — Balanced mode with automatic `AUTO` Flow Scale tuning (with `35%` cap on Vulkan 1.1 compatibility paths and `1.5K` `3.1M` px fallback on **POCO X6 Pro** / **Redmi Turbo 3**).
3. **Economy Mode (`20%–35%` Flow Scale, sealed `2×` cap)** — Lightweight Vulkan 1.1 frame generation tuned for mid-range and budget GPUs targeting smooth `30 → 60` (`2×`) gameplay. Low-end devices are **strictly capped at `2×`** (cannot be spoofed or bypassed) to keep frame pacing stable and avoid overload drops.
4. **Lightweight Performance Mode** — Clean fallback for unsupported GPUs with an honest notice and zero added lag; unlocks **Deep Booster, Spatial Sharpness + HDR Vibrance, Refresh-Rate Lock, Metrics HUD, Tactical Crosshair, Focus Shield, and Private Game Vault**.

## Fully Supported & Recommended

### Snapdragon (Adreno 7xx / 8xx)
- e.g., Snapdragon 7+ Gen 2 / 7 Gen 3 / 7+ Gen 3, 8 Gen 1 / 2 / 3, 8s Gen 3 / 4, 8 Elite series (including Adreno 840)

### MediaTek Dimensity (8000 & 9000 Series)
- Modern Mali / Immortalis GPUs (e.g., Dimensity 8100, 8200, 8300, 8400, **8500-Ultra / POCO X8 Pro (`Mali-G720 MC8`)**, 9000, 9200, 9300, 9400, **9500s / `Mali-G925-Immortalis`**)

### Samsung Exynos (Xclipse GPU)
- Newer Exynos chips including **dedicated Samsung Galaxy A56 (`Exynos 1580` / `Xclipse 540`)** and **Galaxy A55 (`Exynos 1480` / `Xclipse 530`)** tuning, plus Exynos 2200 and 2400+

## Mid-Range & Economy Mode (Sealed `2×` Cap on Low-End)

- Supported mid-range and budget GPUs — including **Adreno 710, Adreno 702, Adreno 619, Adreno 610, Mali-G57 / G68 / G77 / G78 / G610 / G615**, benchmark-verified modern **Imagination B-Series (`BXM-8-256` on Dimensity 7020 / 7025)**, and chips such as **Snapdragon 4s Gen 2 / 680 / 685 / 695 / 720G / 778G / 865 / 870 / 888**, **Exynos 1280**, **Dimensity 700 / 6080 / 6100+ / 6300 / 7050 / 7200 / 7300**, **Helio G85 / G99 / G99 Ultra / G100 / G200** (including **Infinix Hot 60 Pro / XOS 15 144 Hz**), **iQOO Neo 7 (Mali-G610 MC6)**, **Vivo Y28s**, **Redmi 13C**, **Tecno Spark 20 Pro+**, **Galaxy M33**, **Galaxy A03**, **OPPO A5x**, **OnePlus Nord**, **Realme 9 SE**, **Nothing Phone 1**, **Xiaomi Pad 7**, and **Google Tensor** — automatically switch into Economy Mode when needed.
- **Recommended settings:** leave **Flow Scale on `AUTO`** (or `20%–35%` Economy Mode), `2×` multiplier (`30 → 60` on 60 Hz panels), and `0%` Sharpness.

## Recommended Setup for Best Thermals & Smoothness

- **Turn OFF your phone's built-in gaming overlay:** Disable **Game Turbo** (POCO / Xiaomi / Redmi), **Game Booster** (Samsung), **Games Toolkit** (OnePlus / realme / OPPO), **Ultra Game Mode** (vivo / iQOO), **Moto Gametime** (Motorola), **Game Genie** (ASUS), **XArena / Game Mode** (Infinix / Tecno), built-in FPS counters, chat bubbles, and other floating boosters before playing. Competing overlays fight GameZ while it generates frames and can cause stutter, flicker, or FPS drops.
- **Use a phone cooler during Frame Generation:** Higher FPS (`2×` / `3×`) drives extra GPU and display throughput, which naturally increases battery drain and heat. Pairing GameZ with an active phone cooler prevents thermal throttling, protects battery health, and holds boosted FPS steady.
- **Keep Flow Scale on `AUTO`:** GameZ automatically eases Flow Scale down when your phone warms up and steps back up once temperatures cool.

## Not Supported for Frame Generation

- 32-bit-only (`armeabi-v7a`) devices
- Legacy PowerVR Rogue GPUs (e.g., PowerVR Rogue GE8320, GE8322, GM9446)
- Software / CPU Vulkan renderers
- Devices lacking **Vulkan 1.1+** hardware graphics drivers
- Android 9 (API 28) or older

---

If your phone is Android 10+ (64-bit `arm64-v8a` with Vulkan 1.1+), GameZ will automatically verify your hardware and pick the fastest safe mode on first launch.
