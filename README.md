# Wisteria Nova Studio (V3) & Patch Inspector

**A visual theme architect, interactive live desktop compositor, and transactional deployment suite for KDE Plasma 6.5+ (`Darkly` v2.2 C++ / KDecoration3), GTK 2 / 3 / 4 & Libadwaita, and Firefox CSD.**

Wisteria Nova unifies your entire Linux desktop chrome under one live preview stage and one deterministic configuration pipeline. Instead of hand-editing `darklyrc`, Plasma `.colors`, GTK stylesheets, and Firefox `userChrome.css` across scattered tools, you can design, test against real wallpapers and WCAG contrast checks, and deploy with automatic backups and rollback protection.

> **Supported Target Distributions:** KDE Plasma 6.5+ on **Fedora KDE (`dnf`)** and **Debian / Ubuntu / Kubuntu / KDE neon / Linux Mint / Pop!_OS (`apt-get`)**. Generated shell installers and the optional localhost bridge enforce `/etc/os-release` checks before writing config files.

<!--
[Screenshot Slot: Replace with a capture of the Live Decoration & GTK Compositor windows side-by-side]
![Wisteria Nova Studio V3 Live Compositor](path/to/compositor-screenshot.png)
-->

---

## Core Architecture

This repository ships two coordinated layers:

1. **Wisteria Nova Studio V3 (`studio/` -> `dist-studio/WISTERIA-NOVA-STUDIO.html`)**
   Compiles via Vite + `vite-plugin-singlefile` into a **single, readable, offline-capable HTML workbench** with 4 dedicated workspaces (`Decoration`, `GTK Theme`, `Apply & Verify`, and `Guide`).
2. **Wisteria Nova Patch Inspector (`src/`)**
   A React workbench (`Sync & Drift`, `Live HTML Audit`, `Patch Scripts`, `Patched Studio`, `Studio V3`) for auditing compiled single-file Studio HTML builds (18 static and offscreen DOM/SVG checks), importing `wn-verify-bundle.json` / `darklyrc` / `engine.json` / GTK / KWin snapshots, and downloading ready-to-run Studio HTML files.

---

## What It Does

### 1. Interactive Live Compositor Windows

Both the **Decoration** and **GTK Theme** workspaces are built around interactive multi-window desktop stages rather than static previews:

* **Decoration Compositor (`Konsole` & `Dolphin`):**
  * **Real window interactions:** Drag windows by their titlebars, resize from the bottom-right corner grip, double-click titlebars to maximize/restore, and minimize/close/restore via titlebar buttons or the bottom taskbar chips.
  * **Live button state rendering:** Every titlebar button reacts live to pointer **Rest**, **Hover**, **Pressed**, and **Inactive/Backdrop** states using shared vector geometry and WCAG auto-contrast ink selection.
  * **Active vs. Inactive inspection:** Click **Swap Focus** to toggle focus between Konsole and Dolphin and immediately compare active vs. unfocused titlebar surfaces, text, borders, and opacity rules.
  * **Wallpaper & Blur Sandbox:** Switch between 5 built-in backdrops (*Midnight Slate*, *Violet Nebula*, *Warm Dusk*, *Light Desktop* contrast check, *Calibration Grid*) or drop/upload any custom wallpaper image to test frosted titlebar and Dolphin translucency.
  * **Simulator & Plasma Metric Calibration (`⚙ Simulator`):** Zoom button previews (`18-96px`), adjust button spacing (`0-18px`), choose gallery state rows (`Rest`, `Hover`, `Rest+Hover`, `All 3`), filter to Darkly-native options, or calibrate `smallSpacing`, `gridUnit`, and `fontHeight` so simulated pixel corner radii and titlebar heights match your Plasma DPI.
* **GTK Compositor (`Files (GTK 4 · Libadwaita)` & `Brave (GTK 3)`):**
  * Side-by-side interactive CSD windows on the same wallpaper stage.
  * Inside **Files**, the navigation sidebar (`Recent`, `Starred`, `Home`, `Documents`), segmented tabs (`Files`, `Folders`, `Trash`), switches, and checkbox are interactive controls styled live by your GTK CSS settings.
  * **Brave** previews GTK3 CSD tab pills, toolbar, bookmarks bar, and New Tab styling.
* **Comparison & Inspection:**
  * **Focus Mode (`F`):** Hides surrounding galleries to focus strictly on the live compositor stage.
  * **Before / After & Diff:** Hold **Before** in the header to temporarily preview your pinned baseline, or open **Diff** to inspect a table of every changed key.

### 2. Window Decorations & Wisteria Nova v2.2 C++ Engine (`Darkly`)

Built on top of the KDE Plasma 6 **Darkly** KDecoration3 C++ plugin (`org.kde.darkly`), with automatic **Plasma 6.5 vs. 6.6+** capability disclosure (flagging 6.6-only options such as `RoundedCorners`, `OutlineEnabled`, and `ExcludeFromCapture` when Plasma 6.5 is selected):

* **10 × 10 × 10 × 5 Button Engine Matrix:**
  * **10 Chassis containers:** *Darkly Classic*, *Prism*, *Orb*, *Ghost Square*, *Solid Tile*, *Diamond*, *Bevel*, *Aperture*, *Keycap*, *Triad*.
  * **10 Glyph sets:** *Chevron*, *Bracket*, *Classic*, *Pulse*, *Helix*, *Flux*, *Vector*, *Cascade*, *Echelon*, *Axiom* (`minimize`, `maximize`, `restore`, `keepabove`, `keepbelow`).
  * **10 Close button variants:** *Standard*, *Severed*, *Blade*, *Weave*, *Fracture*, *Singularity*, *Neon Bloom X*, *Reactor X*, *Power Core*, *Tactical Cage*, plus an independent **Close Hover Colour**, **Circle Around Close** (`OutlineCloseButton`), **Glyph Weight** (`1.00-3.00`), and **Hover Glow** (`0-100%`).
  * **5 All-Desktops Pin variants:** *Kinetic Pin*, *Hypercube Node*, *Holo Deck*, *Nexus Diamonds*, *Nova Eclipse*.
  * **Six-State Interaction Matrix:** Simultaneous preview across `Active / Inactive` × `Rest / Hover / Pressed`.
* **Frame, Titlebar & Glass Controls:**
  * `CornerRadius` (`1-8×`), `BorderSize`, `RoundedCorners` (6.6+), `OutlineEnabled` (6.6+), `DrawBorderOnMaximizedWindows`, `ButtonSize`, `TitleAlignment`, `FloatingTitlebar` (inset pill header), `HideTitleBar`, `DrawBackgroundGradient`, `DrawHighlight`, `DrawTitleBarSeparator` (v2.2 fix supporting non-floating titlebars), `BlurTransparentTitleBar`, `ToolBarOpacity` (`0-100%`), `OpaqueInactiveWindows`, and `MatchInactiveTitleBar`.
* **Darkly `[Style]` App Surfaces:**
  * Independent opacity (`0-100%`) for `DolphinSidebarOpacity`, `DolphinViewOpacity`, `MenuBarOpacity`, `MenuOpacity` (popup menus), and `TabBarOpacity`, plus `UnifiedTabBarKonsole` and `SunkenEffect`.
* **Shadows, Animations & Window Exceptions:**
  * `ShadowSize`, `ShadowStrength` (`25-255`), `ShadowColor`, `AnimationsEnabled` + `AnimationsDuration` (`0-500ms`), and a **Window Exceptions** editor supporting up to 16 `[Windeco Exception N]` regex rules (matching Window Class or Title to override borders, hide titlebars, or force opaque backgrounds).

### 3. Color System, Presets & Accessibility

* **7 Decoration Palette Tokens** (`surface`, `frame`, `inactive`, `view`, `accent`, `text`, `textIn`) + **10 built-in presets** (*Wisteria*, *Amethyst Deep*, *Cyan Drift*, *Ember Slate*, *Jade Circuit*, *Solar Ash*, *Rose Quartz*, *Cobalt Nova*, *Wisteria Noir*, *Rose Bloom*) and custom preset saving (`presets.json`).
* **Live WCAG Contrast Meters:** Continuously monitors contrast ratios for `Active`, `Inactive`, and `View` surfaces directly in the sidebar.
* **Plasma `.colors` Importer & `Follow Plasma Scheme`:** Load or paste any KDE `~/.local/share/color-schemes/*.colors` file to match your existing Plasma palette without overwriting it.
* **Studio Chrome Toggle:** Switch the Studio UI between **Obsidian Dark** and **Daylight Slate** without affecting your theme preview colors.

### 4. GTK 2 / 3 / 4, Libadwaita & Firefox CSD Packager

* **Linked or Independent Mode (`Separate GTK Style`):** Inherit your KDE decoration palette and button geometry automatically, or decouple GTK completely with its own 8 palette tokens, chassis, glyphs, close style, pin style, weight, glow, and close hover color.
* **Complete GTK Theme Output:** Generates `index.theme`, `gtk-2.0/gtkrc`, `gtk-3.0/gtk.css`, and `gtk-4.0/gtk.css` (+ `gtk-dark.css`) with a toggle between **26 external SVG assets** (`assets/*.svg`) or **Inline SVG data URIs**.
* **GTK Layout & Visual Rules:** Headerbar height (`32-56px`), button size (`18-34px`), button spacing, corner radius (`0-18px`), CSD box-shadow (`0-48px`), 4 layouts (`right`, `right-close`, `left`, `close-only`), optional `icon:` prefix, and 7 visual rules (*Accent Widgets*, *Rounded Cards*, *Tinted Sidebar*, *Headerbar Gradient*, *Headerbar Highlight*, *Accent Separator* with dedicated hex picker, and *Title Text Shadow*).
* **Safe Activation & Packaging:** Targets `~/.themes`, `~/.local/share/themes`, or a sanitized custom path; optionally configures `gtk-3.0/settings.ini` + `gsettings` and symlinks `~/.config/gtk-4.0` (creating timestamped backups first); exports as `.tar`, `.zip`, or `install-gtk-theme.sh`.
* **Firefox CSD Bundle (`Download Firefox Bundle (.zip)`):** Exports a 19-file package (`chrome/userChrome.css`, `chrome/userContent.css`, 15 crisp vector icons in `chrome/svg/`, `user.js`, and `README.md` following the `darkly-firefox` structure) styled to match KDE and Brave: bright active tab text, hover-revealed filled geometric `×` close buttons on compact inactive tabs, themed bookmarks bar, rounded tab pills, and matched tooltips.

### 5. Interactive Architecture Guide & 97-Setting Registry

* **Clickable Anatomy Diagrams:**
  * **KDE Darkly (`S1-S7`):** Interactive callouts on Dolphin & Konsole for Menubar opacity, Sidebar opacity, View opacity, TabBar opacity, Sunken frames, Context menus, and Unified Konsole tabs, paired with live sliders/toggles and **Jump to Control**.
  * **GTK 3 & 4 (`G1-G7`):** Interactive callouts on GTK4 Files & Brave CSD for Accent widgets, Headerbar separator, Gradient, Highlight rim, Tinted sidebar, Rounded cards, and Title text shadow.
* **97-Setting Single-Source Registry & `Ctrl+K` Command Palette:** Every control is indexed with its ownership badge (`DARKLY`, `WN ENGINE`, `GTK PACK`, `PREVIEW ONLY`) and exact target key (`darklyrc`, `.colors`, or GTK CSS), searchable via the sidebar filter, encyclopedia table, or `Ctrl+K`.

---

## Safe Deployment, Verification & Localhost Bridge

### Transactional Scripts & Engine Installer

* **`apply-all-wisterianova.sh` (and One-Liner):**
  1. Verifies `/etc/os-release` (Debian/Ubuntu-family or Fedora KDE) and `kwriteconfig6`.
  2. Creates a timestamped backup of `darklyrc`, `kwinrc`, `kdeglobals`, and `WisteriaNova.colors`.
  3. Arms an `ERR` trap for automatic rollback if any command fails.
  4. Applies KDecoration3 + Style settings, optional Plasma color scheme, GTK 2/3/4 package, and `presets.json`.
  5. Reloads KWin via D-Bus and reads back written keys with `kreadconfig6`.
* **`wisterianova-undo.sh`:** Restores saved snapshots and optionally prunes old backups (`--keep N`).
* **`install-wisterianova.sh` (Installer Vault):** Compiles and installs the Darkly v2.2 C++ KDecoration3 engine on Plasma 6.5+ systems, displaying an explicit upstream Darkly/Breeze rollback command before making changes.

### Optional Localhost Bridge (`studio/bridge/wisteria-bridge.py`)

A zero-dependency Python 3 stdlib helper (with an optional `systemd --user` service unit) designed for direct Studio <-> Desktop sync without sacrificing security:

* Binds strictly to `127.0.0.1:17420` (never `0.0.0.0`).
* Enforces `Host` header validation against DNS rebinding.
* Requires a 256-bit cryptographically random Bearer token generated at startup.
* Restricts writes to a fixed allowlist of validated `(file, group, key)` rules with `subprocess(..., shell=False)` (never arbitrary shell execution).
* Automatically shuts down after 30 minutes of idle time.

Once paired, the bridge populates live `~/.config/darklyrc` and `engine.json` state into the Studio, shows live vs. draft drift badges on sidebar controls, applies updates live with automatic backups, and supports one-click backup restore.

### Built-in Resilience & Diagnostics

* **Parity Map:** Documents every setting's exact implementation status (`NATIVE C++`, `STYLE KEY`, `DARKLYRC`, `KWIN KCM`, `v2.2 FIX`, `PREVIEW ONLY`, `INERT <6.6`).
* **In-Browser Self-Checks:** Validates registry integrity, distro guards, UTF-8 Base64 round-trips, TAR/ZIP archive headers, WCAG contrast ratios, and path traversal sanitization.
* **Session Safety:** `Ctrl+Z` / `Ctrl+Y` undo/redo history, JSON session export/import, a **10-slot FNV-1a checksummed Crash Recovery Ring** in `localStorage`, and `?safe=1` **Safe Recovery Mode**.

---

## Development & Build Commands

### Prerequisites

* **Node.js** + npm (for building and running the web UI / standalone Studio bundle)
* **Python 3** (optional, only for running `studio/bridge/wisteria-bridge.py` locally)
* **Linux Target Runtime (for applying themes):** KDE Plasma 6.5+ on Fedora KDE (`dnf`) or Debian/Ubuntu/Kubuntu/KDE neon/Mint/Pop!_OS (`apt-get`)

### Commands

```bash
# Install dependencies
npm install

# Run the Patch Inspector + Studio development server (http://localhost:3000)
npm run dev

# Build the standalone single-file Studio HTML -> dist-studio/WISTERIA-NOVA-STUDIO.html
npm run build:studio

# Build both standalone Studio HTML and the Patch Inspector web app
npm run build

# Run TypeScript typechecking
npm run lint

# Run unit & generator test suite
npm test
```

---

## Repository Structure

```text
.
├── src/                        # Wisteria Nova Patch Inspector (React + Tailwind CSS)
│   ├── components/             # Sync & Drift, Live HTML Audit (18 rules), Patch Scripts, Frames
│   ├── patches/                # Canonical V2/V3 HTML loaders & audit patch helpers
│   └── utils/                  # Static/runtime analyzers, verify-bundle parsers, downloads
├── studio/                     # Wisteria Nova Studio V3 (compiles to single-file HTML)
│   ├── specs/                  # 97-setting registry, Wisteria v2.2 engine specs, GTK specs, distro guards, C++ installer
│   ├── geometry/               # Shared vector button chassis/glyphs/close/pin & desktop icon SVGs
│   ├── generators/             # darklyrc, .colors, GTK 2/3/4 CSS, Firefox CSD bundle, TAR/ZIP & Bash builders
│   ├── bridge/                 # Client bridge connector + wisteria-bridge.py localhost helper
│   ├── ui/                     # Live Compositors (Konsole/Dolphin & Files/Brave), Sidebar, Guide, Modals, Store
│   └── vite.studio.config.ts   # Single-file readable bundle build configuration
├── tests/                      # Unit & generator tests (tsx --test)
└── dist-studio/                # Output directory for WISTERIA-NOVA-STUDIO.html
```
