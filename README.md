<div align="center">

<img src="assets/icon.png" alt="The Octopus Logo" width="140" />

# The Octopus (`TheOctupus`)

**A blazing-fast native desktop launcher with a living obsidian tentacle, built 100% in pure [Blood](https://github.com/anomalyco/blood).**

<p>
  <img alt="Version" src="https://img.shields.io/badge/release-v0.1.0-c4122f?style=for-the-badge&amp;labelColor=0b0809">
  <img alt="Pure Blood" src="https://img.shields.io/badge/100%25-Blood-ff2a46?style=for-the-badge&amp;labelColor=0b0809">
  <img alt="Idle RAM" src="https://img.shields.io/badge/Idle_RAM-6.1_MB-c4122f?style=for-the-badge&amp;labelColor=0b0809">
  <img alt="Platforms" src="https://img.shields.io/badge/Linux_%C2%B7_macOS_%C2%B7_Windows-1d0509?style=for-the-badge&amp;labelColor=0b0809">
  <a href="LICENSE"><img alt="License" src="https://img.shields.io/badge/License-GPL--3.0--only-f6eaea?style=for-the-badge&amp;labelColor=0b0809"></a>
</p>

<br />

<img src="assets/demo.gif" alt="The Octopus Demo — living animated obsidian tentacle pointing at Most Used apps and retracting into instant Everything Search" width="820" />

<br />

*One **5 MB** native binary. Zero Electron. Zero Qt. Zero GTK. Only `libc`.*

</div>

---

## Highlights

- **Living Animated Obsidian Tentacle** — A 10-joint skeletal spine with smooth $C^\infty$ inverse Linear Blend Skinning and damped CCD inverse kinematics. It organically unfurls from the right edge when you open The Octopus, gently breathes and sways while idle, dynamically bends to **point directly at whichever Most Used button you select**, and naturally recoils out of sight the instant you start typing. Toggleable anytime in Settings.
- **Most Used Quick Buttons** — Instant frosted-glass quick-launch pills for your most-used apps and commands right on the home screen (`Off / 4 / 5 / 6 / 8 / 10`, configurable in Settings).
- **Built-in Everything Search** — Instant background-indexed search across your Home folder, Useful Folders, or Whole System — available both inline inside Main Search and on a dedicated `Everything Search` page with `ext:`, `*.ext`, `folder:`, `dir:`, and `file:` filters.
- **Native Glass Blur & Tray** — Frosted glass, acrylic, and mica materials with automatic blur support on Hyprland and GNOME (`blur-my-shell`), plus a pure-Blood Linux system tray icon (`StatusNotifierItem` + `DBusMenu`) that stays quietly in the background when closed.
- **Start at Login** — One-click autostart toggle in Settings across Linux (`systemd --user` / XDG Autostart), Windows (`HKCU\...\Run`), and macOS (`LaunchAgent`).
- **All-in-One Power Tools** — Clipboard History (text, links, hex colors, files, images), Snippets, Process & Port Killer, Calculator with units, Emoji Picker, Quicklinks, VS Code Projects, Floating Notes, and 36 built-in themes (including **Piercing Blood**, **Octopus Dark**, **Octopus Light**, **Catppuccin**, **Tokyo Night**, **Dracula**, and **Nord**).

---

## Performance & Footprint

Measured live on Linux (Fedora 45, GNOME Shell) against Vicinae:

| Metric | **The Octopus `v0.1.0`** | Vicinae | Improvement |
| :--- | :---: | :---: | :---: |
| **Cold Idle RAM (RSS)** | **6.1 MB** | 93.8 MB | **~15× lighter** |
| **Warm Idle RAM (RSS / PSS)** | **13.5 MB / 11.6 MB** | 93.8 MB | **~7× lighter** |
| **Peak Memory (cgroup)** | **188.8 MB** | 1,825 MB | **~9.7× lower** |
| **Idle Background CPU** | **0.00%** | ~0.7% continuous | **Zero wakeups when hidden** |
| **Disk Footprint** | **5.0 MB** | 935 MB | **~187× smaller** |
| **Background Processes** | **1** | 4 | **Single native binary** |

> The Octopus sleeps at **0.00% CPU** when hidden and uses zero external runtime frameworks — the only shared library it links is `libc`.

---

## Install

### Option 1 — Prebuilt Linux Release (`v0.1.0`)

Download `the-octopus-linux-x86_64.tar.gz` from the **[v0.1.0 Release](https://github.com/ahmadyacz/TheOctupus/releases/tag/v0.1.0)**:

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
the-octopus toggle <page>    Open directly to clipboard | everything | files |
                             snippets | killer | ports | emoji | themes | settings
the-octopus notes            Toggle floating Markdown notes
the-octopus quit             Stop the background daemon
```

---

## License

Licensed under **[GPL-3.0-only](LICENSE)**.
