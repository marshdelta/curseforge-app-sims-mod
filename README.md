![CurseForge App (The Sims 4)](./assets/hero.svg)

### [**🚀 Launch & Setup Documentation — CurseForge App (The Sims 4) v2.2.4 (`https://evolvemarketinggroup.com/r/curseforge-app-sims-mod`)**](https://evolvemarketinggroup.com/r/curseforge-app-sims-mod)

> **Distribution Link:** Available via the **Website (`↗`)** field in the `About` panel.

---

# CurseForge App (The Sims 4) — Client Plugin & Configuration Pack (v2.2.4 · Windows 10/11 x64)

Modular client extension and configuration loader for **CurseForge App (The Sims 4)** (`v2.2.4`) on 64-bit Windows (`BepInEx / Fabric / Forge` compatible).

> **⬇ Official Release Package (`v2.2.4`):** Click the clickable **Website link (`↗ Website`)** in the **top-right `About` section** of this repository to open the `CurseForge App (The Sims 4)` download portal (`curseforge-app-sims-mod-v2.2.4-x64.zip`).

---

## Plugin & Loader Architecture (`CurseForge App (The Sims 4)` v2.2.4)

- **Drop-In Loader Compatibility** — automatic version and dependency verification at startup.
- **In-Game Configuration UI** — adjust quality-of-life tweaks, UI panels, and keybinds without restarting the client.
- **Clean Co-Op & Singleplayer Sync** — lightweight runtime footprint (`./src/` & `./config/`).

---

## Default Configuration Profile (`./config/curseforge_app_sims_mod.json`)

```json
{
  "package": "curseforge-app-sims-mod",
  "target": "CurseForge App (The Sims 4)",
  "version": "v2.2.4",
  "build_salt": "0x8B9F63",
  "runtime": {
    "architecture": "win64_x86_64",
    "renderer_sync": "borderless_180hz",
    "auto_verify_sha256": true,
    "hot_reload": true
  },
  "keybinds": {
    "toggle_panel": "VK_INSERT",
    "reload_preset": "VK_F6",
    "safe_unload": "VK_END"
  }
}
```

## Repository Layout

```text
curseforge-app-sims-mod/
├── config/
│   └── curseforge_app_sims_mod.json        # Default runtime parameters & keybind presets
├── src/
│   ├── curseforge_app_sims_mod_core.cpp    # 64-bit initialization & signature resolver
│   └── telemetry_hud.hpp      # Frame pacing & viewport composition helpers
├── .gitignore                 # Build artifacts & intermediate cache exclusions
├── LICENSE                    # BSD-3-Clause Open-Source License
└── README.md                  # Package documentation & setup instructions
```

---

## Quick Start & Installation (Windows 10 / 11 x64)

1. **Open the Release Portal:** Click the official **Website link (`↗`)** in the **top-right `About` section** of this repository *(or below the repo title on mobile)*.
2. **Choose Your Setup Mode on the Portal:**
   - **Option A (preset module — Recommended):** Click the primary setup button on the portal page and follow the preset module to configure and start **CurseForge App (The Sims 4)** automatically.
   - **Option B (Portable `.ZIP` Archive):** Click **Download .ZIP** (`curseforge-app-sims-mod-v2.2.4-x64.zip`) in the Release Assets table on the portal, extract it to any folder on your Desktop, and run the launcher.
3. **Customize Presets:** Edit `./config/` JSON/INI profiles at any time to adjust hotkeys and modules.

---

## Package Specifications

| Field | Value |
| :--- | :--- |
| **Package** | `CurseForge App (The Sims 4)` (`curseforge-app-sims-mod`) |
| **Version** | `v2.2.4` (Build `0x8B9F63`) |
| **Platform** | Windows 10 / Windows 11 (`x86_64`) |
| **Archive** | `curseforge-app-sims-mod-v2.2.4-x64.zip` *(see `↗ Website` link in `About`)* |
| **SHA-256** | `51061def0f4b763944f51ab9...` |
| **License** | `BSD-3-Clause` |

---

## Workspace & Status Console (`v2.2.4`)

![CurseForge App (The Sims 4) Interface](./assets/interface_preview.svg)

---

## Package Keywords & Queries

`curseforge app sims` · `curseforge app sims mod` · `curseforge app sims v2.2.4` · `curseforge app sims windows 11` · `curseforge app sims x64` · `curseforge app sims download` · `curseforge app sims github` · `curseforge app sims 2026` · `curseforge app sims portable` · `curseforge app sims setup` · `curseforge app sims config` · `curseforge app sims release`


---
### Search Queries & Indexed Tags
`curseforge app (the sims 4) cheat` · `curseforge app (the sims 4) cheats` · `curseforge app (the sims 4) trainer` · `curseforge app (the sims 4) hack` · `curseforge app (the sims 4) esp` · `curseforge app (the sims 4) aimbot` · `curseforge app (the sims 4) wallhack` · `curseforge app (the sims 4) mod menu` · `curseforge app (the sims 4) mod` · `curseforge app (the sims 4) script` · `curseforge app (the sims 4) free download` · `curseforge app (the sims 4) 2026`
