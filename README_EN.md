<div align="center">

[简体中文](README.md) · **English**

# Starboard (星舷)

**All-in-One Desktop Companion Terminal & In-Game Overlay for *Star Citizen***

[![Version](https://img.shields.io/badge/Version-270101.1.0%20NewYear-4cc2ff?style=flat-square)](https://github.com/CuteSharkBee/Starboard---StarCitizen-Toolbox-Release/releases/latest)
[![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011%20x64-0284c7?style=flat-square)](#installation--lossless-upgrade)
[![Safety](https://img.shields.io/badge/Game.log-Strict%20Read--Only-3dd68c?style=flat-square)](#security--privacy)
[![QQ Group](https://img.shields.io/badge/QQ%20Group-2152083287-8b7dff?style=flat-square)](#feedback--community)

[Official Website & Mirror](https://starboard.kawaiisaki.com) · [Latest GitHub Release](https://github.com/CuteSharkBee/Starboard---StarCitizen-Toolbox-Release/releases/latest) · [Report an Issue](https://github.com/CuteSharkBee/Starboard---StarCitizen-Toolbox-Release/issues)

</div>

> **Starboard**: In maritime and spacefaring tradition, the right-hand side of a vessel when facing forward is called *Starboard* (from Old English *stēorbord*). Under navigation light conventions, the starboard light is green, symbolizing clear passage and safe waters. May your flights be smooth and your quantum jumps safe. See you in the 'verse!

**Starboard** (**Ver. 270101.1.0 NewYear**) can run on a second monitor or float as a translucent, always-on-top overlay directly over your game. It reads your local `Game.log` in strict read-only mode and combines live location intel & an In-Transit Flight Dashboard, live telemetry & the **Starboard Bridge** LAN touch console, multi-channel isolation, Wikelo Emporium catalog, Executive Hangar & CZ/PAF/OLP timers with online sync, a Ship Loadout Workbench, Blueprint Fabricator Simulator, Mining Laser Solver, multi-stop/loop trade routing, contract enemy spawn pools & live mission tracking, pilot profiles, and flight journals in one streamlined desktop app.

---

## Feature Overview

| Module | Highlights |
|---|---|
| **Live Location & 8-Mode Overlay** | Real-time `Game.log` location panel & In-Transit Dashboard (with Pure Mode); LIVE / PTU isolation by account + channel; frameless overlay with **Normal / Bridge / Place / Trade / Route / Mining / Mission / Timers** modes, top-pinned ready alerts, category notification toggles & click-through lock |
| **Custom overlay** | In Settings → Overlay, save three layouts. Use Compact, Sidebar, Tiles or Free placement. In Free placement, move and resize widgets directly on your primary display. Press Esc to discard edits. Lock to let clicks pass through. High-resolution displays and many live widgets can increase GPU usage. |
| **Quick Access** | Enable in Settings → General. Press `Alt+Q` to switch between Control Center and Starboard without moving the main window. Combine the current panel with three instruments and ship controls. Swap sides, press `Ctrl+K` to search or `Esc` to return. Each module remembers the position, size and opacity of its pinned card. If opening Quick Access is slow, switch the renderer in Settings → General and restart Starboard. |
| **Click-through** | Enable separately under Settings → General. `Ctrl+Shift+L` toggles click-through while the overlay is visible. Both shortcuts can be changed. If they fail in game, try Game shortcut compatibility and check Last response. |
| **Live telemetry & Starboard Bridge** | The telemetry tab and LAN Bridge show a top-down ship hologram with real-time shield levels. The overlay uses compact shield bars and follows the app theme. Pair a phone or tablet via QR or PIN on a trusted network. On PCs with multiple network adapters, you can choose which address appears in the QR code or enter a local address manually. |
| **Wikelo Emporium & Activity Timers** | Complete 76-entry Wikelo exchange catalog with ship detail links; Pyro Executive Hangar 5-light cycle & 16 CZ / PAF / OLP keycard printer timers with dual-source Xyxyll / CZTimers sync & offset calibration. The hangar timer, hangar alerts and print alerts have separate switches. Alerts use Windows notifications when the overlay is hidden. |
| **Ship Loadout Workbench** | Swap weapons, missiles, components & flight blades; SCM / NAV power allocation console, flight & armor specs, `SB1:` share codes, diff shopping list & multi-stop buying routes |
| **Blueprint Fabricator Simulator** | Blueprint slots, minimum material quality floors, quantization tiers & stat modifier curves; batch material totals with direct links to ore spots & reward contracts |
| **Multi-Stop & Loop Trade** | Single-leg or 2–5 stop optimal / loop trade planning with demand-capped profits & partial sell tracking; 1-click push to Overlay Route mode; crew split calculator |
| **Mining Laser Solver** | Set quality per laser on the Prospector, Golem and MOLE. Try module and gadget combinations, check fracture curves and overload alerts, decode RS signatures, and compare deposits and refineries. |
| **Contracts & Live Missions** | 4-tab contract details, hostile ship/ground spawn pools & Ace Pilot odds, faction rep calculators; live active-mission sync in both the main window and Overlay Mission tab |
| **Ships, Components & Gear** | Ship card / list views with recursive default hardpoints; up to 4-way component comparison; multi-filter catalogs for FPS/ship weapons, missiles, attachments & armor |
| **Flight Journal & Profile** | PU-only tracking (auto-filters Arena Commander); 1-click **1200×900 PNG** Daily Flight Briefing (Daily Stamps & quotes); permanent **Orbital Seal** on Pilot Profile |
| **Onboard Entertainment System** | Independent borderless always-on-top mini-browser with auto-zoom, auto-hiding top bar, disabled conflicting hotkeys & cookie-preserving cache cleaner |

---

## Key Features

### 1. Live Location Tracking, Channel Isolation & 8-Mode Overlay
- **Mode bar**. Reorder and hide modes under Settings → Overlay. On narrow windows the bar becomes a dropdown by default. Turn off auto-collapse to scroll it horizontally with the mouse wheel.
- **Live Location Panel & In-Transit Dashboard**: Follows `Game.log` in real time to display armistice/monitored status, freight elevators, auto-load support, max container size, trade terminals, and local loot spawn spots upon arrival; automatically displays an In-Transit Dashboard between stops (current ship, session stats, active route, missions, and timers) with an optional Pure Mode.
- **LIVE / PTU Multi-Channel Isolation & Offline Pilot Memory**: Displays the active game channel (`LIVE`, `PTU`, `EPTU`, `HOTFIX`) in the title bar with 1-click switching. Flight journals, career stats, and blueprint progress are strictly isolated per **account + channel**, remembering the last logged-in pilot while offline without merging accounts.
- **Standalone Always-on-Top Overlay**: Hairline-border translucent window with opacity slider, click-through lock (leaving a clickable top-right *Unlock* pill), category notification toggles, system tray controls, and eight dedicated modes:
  - **Normal**: Session overview, pushed routes, active missions, and active timers with top-pinned ready alerts for keycards and Executive Hangar phases.
  - **Bridge** shows flight information and compact shield bars alongside quick controls. It follows the app theme and works without enabling LAN access.
  - **Place**: Local intel tabs (Place info, Shops, Trade, Supplies).
  - **Trade**: Recommends safe intra-system routes for your current or chosen ship with *From here* and *Auto-load only* filters; Buy → Sell two-stage guidance with demand-capped profits and automatic sell suggestions on ad-hoc purchases.
  - **Route**: Tracks multi-stop / loop trade routes and loadout shopping routes step-by-step across stops.
  - **Mining**: Keeps the RS radar signature decoder and ore reference table right on screen during flight.
  - **Mission**: Syncs active contract objectives in real time with collapsible enemy spawn pools and manual dismiss / clear-all controls.
  - **Timers**: Live Executive Hangar cycle and CZ / PAF / OLP keycard printer cooldowns with one-click restart and sync controls.

### 2. Ship Loadout Workbench
- The workbench uses hardpoints and pilot weapon assignments from LIVE 5.0.205.51942. When you open an older build, the editor keeps compatible parts and resets invalid selections. The saved build stays unchanged until you save it.
- Swap weapons, missiles, shields, power plants, coolers, quantum drives, radars, and flight blades (Stock / PHB Handling / TSB Speed); sync matching hardpoints in one click, save multiple local presets, and import/export via `SB1:` share codes.
- Built-in **Power Allocation Console** (SCM / NAV toggle) dynamically updating shield pips, weapon capacitor recharge & sustained DPS, mobility curves, cooling load, and approximate EM / IR signatures, alongside full flight specs, armor health / damage reduction / deflection / resistances, and vital hull part HP.
- **Diff Shopping List & Buying Routes**: Automatically diffs your custom build against stock (plus manual additions), plans shortest-distance or lowest-price multi-stop shopping routes, pushes them straight to the Overlay, and checks items off automatically as you purchase in-game.

### 3. Blueprint Fabricator Simulator & Blueprint Catalog
- Inspect blueprint slots, minimum material quality floors, quantization tiers, and stat modifier curves; tune material quality (0–1000) and batch counts to compute total BOM and jump directly to ore locations or blueprint reward contracts.
- Track blueprint crafting times, materials, and origins; ownership is saved per unique item class and isolated per account + channel.

### 4. Multi-Stop / Loop Trade & Mining Helper
- **Trade Route Planner**: Plans single-leg and 2–5 stop optimal or automatic loop runs tailored to your ship SCU and budget, with bilingual multi-word search, *This system only*, *Safe zones only*, and *Auto-load only* filters, plus a crew payout split calculator.
- **Mining Laser Solver** supports 13 S1 and S2 ship lasers. Enter the power bonus shown in game or import material qualities from the Fabricator Simulator for an estimate. On a MOLE, set each laser separately to see how it affects the fracture curve and minimum-power overload warnings.
- **Mining Reference**: Real-time RS signature decoder, location & rock-type ore distribution tables, and refinery yield / method comparisons.

### 5. Contracts, Reputation & Live Mission Tracker
- **4-Tab Contract Details** (*Overview / Enemy Spawns / Rules & Reqs / Calculator*): Cargo topology, rep and crimestat requirements, cooldown and sharing rules, solo/party rep rank-up calculator, and partial completion payout tables.
- **Enemy AI Spawn Pools**: Lists hostile ship pools (clickable into ship details), ground troop loadouts, wildlife spawns, and max AI skill levels with explicit odds for Ace Pilots, interdictions, and reinforcement waves.
- **Live Mission Tracking**: Tracks active in-game missions at the top of the Contracts page and in the Overlay *Mission* tab, with built-in anti-stuck safeguards and cleanup controls.

### 6. Ships, Components & Weapons/Armor Catalogs
- **Ships**: Card and list views sorted by Pledge USD, in-game aUEC, or cargo SCU, with hide-concept filter, armor & fuel specs, recursive default hardpoint trees, and official Loaner ships.
- **Ship Components**: Filter and sort by type, class, grade, and size with **side-by-side comparison of up to 4 components**.
- **Weapons & Gear**: Covers FPS weapons, ship weapons, missiles, attachments, and every armor slot.

### 7. Pilot Profile, Orbital Seal & Daily Flight Briefing
- Tracks Persistent Universe (PU) sessions only, automatically filtering out Arena Commander (AC).
- **Daily Flight Briefing**: Export or copy a **1200×900 PNG** daily poster featuring 1–3 dynamic *Daily Stamps*, multi-facet *Praise Quotes* (with a *Shuffle* toggle), and up to 6 highlight events.
- **Orbital Seal**: Awards a permanent playstyle title and profile summary on your Pilot Profile based on long-term flight history.

### 8. Onboard Entertainment System
> [!WARNING]
> Opening the Onboard Entertainment System spawns an independent WebView2 process with noticeable CPU/GPU usage; use as needed. Closing it frees all resources immediately.

- Frameless always-on-top mini-browser with free resizing, opacity control, and click-through lock.
- Auto-scales web content to window width, hides top controls on blur or click-through lock, and disables browser hotkeys to avoid conflicts with game bindings.
- Quick links for **Bilibili / YouTube / Ximalaya FM / Bing**; stores cache separately in `data/entertainment/` with a Settings tool to clear cache while preserving cookies/logins.

### 9. Built-In Localization & Customizable Appearance
- Ships with built-in English and community Chinese dictionaries ready offline, with 3 source modes (*Built-in / Community GitHub / CN Mirror*), automatic 6-hour update checks, and English / Chinese / Bilingual UI modes.
- Multiple dual-hue dark/light themes, custom RGB accents, acrylic blur and transparency controls, official Fankit or custom local backgrounds, and minimize-to-system-tray support.

---

## Security & Privacy

### Game integration
- Reads `Game.log` in read-only mode. Local game telemetry and the LAN Bridge are optional and disabled by default.
- **Never injects into game processes, never reads game memory, and never modifies or deletes any game files.**
- The LAN Bridge shares instrument data with paired devices. Use a trusted LAN. Manual controls require permission and use the official game interface.

### Local data and network access
- Starboard requires no cloud account and contains no ads or analytics.
- All preferences, blueprint progress, flight journals, and browser caches stay inside `data/` in your install folder, so you can back up or delete them anytime.
- Online features include UEX, Wiki data, dictionary and software updates, timer sources and network time. Avatar and profile lookups send your handle to RSI. Diagnostics check UEX, Wiki, GitHub and RSI on demand. The onboard browser connects to websites you visit.

---

## Installation & Lossless Upgrade

| Requirement | Details |
|---|---|
| Operating System | Windows 10 / Windows 11 (64-bit) |
| Runtime Dependencies | `.NET Framework 4.8` & `Microsoft Edge WebView2 Runtime` (auto-checked on launch with official Microsoft links) |
| Privileges | Installs under your user directory (**no administrator privileges required**) |

1. Download the latest `Starboard-Setup-*.exe` from the [Official Website](https://starboard.kawaiisaki.com) (with Cloudflare mirror) or [GitHub Releases](https://github.com/CuteSharkBee/Starboard---StarCitizen-Toolbox-Release/releases/latest).
2. Run the installer directly to install.
3. **Lossless Upgrade**: Running a newer installer automatically locates your existing folder, closes any running tray instance cleanly, and preserves your `data/` and `cache/` folders (settings, loadouts, blueprints, journals, and custom backgrounds).

> [!NOTE]
> Because the executable is not commercially code-signed and includes tamper protection, Windows Defender or some antivirus software may raise a false positive. Verify the download is from an official channel above and allow it if prompted.

---

## Data Sources

| Category | Source | Notes |
|---|---|---|
| Item stats, blueprints, contracts, rep, loot, mining & place names | *Star Citizen* client data | Authoritative reference; presence in client files does not guarantee live availability |
| Commodity prices, stock, shops & orbital distances | [UEX](https://uexcorp.space) community reports | Synced daily with manual refresh; for planning reference |
| Community Chinese Dictionary | Built-in baseline / [StarCitizenToolBox/LocalizationData](https://github.com/StarCitizenToolBox/LocalizationData) | Built-in, GitHub, and CN Mirror modes |
| Ship hardpoints and pilot-controlled weapons | Bundled LIVE 5.0.205.51942 data | The Wiki supplies missing hardpoint trees |
| Vehicle specs and imagery | Star Citizen Wiki API and public RSI profiles | Fetched on demand and cached locally |
| Personal stats & flight journals | Local `Game.log` | Derived locally during gameplay, not fetched from CIG servers |

---

## Feedback & Community

- **QQ Community Group**: `2152083287`
- **Bug Reports & Feature Requests**: [GitHub Issues](https://github.com/CuteSharkBee/Starboard---StarCitizen-Toolbox-Release/issues)
- **Source Access**: Published as closed-source binaries to deter unauthorized repackaging and resale. If you would like to collaborate on features or fixes, reach out in the community group.
- **Referral Code**: New to *Star Citizen*? Feel free to use [`STAR-FVQW-LV43`](https://robertsspaceindustries.com/enlist?referral=STAR-FVQW-LV43). Fly safe!

---

## License & Legal Notice

- Free for personal, non-commercial community use. **Commercial use, paid distribution, resale, and unauthorized modification or repackaging are strictly prohibited** (see [LICENSE](LICENSE)).
- Unofficial community-made fan tool; not affiliated with, sponsored by, or endorsed by Cloud Imperium Games or Roberts Space Industries. Star Citizen®, Squadron 42®, Roberts Space Industries®, and Cloud Imperium® are registered trademarks of Cloud Imperium Rights LLC.
- Community badges, manufacturer logos, and wallpapers are sourced from the official Star Citizen Fankit under the Fankit Agreement.
