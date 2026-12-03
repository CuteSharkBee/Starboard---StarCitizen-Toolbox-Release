[中文](README.md) | [English](README_EN.md)

# Starboard (星舷) · Community QQ Group: 2152083287

**Starboard**: In maritime and spacefaring tradition, the right-hand side of a vessel when facing forward is called *Starboard* (from Old English *stēorbord*). Under navigation light conventions, the starboard light is green—symbolizing clear passage and safe waters.  
May your flights be smooth and your quantum jumps safe. See you in the 'verse!

An all-in-one desktop companion terminal for *Star Citizen*. Current version: **Ver. 261203.1.7 BETA**.

Starboard can sit on a second monitor or float as a translucent always-on-top overlay directly over the game. It reads your local `Game.log` in strict read-only mode and brings live location intel, multi-channel isolation, trade route navigation, an onboard MFD browser, mining RS signal decoding, ship/component/weapon catalogs, contracts & reputation, blueprint tracking, pilot profile, and flight journals into one clean interface.

> Download Installer: [Latest GitHub Release](https://github.com/CuteSharkBee/Starboard---StarCitizen-Toolbox-Release/releases/latest)

---

## Key Features

### 1. Live Location Tracking, Multi-Channel Isolation & Multi-Mode Overlay
- Follows `Game.log` in real time and switches to the local intel panel as soon as you arrive at a station, landing zone, or outpost—showing armistice/monitored status, freight elevators, auto-load support, max container size, trade terminals, and local loot spawn spots.
- **LIVE / PTU Channel Isolation & 1-Click Switch**: Displays the active game channel (`LIVE`, `PTU`, `EPTU`, `HOTFIX`, etc.) in the title bar and lets you switch between installed channels with one click. Flight journals, career stats, and blueprint progress are strictly isolated per **account + channel**, so PTU sessions never pollute LIVE progress.
- Standalone frameless always-on-top overlay with opacity control, click-through lock (`Ctrl+Alt+L`, with a clickable top-right Unlock pill), toggle hotkey (`Ctrl+Alt+H`), and three dedicated modes:
  - **Normal**: Full local intel tabs (Place info, Shops, Trade, Supplies) plus live session kills, deaths, and net aUEC.
  - **Trade**: Automatically recommends safe intra-system routes for your current or selected ship with *From here*, *Auto-load only*, and *Show all* filters. Once selected, guides you through a 2-stage Buy → Sell workflow with dedicated arrival alerts, demand-capped profit estimates, multi-stop partial sell tracking, and death/wrong-cargo/quit safeguards. Buying cargo without an active route automatically pops up top sell destinations.
  - **Mining**: Keeps the RS radar signature decoder and ore reference table right on screen during flight.
- Optional overlay event popups for cargo sales, vehicle kills, incapacitation, death, and respawn.

### 2. Onboard Entertainment System (MFD Mini-Browser)
> ⚠ This feature has noticeable CPU/GPU overhead when open; use as needed. It consumes zero resources when closed.
- Independent frameless always-on-top WebView2 window that resizes freely to fit over a ship MFD, with opacity control and click-through lock.
- Web pages auto-scale smoothly with window width (plus manual zoom fine-tuning), browser hotkeys are disabled to prevent conflicts with game keybinds, and the top bar auto-hides whenever focus leaves the window or click-through is locked.
- Quick-launch buttons for **Bilibili / YouTube / Ximalaya FM / Bing Search**; cache is stored locally in `data/entertainment/` with a dedicated Settings tool to clear media cache while keeping cookies/logins intact.

### 3. Ships, Components, Weapons & Armor Catalogs
- **Ships**: Card and list views with Pledge USD / in-game aUEC / cargo SCU sorting, manufacturer & role filters, hide-concept toggle, fuel tanks, default hardpoints, and official Loaner ships.
- **Ship Components**: Filter and sort by type (Power Plant, Shield, Cooler, Quantum Drive, Radar), class (Military / Industrial / Civilian / Stealth / Competition), grade (A–D), and size (S1–S4), plus **side-by-side comparison of up to 4 components**.
- **Weapons & Gear**: Covers FPS weapons, ship weapons, missiles, attachments, and all armor slots with dynamic sub-filters and sorting.

### 4. Trade Route Planner, Mining Helper & Crew Split Calculator
- **Trade Routes**: Plans profitable runs for your ship/SCU/budget with multi-word place & commodity search, *This system only*, *Safe zones only*, and *Auto-load only* filters, plus 1-click push to the Trade Overlay. Includes a crew trade/hauling split calculator.
- **Mining Helper**: Real-time RS signature decoder, refinery yield bonuses & method comparisons, and ore/location distribution tables for ship, ROC/FPS, and salvage.

### 5. Contracts, Reputation, Blueprints, Pilot Profile & Journal
- **Contracts & Reputation**: Unpacked contract listings, payouts, and a dedicated Faction Reputation Requirements view; clickable contract links directly from blueprint origins.
- **Blueprints**: Crafting time, materials, and origin breakdown; manual ownership is stored by unique item class (`cls`) and isolated by account + channel.
- **Pilot Profile & Daily Briefing**: Tracks Persistent Universe (PU) sessions only (auto-filtering Arena Commander), with 1-click 1200×820 PNG Daily Flight Briefing export.

### 6. Built-in Localization & Customizable Themes
- Ships with official `Data.p4k` English keys and a compressed community Chinese dictionary ready offline, with 3 dictionary source modes (*Built-in / Community GitHub / CN Mirror*) and English / Chinese / Bilingual UI modes.
- Multiple dark/light themes, UI styles (Modern / Round / Sharp / Sci-Fi), custom RGB colors, card opacity & blur toggles, and official Fankit or custom local backgrounds.

---

## Security & Privacy

### Strictly Read-Only, Zero Risk
- Reads only your local `Game.log` in read-only mode.
- **Never injects into game processes, never reads game memory, and never modifies or deletes any game files.**
- **Contains no macros, scripts, automation, or TOS-violating features.**

### 100% Local, Zero Data Collection
- Runs entirely on your local machine with **no cloud account, no telemetry, no analytics, and no ads**.
- All settings, blueprint marks, journal caches, and overrides stay in `data/` inside your installation folder and can be backed up or deleted anytime.
- Outbound network requests are strictly limited to UEX trade data, community Chinese dictionary updates, public RSI citizen profiles, and Star Citizen Wiki vehicle images/commodity names.

---

## Installation & Lossless Upgrade

### Requirements
- Windows 10 / Windows 11 (64-bit)
- `.NET Framework 4.8` and `Microsoft Edge WebView2 Runtime` (auto-checked on launch with official Microsoft links if missing).

### Install / Upgrade
1. Download the latest `Starboard-Setup-*.exe` from [Releases](https://github.com/CuteSharkBee/Starboard---StarCitizen-Toolbox-Release/releases/latest).
2. Run the installer to install under your user directory (no administrator privileges required).
3. **Lossless Upgrade**: Running a newer installer automatically detects your existing folder, closes any running tray instance cleanly, and preserves your `data/` and `cache/` folders (settings, blueprints, journals, and custom backgrounds).

> Because the executable is unsigned and tamper-protected, Windows Defender or some antivirus software may show a false positive. Verify the download is from this official repository and allow it if prompted.

---

## Data Sources

- **Item stats, blueprints, contracts, reputation, loot, mining & place names**: Unpacked from Star Citizen's `Data.p4k` (build `4.10.201.48085`). Presence in client files does not guarantee live availability.
- **Prices, stock, shops & orbital distances**: Community-reported via [UEX](https://uexcorp.space), synced daily with manual refresh support.
- **Community Chinese Dictionary**: Built-in baseline with optional updates from [StarCitizenToolBox/LocalizationData](https://github.com/StarCitizenToolBox/LocalizationData) or CN mirrors.
- **Vehicle images & fallback commodity names**: Public Star Citizen Wiki API.
- **Personal stats & journals**: Derived locally from `Game.log` during play.

---

## Feedback & Community

- QQ Group: `2152083287`
- Bug reports & feature requests: [GitHub Issues](https://github.com/CuteSharkBee/Starboard---StarCitizen-Toolbox-Release/issues)
- New to *Star Citizen*? Feel free to use referral code [`STAR-FVQW-LV43`](https://robertsspaceindustries.com/enlist?referral=STAR-FVQW-LV43).

---

## License & Legal Notice

- Free for community use. **Commercial use, paid distribution, resale, and unauthorized modification or repackaging are strictly prohibited** (see [LICENSE](LICENSE)).
- Unofficial community-made fan project; not affiliated with, sponsored by, or endorsed by Cloud Imperium Games or Roberts Space Industries. Star Citizen®, Squadron 42®, Roberts Space Industries®, and Cloud Imperium® are registered trademarks of Cloud Imperium Rights LLC.
- Community badges, manufacturer logos, and wallpapers are sourced from the official Star Citizen Fankit under the Fankit Agreement.
