<div align="center">

<img src="assets/icon.png" alt="The Octopus Logo" width="150" />

# The Octopus (`TheOctupus`)

**A blazing-fast native desktop launcher with a living black-and-white manga ink tentacle and built-in T3 Code integration — crafted 100% in pure [Blood](https://github.com/anomalyco/blood).**

<p>
  <img alt="Version" src="https://img.shields.io/badge/release-v0.3.0-111111?style=for-the-badge&amp;labelColor=f7f7f7">
  <img alt="Pure Blood" src="https://img.shields.io/badge/100%25-Blood-111111?style=for-the-badge&amp;labelColor=f7f7f7">
  <img alt="Idle RAM" src="https://img.shields.io/badge/Idle_RAM-6.1_MB-111111?style=for-the-badge&amp;labelColor=f7f7f7">
  <img alt="Platforms" src="https://img.shields.io/badge/Linux_%C2%B7_macOS_%C2%B7_Windows-111111?style=for-the-badge&amp;labelColor=f7f7f7">
  <a href="LICENSE"><img alt="License" src="https://img.shields.io/badge/License-GPL--3.0--only-111111?style=for-the-badge&amp;labelColor=f7f7f7"></a>
</p>

<br />

<img src="assets/demo.gif" alt="The Octopus v0.3.0 Demo — black-and-white manga ink tentacle aiming at Most Used commands and drilling into the built-in T3 Code projects & conversations extension" width="820" />

<br />

*One **4.7 MB** native binary. Zero Electron. Zero Qt. Zero GTK. Only `libc`.*

</div>

---

## What's New in `v0.3.0`

- **Much lower CPU while the panel is open** — Blur and wallpaper state are cached and refreshed slowly, and wallpaper lookup only runs when the `mica` material needs it. The animated panel is capped at 30 fps, painter canvas memory is reused, glyph tinting no longer allocates per glyph, and X11 presents only changed rows.
- **Faster opens and pages** — T3 Code projects and conversations are read with one combined SQLite query and cached until its database files change. Static items from apps, projects, notes, links, and snippets are reused across tray/running refreshes instead of re-gathering everything.
- **No more descriptor growth** — D-Bus, tray, and failed Wayland connection paths now close their pollers and sockets cleanly.

| Benchmark (isolated GNOME/Wayland compositor) | `v0.2.0` | `v0.3.0` |
| :--- | :---: | :---: |
| Hero panel steady CPU (solid / acrylic) | 51.6% / 75.2% | **39.8% / 40.6%** |
| Steady `gsettings` spawns in mica test | 286 | **0** |
| Median open latency over 6 cycles | 89.1 ms | **52.8 ms** |
| Median page open: clipboard / projects / T3 Code | 78.0 / 78.1 / 98.2 ms | **55.2 / 38.7 / 56.3 ms** |
| fd growth over 6 open/close cycles | +17 | **+1** |

---

## v0.2.0 Highlights

- **Black-and-White Manga Ink Redesign** — New non-square skewed distressed-print octopus logo, Stark Chiaroscuro Woodcut Ink animated tentacle, and a dedicated pure monochrome **Manga Ink** theme.
- **Built-in T3 Code Extension (`T3 Code` / `the-octopus toggle t3code`)** — Browse every T3 Code project, drill into its previous conversations, jump straight into any project in T3 Code, start a new conversation with a prompt, continue an existing conversation, or add/open a brand-new project folder directly from The Octopus.
- **Native Linux / GNOME Upgrades (Zero Extra Tools Required):**
  - **Floating Markdown Notes on GNOME** — Always-on-top floating notes (`Notes`, `Create Note`, `Create Daily Note`, `Search Notes`) now work natively on GNOME via X11 fallback as well as Wayland layer-shell.
  - **Pure-Blood MPRIS2 Media Controls** — `Play or Pause`, `Next Track`, and `Previous Track` talk directly over session D-Bus (`org.mpris.MediaPlayer2.*`) — no `playerctl` required.
  - **GNOME Mica Wallpaper Support** — Automatically resolves GNOME's dark/light desktop wallpaper via `gsettings` for soft blurred **Mica** backgrounds.
  - **GNOME Custom Per-Command Hotkeys** — Custom shortcuts configured in Settings now register directly into GNOME custom keybindings automatically.
  - **Working `{calculator}` & `{browser-tab}` Snippet Placeholders** — Built-in inline arithmetic evaluator and active browser tab lookup.
  - **Populated Recent Projects** — `Search Recent Projects` now surfaces all your T3 Code projects alongside VS Code / Cursor / Windsurf.

---

## Core Highlights

- **Living Animated Tentacle** — 10-joint skeletal spine with smooth $C^\infty$ inverse Linear Blend Skinning and damped CCD inverse kinematics. Unfurls organically from the right edge, breathes gently while idle, dynamically bends to **point directly at whichever Most Used button you select**, and recoils smoothly the instant you type or enter a page.
- **Most Used Quick Buttons** — Frosted-glass quick-launch pills on the home screen (`Off / 4 / 5 / 6 / 8 / 10`, configurable in Settings).
- **Built-in Everything Search** — Instant background-indexed search across Home, Useful Folders, or Whole System — both inline in Main Search and on a dedicated `Everything Search` page with `ext:`, `*.ext`, `folder:`, `dir:`, and `file:` filters.
- **Native Glass Blur, System Tray & Start at Login** — Automatic blur on Hyprland & GNOME (`blur-my-shell`), pure-Blood `StatusNotifierItem` + `DBusMenu` tray icon, and one-click Start at Login across Linux, Windows, and macOS.
- **All-in-One Power Tools** — Clipboard History, Snippets, Process & Port Killer, Calculator with units, Emoji Picker, Quicklinks, Floating Notes, and 37 themes (**Manga Ink**, **Piercing Blood**, **Octopus Dark**, **Octopus Light**, **Catppuccin**, **Tokyo Night**, **Dracula**, **Nord**, and more).

---

## Performance & Footprint

Measured live on Linux (Fedora 45, GNOME Shell) against Vicinae:

| Metric | **The Octopus `v0.3.0`** | Vicinae | Improvement |
| :--- | :---: | :---: | :---: |
| **Cold Idle RAM (RSS)** | **6.1 MB** | 93.8 MB | **~15× lighter** |
| **Warm Idle RAM (RSS / PSS)** | **13.5 MB / 11.6 MB** | 93.8 MB | **~7× lighter** |
| **Peak Memory (cgroup)** | **188.8 MB** | 1,825 MB | **~9.7× lower** |
| **Idle Background CPU** | **0.00%** | ~0.7% continuous | **Zero wakeups when hidden** |
| **Disk Footprint** | **~5.0 MB** | 935 MB | **~187× smaller** |
| **Background Processes** | **1** | 4 | **Single native binary** |

---

## Install

### Option 1 — Prebuilt Linux Release (`v0.3.0`)

Download `the-octopus-linux-x86_64.tar.gz` from the **[v0.3.0 Release](https://github.com/ahmadyacz/TheOctupus/releases/tag/v0.3.0)**:

```sh
tar -xzf the-octopus-linux-x86_64.tar.gz
mkdir -p ~/.local/bin ~/.local/share/the-octopus ~/.local/share/icons/hicolor/512x512/apps
install -m 755 the-octopus ~/.local/bin/the-octopus
install -m 644 octopus-tentacle.png ~/.local/share/the-octopus/octopus-tentacle.png
install -m 644 icon.png ~/.local/share/icons/hicolor/512x512/apps/the-octopus.png
```

Start it in the background and bind a global shortcut (e.g., `Alt+Space`) to:

```sh
the-octopus toggle
```

> **GNOME Glass Blur Tip:** Install the **Blur my Shell** GNOME extension (`blur-my-shell@aunetx`), enable Application Blur, and add `The Octopus` to the whitelist.

---

### Option 2 — Build from Source

Requires **[Blood `0.0.23`](https://github.com/anomalyco/blood)** and **Clang**:

```sh
git clone https://github.com/ahmadyacz/TheOctupus.git
cd TheOctupus
blood pkg fetch
BLOOD_CC=clang blood build bloodcast.main --release -o ~/.local/bin/the-octopus
```

Install the tentacle & icon assets:

```sh
mkdir -p ~/.local/share/the-octopus ~/.local/share/icons/hicolor/512x512/apps
cp assets/octopus-tentacle.png ~/.local/share/the-octopus/octopus-tentacle.png
cp assets/icon.png ~/.local/share/icons/hicolor/512x512/apps/the-octopus.png
```

Run the test suite:

```sh
BLOOD_CC=clang blood check src && BLOOD_CC=clang blood test
```

---

## CLI Usage

```text
the-octopus                  Start daemon in the background (with system tray)
the-octopus toggle           Open or hide the launcher
the-octopus toggle t3code    Jump straight to the built-in T3 Code projects & conversations page
the-octopus toggle <page>    clipboard | everything | files | projects | snippets |
                             killer | ports | emoji | themes | settings
the-octopus notes            Toggle floating Markdown notes (Wayland & GNOME X11)
the-octopus quit             Stop the background daemon
```

---

## License

Licensed under **[GPL-3.0-only](LICENSE)**.
